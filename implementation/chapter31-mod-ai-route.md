# 第三十一章 AI 路由模块实现：mod_ai_route

## 本章目标

本章聚焦壬远 AI 网关数据面中负责“把请求转发到哪里去”的模块——`mod_ai_route`。通过阅读本章，读者将能够：

- 理解 `mod_ai_route` 在 BFE 模块链中的职责与位置；
- 掌握模块配置、路由规则数据文件以及热加载机制；
- 理解 **apikey → entity → global** 三级路由表的匹配逻辑；
- 了解 `targets` 加权选择与 `fallbacks` 降级流程的实现方式；
- 理解 `mod_ai_route` 与 `mod_ai_token_auth` 在请求上下文上的协作关系；
- 理解缓存命中短路对路由执行、日志字段与报表口径的影响；
- 理解意图懒解析的触发时序（`req_ai_intent_in` 首次求值才分类）；
- 熟悉模块暴露的监控指标。

## mod_ai_route 模块职责

`mod_ai_route` 是壬远 AI 网关数据面的核心路由模块，注册在 BFE 的 `HandleFoundProduct` 回调点。它的职责可概括为：

1. **根据 API-Key 查找路由表**：从请求上下文中取出已由 `mod_ai_token_auth` 解析出的 `ClientApiKey`，作为路由查找的入口键；
2. **三级路由匹配**：按 `apikey` 路由表、`entity` 路由表、`global` 路由表的顺序依次匹配条件表达式；
3. **返回完整转发意图**：命中后返回 `AiRouteResult`，其中包含加权目标列表 `Targets` 与降级列表 `Fallbacks`；
4. **与转发层解耦**：仅负责“查找并写入上下文”，真正的 target 选择、模型覆盖、fallback 重试由 `bfe_server/reverseproxy.go` 中的 `ServeHTTPForAI()` 完成。

相比传统 BFE 路由返回单个 `ClusterName`，AI 网关路由需要返回一组候选目标，并在后端失败时进行降级，因此 `mod_ai_route` 采用了新的数据结构 `AiRouteResult` 来承载转发意图。

## 模块初始化与配置加载

### 模块配置文件

`mod_ai_route` 的模块配置文件为 `conf/mod_ai_route/mod_ai_route.conf`，由 `bfe/bfe_modules/mod_ai_route/conf_load.go` 解析：

```ini
[basic]
RouteRulePath = ../conf/mod_ai_route/ai_route.data

[log]
OpenDebug = false
```

核心字段含义如下：

| 字段 | 说明 |
|------|------|
| `RouteRulePath` | AI 路由规则数据文件路径，支持相对 `conf_root` 的路径。 |
| `OpenDebug` | 是否输出调试日志。 |

`ConfModAiRoute` 结构体与加载逻辑如下（`bfe/bfe_modules/mod_ai_route/conf_load.go`）：

```go
type ConfModAiRoute struct {
	Basic struct {
		RouteRulePath string // path for ai route rule
	}
	Log struct {
		OpenDebug bool
	}
}

func ConfLoad(filePath string, confRoot string) (*ConfModAiRoute, error) {
	var cfg ConfModAiRoute
	if err := gcfg.ReadFileInto(&cfg, filePath); err != nil {
		return &cfg, err
	}
	if err := cfg.Check(confRoot); err != nil {
		return &cfg, err
	}
	return &cfg, nil
}
```

### 路由数据文件

真正的路由规则存放在 `conf/mod_ai_route/ai_route.data` 中，格式为 JSON。该文件由 `bfe/bfe_modules/mod_ai_route/data_load.go` 负责加载并转换为运行时结构（`bfe/bfe_modules/mod_ai_route/route_rule.go`）。

一个最小示例如下：

```json
{
    "Version": "20260720150000",
    "route_rules": {
        "apikey_ak_user_a": {
            "type": "apikey",
            "owner": "ak_user_a",
            "rules": [
                {
                    "name": "user_a-rule1",
                    "Cond": "req_host_in(\"api.example.org\")",
                    "targets": [
                        { "ClusterName": "cluster_deepseek_a", "Model": "deepseek-v4-pro", "Weight": 70 },
                        { "ClusterName": "cluster_deepseek_b", "Model": "deepseek-v4-pro", "Weight": 30 }
                    ],
                    "fallbacks": [
                        { "ClusterName": "cluster_deepseek_c", "Model": "deepseek-v3.2" }
                    ]
                }
            ]
        },
        "entity_dept_ai": {
            "type": "entity",
            "owner": "dept_ai",
            "rules": [
                {
                    "name": "dept_ai-default",
                    "Cond": "default_t()",
                    "targets": [
                        { "ClusterName": "cluster_dept_ai", "Model": "", "Weight": 100 }
                    ],
                    "fallbacks": []
                }
            ]
        },
        "global_default": {
            "type": "global",
            "owner": "global",
            "rules": [
                {
                    "name": "global-default",
                    "Cond": "default_t()",
                    "targets": [
                        { "ClusterName": "cluster_global", "Model": "", "Weight": 100 }
                    ],
                    "fallbacks": []
                }
            ]
        }
    },
    "ApikeyRouteTableBindings": {
        "ak_user_a": [
            "apikey_ak_user_a",
            "entity_dept_ai",
            "global_default"
        ]
    }
}
```

字段说明：

- `route_rules`：路由表集合，key 通常命名为 `<type>_<owner>`；
- `type`：路由表类型，取值为 `apikey`、`entity`、`global`；
- `rules`：规则列表，按顺序匹配；
- `Cond`：BFE 条件表达式，例如 `req_host_in(...)`、`default_t()`；
- `targets`：命中后的转发目标列表，权重之和必须等于 100；
- `fallbacks`：可选的降级目标列表；
- `ApikeyRouteTableBindings`：API-Key 到路由表查找顺序的映射。

### DTO 与运行时结构转换

`route_rule.go` 同时定义了 JSON DTO 与运行时结构。DTO 用于反序列化配置文件，运行时结构则去掉了 JSON 标签，并把条件字符串编译为 `condition.Condition`，避免每次请求重复解析。

```go
// JSON DTO
type AiRouteDataFile struct {
	Version                  string                    `json:"Version"`
	RouteRules               map[string]RouteTableFile `json:"route_rules"`
	ApikeyRouteTableBindings map[string][]string       `json:"ApikeyRouteTableBindings"`
}

// 运行时结构
type AiRouteData struct {
	Version                  string
	RouteRules               map[string]RouteTable
	ApikeyRouteTableBindings map[string][]string
}
```

为了兼容控制面下发的字段命名差异，`AiRouteDataFile.UnmarshalJSON` 同时接受 `route_rules` 与 `RouteRules`，并把历史别名 `api_key` 规范化为 `apikey`：

```go
func (f *AiRouteDataFile) UnmarshalJSON(data []byte) error {
	type rawFile AiRouteDataFile
	raw := &struct {
		*rawFile
		RouteRulesUpper map[string]RouteTableFile `json:"RouteRules"`
	}{
		rawFile: (*rawFile)(f),
	}

	if err := json.Unmarshal(data, raw); err != nil {
		return err
	}

	if f.RouteRules == nil && raw.RouteRulesUpper != nil {
		f.RouteRules = raw.RouteRulesUpper
	}

	for key, table := range f.RouteRules {
		if table.Type == "api_key" {
			table.Type = RouteTypeApikey
		}
		f.RouteRules[key] = table
	}

	return nil
}
```

`data_load.go` 负责把 DTO 转换为运行时结构：

```go
func AiRouteDataLoad(fileName string) (*AiRouteData, error) {
	var file AiRouteDataFile

	if err := bfe_util.LoadJsonFile(fileName, &file); err != nil {
		return nil, fmt.Errorf("LoadJsonFile(): err[%s]", err.Error())
	}

	data := &AiRouteData{
		Version:                  file.Version,
		RouteRules:               make(map[string]RouteTable, len(file.RouteRules)),
		ApikeyRouteTableBindings: file.ApikeyRouteTableBindings,
	}

	for key, tableFile := range file.RouteRules {
		rules := make([]RouteRule, len(tableFile.Rules))
		for i, ruleFile := range tableFile.Rules {
			rules[i] = RouteRule{
				Name:      ruleFile.Name,
				CondStr:   ruleFile.Cond,
				Targets:   ruleFile.Targets,
				Fallbacks: ruleFile.Fallbacks,
			}
		}
		data.RouteRules[key] = RouteTable{
			Type:  tableFile.Type,
			Owner: tableFile.Owner,
			Rules: rules,
		}
	}

	return data, nil
}
```

这种分层设计让配置格式演进（例如新增字段、字段改名）对运行时逻辑的影响降到最低。

### 启动与热加载

模块初始化入口位于 `bfe/bfe_modules/mod_ai_route/mod_ai_route.go` 中的 `Init()` 方法：

```go
func (m *ModuleAiRoute) Init(cbs *bfe_module.BfeCallbacks, whs *web_monitor.WebHandlers, cr string) error {
	confPath := bfe_module.ModConfPath(cr, m.name)
	var err error
	if m.conf, err = ConfLoad(confPath, cr); err != nil {
		return fmt.Errorf("%s: conf load err %v", m.name, err)
	}
	openDebug = m.conf.Log.OpenDebug

	if err := m.loadRouteRuleConf(nil); err != nil {
		return fmt.Errorf("%s: loadRouteRuleConf err %v", m.name, err)
	}

	if err := cbs.AddFilter(bfe_module.HandleFoundProduct, m.routeFoundProductHandler); err != nil {
		return fmt.Errorf("%s.Init(): AddFilter(routeFoundProductHandler): %s", m.name, err.Error())
	}

	monitorHandlers := map[string]interface{}{
		m.name: m.getState,
	}
	if err := web_monitor.RegisterHandlers(whs, web_monitor.WebHandleMonitor, monitorHandlers); err != nil {
		return fmt.Errorf("%s.Init(): RegisterHandlers(monitor): %v", m.name, err)
	}

	reloadHandlers := map[string]interface{}{
		m.name: m.loadRouteRuleConf,
	}
	if err := web_monitor.RegisterHandlers(whs, web_monitor.WebHandleReload, reloadHandlers); err != nil {
		return fmt.Errorf("%s.Init(): RegisterHandlers(reload): %v", m.name, err)
	}

	return nil
}
```

`Init()` 完成以下工作：

1. 加载 `mod_ai_route.conf`；
2. 调用 `loadRouteRuleConf()` 加载 `ai_route.data`；
3. 在 `HandleFoundProduct` 回调点注册 `routeFoundProductHandler`；
4. 注册监控查看接口与热加载接口（`/reload/mod_ai_route`）。

热加载时，`loadRouteRuleConf()` 会重新读取规则文件，校验通过后再原子替换内存中的路由表，失败不会影响当前运行中的规则。

### 热加载的原子性

`AiRouteTable.Update()` 的加锁策略值得注意：

```go
func (t *AiRouteTable) Update(data *AiRouteData) error {
	// validate and compile conditions (outside the lock)
	rules := make(map[string]*RouteTable)
	for key, table := range data.RouteRules {
		if err := ValidateRouteTable(&table); err != nil {
			return fmt.Errorf("validate route table[%s] err: %s", key, err)
		}
		tableCopy := table
		rules[key] = &tableCopy
	}

	// only lock when swapping the atomic references
	t.lock.Lock()
	t.routeRules = rules
	t.bindings = data.ApikeyRouteTableBindings
	t.lock.Unlock()

	return nil
}
```

条件表达式编译属于 CPU 密集型操作，若放在写锁内执行，会导致热加载期间所有路由查找被阻塞。`Update()` 先在校验阶段完成全部编译，再持写锁进行指针替换，因此热加载对请求处理的影响被降到最低。即使校验失败，原内存中的路由表也不会被修改。

## AI 路由查找逻辑

### 请求上下文传递

`mod_ai_route` 本身不解析请求头中的 API-Key，而是依赖上游模块把结果写入请求上下文。关键上下文结构定义在 `bfe/bfe_basic/request_ai_route.go` 中：

```go
const CtxAiRouteResult = "__REQ_AI_ROUTE_RESULT"

type AiRouteResult struct {
	RouteType string // apikey / entity / global
	Owner     string // route table owner
	RuleName  string // hit rule name
	Targets   []AiRouteTarget
	Fallbacks []AiRouteFallback
}

type AiRouteTarget struct {
	ClusterName string
	Model       string
	Weight      int
}

type AiRouteFallback struct {
	ClusterName string
	Model       string
}
```

`Request` 提供 `SetAiRouteResult()` 与 `GetAiRouteResult()` 方法，用于在模块与转发层之间传递结果。

### routeFoundProductHandler

`bfe/bfe_modules/mod_ai_route/mod_ai_route.go` 中的 `routeFoundProductHandler` 是模块的核心回调：

```go
func (m *ModuleAiRoute) routeFoundProductHandler(req *bfe_basic.Request) (int, *bfe_http.Response) {
	m.state.ReqTotal.Inc(1)

	aiMeta := req.GetAiBasicInfo()
	if aiMeta == nil {
		return bfe_module.BfeHandlerGoOn, nil
	}

	apiKey := aiMeta.ClientApiKey
	if apiKey == "" {
		if openDebug {
			log.Logger.Debug("%s: api key empty, skip", m.name)
		}
		return bfe_module.BfeHandlerGoOn, nil
	}

	result := m.routeTable.Search(apiKey, req)
	if result == nil {
		m.state.ReqMiss.Inc(1)
		if openDebug {
			log.Logger.Debug("%s: no route hit for apiKey[%s]", m.name, apiKey)
		}
		return bfe_module.BfeHandlerGoOn, nil
	}

	switch result.RouteType {
	case RouteTypeApikey:
		m.state.ReqHitApikey.Inc(1)
	case RouteTypeEntity:
		m.state.ReqHitEntity.Inc(1)
	case RouteTypeGlobal:
		m.state.ReqHitGlobal.Inc(1)
	}

	req.SetAiRouteResult(result)

	return bfe_module.BfeHandlerGoOn, nil
}
```

执行流程：

1. 请求总数 `ReqTotal` 加一；
2. 从上下文中取出 `AiBasicInfo`，若不存在则跳过；
3. 若 `ClientApiKey` 为空，说明上游鉴权未通过或不是 AI 请求，直接跳过；
4. 调用 `routeTable.Search(apiKey, req)` 查找路由；
5. 若未命中，`ReqMiss` 加一并放行；
6. 命中后根据路由表类型分别计数，并把 `AiRouteResult` 写入请求上下文。

该回调始终返回 `BfeHandlerGoOn`，不直接构造响应；是否返回 404 由后续的 `ServeHTTPForAI()` 根据 `AiRouteResult` 是否存在决定。

## 三级路由表匹配（apikey、entity、global）

### ApikeyRouteTableBindings

三级路由的核心组织方式体现在 `ApikeyRouteTableBindings` 字段：每个 API-Key 绑定一个有序的路由表 key 列表。`mod_ai_route` 严格按该顺序查找，而不是按路由表类型隐式排序。

例如：

```json
"ApikeyRouteTableBindings": {
    "ak_user_a": [
        "apikey_ak_user_a",
        "entity_dept_ai",
        "global_default"
    ],
    "ak_user_b": [
        "entity_dept_ai",
        "global_default"
    ]
}
```

`ak_user_a` 优先查找自己的 `apikey` 级规则；未命中则回退到所属 `entity` 的规则；最后使用 `global` 兜底。`ak_user_b` 没有专属 `apikey` 规则，直接从 `entity` 开始。

### AiRouteTable.Search

`bfe/bfe_modules/mod_ai_route/route_table.go` 实现了路由表的内存结构与查找：

```go
type AiRouteTable struct {
	lock sync.RWMutex

	// routeRules key: route table key (<type>_<owner>)
	// routeRules value: pointer to the route table
	routeRules map[string]*RouteTable

	// bindings key: API-Key string
	// bindings value: ordered list of route table keys to search
	bindings map[string][]string
}

func (t *AiRouteTable) Search(apiKey string, req *bfe_basic.Request) *bfe_basic.AiRouteResult {
	t.lock.RLock()

	tableKeys, ok := t.bindings[apiKey]
	if !ok || len(tableKeys) == 0 {
		t.lock.RUnlock()
		return nil
	}

	// copy table references under lock; table.Match() may be expensive,
	// so we release the lock before matching.
	tables := make([]*RouteTable, 0, len(tableKeys))
	for _, key := range tableKeys {
		if table, ok := t.routeRules[key]; ok {
			tables = append(tables, table)
		} else if openDebug {
			log.Logger.Debug("mod_ai_route: route table[%s] not found", key)
		}
	}
	t.lock.RUnlock()

	// match outside the lock to reduce critical section
	for _, table := range tables {
		rule := table.Match(req)
		if rule != nil {
			return &bfe_basic.AiRouteResult{
				RouteType: table.Type,
				Owner:     table.Owner,
				RuleName:  rule.Name,
				Targets:   rule.Targets,
				Fallbacks: rule.Fallbacks,
			}
		}
	}

	return nil
}
```

设计要点：

- `Update()` 在校验与编译条件表达式时不上锁，只在最后原子替换 `routeRules` 与 `bindings`；
- `Search()` 先读锁复制需要查找的表引用，释放锁后再执行条件匹配，避免长耗时条件阻塞热加载；
- 一旦某张路由表命中规则，立即返回，不再继续查找后续路由表。

### 条件编译与校验

`bfe/bfe_modules/mod_ai_route/route_rule.go` 中的 `ValidateRouteTable()` 在配置加载时完成条件编译与合法性校验：

```go
func ValidateRouteTable(table *RouteTable) error {
	switch table.Type {
	case RouteTypeApikey, RouteTypeEntity, RouteTypeGlobal:
	default:
		return fmt.Errorf("invalid route table type: %s", table.Type)
	}

	for i := range table.Rules {
		rule := &table.Rules[i]
		if rule.Name == "" {
			return fmt.Errorf("rule name empty")
		}
		if rule.CondStr == "" {
			return fmt.Errorf("rule[%s] Cond empty", rule.Name)
		}
		cond, err := condition.Build(rule.CondStr)
		if err != nil {
			return fmt.Errorf("rule[%s] build cond[%s] err: %s", rule.Name, rule.CondStr, err)
		}
		rule.Cond = cond

		if len(rule.Targets) == 0 {
			return fmt.Errorf("rule[%s] targets empty", rule.Name)
		}

		totalWeight := 0
		for _, target := range rule.Targets {
			totalWeight += target.Weight
		}
		if totalWeight != 100 {
			return fmt.Errorf("rule[%s] total weight %d != 100", rule.Name, totalWeight)
		}
	}
	return nil
}
```

校验规则包括：

- 路由表类型合法；
- 规则名称、条件表达式非空；
- 条件表达式可成功编译；
- `targets` 非空且权重之和等于 100。

这些校验保证了错误配置在启动或热加载阶段即可暴露，而不是在请求处理时才失败。

### 时间条件原语 time_weekday_in

规则 `Cond` 除请求特征原语外，还可以引用系统时间条件原语 `time_weekday_in`，例如 `time_weekday_in("0|6", "H")` 命中周末。该原语由 `bfe/bfe_basic/condition` 的 `WeekdayMatcher` 实现，注册于 `funcProtos` 与 `optionalLastArgProtos`（后者提供可省略的 `zone` 参数），关键点在于把全部校验下沉到配置加载期：

- `weekday_list` 为 `|` 分隔的星期编号枚举，遵循 Go `time.Weekday` 约定（`0` 为周日 …… `6` 为周六，与 cluster 定价 `TimeRange.Weekdays` 字段一致），加载期编译为 `uint8` 位掩码并校验取值（`"7"` 等非法值直接报错）；不支持区间写法（`"1-5"` 报错），元素允许重复、允许两侧空白；
- 可选的 `zone` 参数为军事时区字母（`bfe_util.TimeZoneMap`，`"H"` = UTC+8），加载期解析为 `time.Location`；省略时按 UTC（`"Z"`）判定——北京时间周一 00:00 时 UTC 仍是周日，国内部署应显式传 `"H"`；
- 运行时按进程时钟取当前星期（请求携带 `X-Bfe-Debug-Time` 头时取该头），只对位掩码做一次测试，单次求值开销可忽略。

由于条件编译统一走 `condition.Build`，上述校验在 `ValidateRouteTable()` 阶段一并完成：非法表达式与非法原语取值都会在启动或热加载时报错，不会流入运行期。原语的完整语义与控制面入口见[第十一章 AI 路由规则设计](../design/chapter11-ai-route-rules.md)的"时间条件原语 time_weekday_in"一节。

## Fallback 处理

`mod_ai_route` 只负责把 `Fallbacks` 列表写入 `AiRouteResult`，真正的降级逻辑在 `bfe/bfe_server/reverseproxy.go` 的 `ServeHTTPForAI()` 中执行。

降级流程大致如下（v0.10 起）：

1. 使用加权随机从 `Targets` 中选出首选目标（主尝试）；
2. 由 `buildAiForwardAttempts()` 把**首选目标 + 其余 targets（按权重降序）+ 所有 `Fallbacks`** 组装成 `attempts` 链，并按 `(cluster_name, model)` 去重——多 target 规则先在自有集群间互为兜底，再进入配置的 fallbacks；
3. 若尝试链多于一个，先将请求体置为可回退（rewindable）；
4. 依次调用 `aiClusterInvoke()` 转发；
5. 当某次尝试返回 2xx/3xx 时停止；
6. 当发生网络错误、后端 5xx 或配置中的特殊降级状态码时，触发链上下一个尝试；
7. 整条链全部失败时，向客户端透出**主尝试**（首选目标）的错误响应；主尝试为纯传输错误（无响应）时保留最后尝试的结果。

`shouldTriggerFallback` 的判断逻辑（`bfe/bfe_server/reverseproxy.go`）如下：

```go
func shouldTriggerFallback(res *bfe_http.Response, err error) bool {
	if err != nil {
		return true
	}
	code := getResponseStatus(res)

	// 协议级错误归一化挂钩（阶段一默认恒返回 nil，保持白名单行为不变）
	if perr := modelprotocol.Get("").ErrorNormalizer().Normalize(code, nil, nil); perr != nil {
		return perr.IsUpstream && (perr.SwapKey || perr.Retryable)
	}

	if code >= 500 {
		return true
	}
	if _, ok := aiFallbackStatusCodes[code]; ok {
		return true
	}
	return false
}
```

触发条件包括：

- 转发过程发生错误（连接失败、超时等）；
- 后端返回 5xx；
- 后端返回状态码命中 `aiFallbackStatusCodes` 白名单（400/401/402/403/422/429）。

在状态码白名单判定之前，`shouldTriggerFallback()` 会先调用协议适配层的 `ErrorNormalizer().Normalize` 挂钩（`bfe/bfe_model_protocol`，适配层设计详见 [第七章 数据面转发设计](../design/chapter07-data-plane-design.md)）。阶段一的默认归一化器恒返回 `nil`，因此降级行为与历史版本完全一致；该挂钩为后续新协议按错误体定制降级语义预留了扩展点。

不触发降级的典型情况：

- 客户端 `4xx` 错误且状态码不在 `aiFallbackStatusCodes` 白名单中；
- 鉴权失败、限流拒绝；
- 请求体不可回退时主动禁用 fallback。

降级尝试前，`resetRequestForRetry()` 会重置连接计数、transport、out request 与错误信息，并回退请求体，确保下一次转发使用干净的请求状态。

```go
func (p *ReverseProxy) resetRequestForRetry(basicReq *bfe_basic.Request) bool {
	if basicReq.Trans.Backend != nil {
		basicReq.Trans.Backend.DecConnNum()
		basicReq.Trans.Backend = nil
	}
	basicReq.Trans.Transport = nil
	basicReq.RetryTime = 0

	basicReq.OutRequest = nil

	if !rewindRequestBody(basicReq.HttpRequest) {
		return false
	}

	basicReq.ErrCode = nil
	basicReq.ErrMsg = ""
	return true
}
```

请求体回退由 `prepareRequestBodyForRetry()` 与 `rewindRequestBody()` 协同完成。`prepareRequestBodyForRetry()` 在首次转发前检查 Body 是否实现了 `Rewindable` 接口；若不是，则尝试通过 `GetBodyAccessor()` 将 Body 包装为可回退类型。`rewindRequestBody()` 在每次 fallback 前调用，把 Body 重置到起始位置，否则下一次 `aiClusterInvoke()` 将读取到空请求体。

需要注意的是，当请求体过大或已经超出缓冲区限制时，`prepareRequestBodyForRetry()` 会返回失败，此时 `ServeHTTPForAI()` 会主动截断 `attempts` 列表，禁用 fallback，避免在不可回退的请求体上浪费一次无效的降级尝试。

## 与 mod_ai_token_auth 的协作

`mod_ai_route` 与 `mod_ai_token_auth` 通过 BFE 的请求上下文 `AiBasicInfo` 协作：

- `mod_ai_token_auth` 在 `HandleFoundProduct` 阶段解析并校验 API-Key，将结果写入 `AiBasicInfo.ClientApiKey`；
- `mod_ai_route` 在同一点稍后执行，读取 `ClientApiKey` 作为路由查找键；
- 两者共享 `AiBasicInfo` 中的 `ClientModel`、`TargetModel` 等字段，供后续模型覆盖与日志使用。

模块顺序在 `bfe/bfe_modules/bfe_modules.go` 中明确约束：

```go
// mod_ai_token_auth
mod_ai_token_auth.NewModuleAITokenAuth(),

// mod_ai_route
// Requirement: after mod_ai_token_auth (needs ClientApiKey)
mod_ai_route.NewModuleAiRoute(),
```

若顺序颠倒，`mod_ai_route` 可能拿到空的 `ClientApiKey`，导致所有请求都走 miss 路径。因此，在新增或调整 AI 网关模块时，必须严格保持这一顺序。

## 缓存命中短路与意图懒解析

### 缓存查找在鉴权与路由之间

`mod_ai_cache` 在 `bfe/bfe_modules/bfe_modules.go` 的 moduleList 中位于 `mod_ai_token_auth` 与 `mod_ai_route` 之间，同样注册在 `HandleFoundProduct` 回调点（`bfe/bfe_modules/mod_ai_cache/mod_ai_cache.go` 的 `cacheRequestHandler`）。`HandleFoundProduct` 阶段的执行顺序为：

```
mod_ai_token_auth（鉴权 / 配额绑定）
  → mod_ai_cache（缓存查找，命中短路）
  → mod_ai_route（规则求值）
```

`mod_ai_cache` 在精确命中（或语义命中）时返回 `BfeHandlerFinish` 与缓存响应，该回调点的后续模块不再执行，请求不进入 `ServeHTTPForAI()` 转发循环；未命中则返回 `BfeHandlerGoOn`，把 miss 上下文（缓存键、问题文本、规则）挂到请求上，留待 `HandleReadResponse` 阶段回写。

### 命中短路对路由与下游的影响

命中请求以 `BfeHandlerFinish` 结束在 `HandleFoundProduct` 阶段，不进入 `ServeHTTPForAI()` 的 attempt 循环，因此以下环节整体不执行：

- `mod_ai_route` 的规则求值与意图懒解析；
- `mod_ai_token_auth` 在 `HandleAfterAITargetModel` 上的目标模型白名单/黑名单校验；
- `mod_ai_rate_limit` 的 TPM/RPM/并发检查；
- 上游转发、usage 解析与 `HandleRequestFinish` 的配额扣减。

由此产生以下可观测语义：

- 请求上下文中不存在 `AiRouteResult`，访问日志中的路由命中字段（`ai_route_rule_hits`、`ai_target_model`）为空；
- 下游报表判定缓存命中改用访问日志字段 `ai_cache_status=hit`（精确命中）/`hit_semantic`（语义命中），而不是路由字段；
- 命中不调用上游、不产生 token、不计费：`ai_zero_cost_reason=cache_hit`，且 `ai_rate_limit_hits` 为空；
- `mod_ai_token_auth` 依据 `AiBasicInfo.AiCacheHit` 跳过 `HandleRequestFinish` 阶段的配额结算；
- 缓存策略与规则的调整对已缓存条目的生效时机是条目 TTL 到期（`cacheTTL` 或 `DefaultCacheTTL`），而不是规则加载时刻；
- 缓存规则 `cond` 引用 `req_ai_intent_in` 时，加载期仅输出 WARN 不拒绝（`bfe/bfe_modules/mod_ai_cache/cache_rule_load.go`）：缓存查找先于路由执行，意图条件只在未命中路径参与求值，命中时懒解析不触发，引用意图条件会削弱缓存前移的收益。

### 缓存规则文件的集合约束

控制面 `/open-api/v1/ai-cache-rules` 在写入时校验 `rules[].cond` 在集合内唯一（逐字节比较），出现重复返回 422 `duplicate ai cache rule cond`。该约束直接对应 BFE 侧的加载行为：`mod_ai_cache` 解析 `ai_cache.data` 时，同一产品线内重复的 `cond` 使模块无法确定请求应命中哪条规则，整份文件被拒载，而不是跳过重复项。因此唯一性在控制面写入期拦截，数据面只在整份文件合法时加载。

### 意图懒解析时序

`mod_ai_intent` 不注册任何请求回调，其 `Init()` 仅调用 `bfe_basic.SetAiIntentResolver` 注入解析器与置信门限（`bfe/bfe_modules/mod_ai_intent/mod_ai_intent.go`）。意图分类的触发点是路由规则的条件求值：

1. `routeFoundProductHandler` 调用 `routeTable.Search(apiKey, req)`；
2. `RouteTable.Match` 按序对规则求值 `Cond`；
3. 首次求值到 `req_ai_intent_in` 时，`bfe_basic` 通过注入的 resolver 调用决策服务（System One 协议 `POST /v1/systemone`，超时默认 300ms）完成分类；
4. 分类结果写入 `AiBasicInfo.AiIntent` 并进入进程内 LRU 缓存，同请求内的后续条件求值直接复用；决策服务连续失败时熔断打开（默认失败阈值 5、探测间隔 5000ms），熔断期间 `req_ai_intent_in` 恒不匹配，流量回落后续规则。

因此，不含意图条件的路由规则求值路径对决策服务零开销；缓存命中请求由于路由求值整体被短路，意图懒解析同样不触发。意图条件原语的完整语义与配置示例见[第十一章 AI 路由规则设计](../design/chapter11-ai-route-rules.md)的"语义路由与意图条件"一节。

## 监控项

`mod_ai_route` 定义了 `ModuleAiRouteState`（`bfe/bfe_modules/mod_ai_route/mod_ai_route.go`）用于暴露请求级监控：

| 监控项 | 类型 | 描述 |
|--------|------|------|
| `ReqTotal` | Counter | 进入 `mod_ai_route` 的请求总数。 |
| `ReqHitApikey` | Counter | 命中 `apikey` 路由表的请求数。 |
| `ReqHitEntity` | Counter | 命中 `entity` 路由表的请求数。 |
| `ReqHitGlobal` | Counter | 命中 `global` 路由表的请求数。 |
| `ReqMiss` | Counter | 未命中任何路由表的请求数。 |
| `ReqFallback` | Counter | 预留的 fallback 触发计数，实际 fallback 触发次数主要在 `reverseproxy.go` 中统计。 |

这些指标可通过 `/monitor/mod_ai_route` 接口查看，也可接入 Prometheus。运维时可通过 `ReqMiss` 突增判断路由配置缺失，通过 `ReqHitApikey/Entity/Global` 分布判断不同层级的路由命中比例。

通过监控接口查看时，通常会返回如下形式的文本：

```text
mod_ai_route{
    ReqTotal: 1234567
    ReqHitApikey: 890123
    ReqHitEntity: 234567
    ReqHitGlobal: 100000
    ReqMiss: 9997
    ReqFallback: 0
}
```

`ReqHitApikey`、`ReqHitEntity`、`ReqHitGlobal` 三者之和加上 `ReqMiss` 应约等于 `ReqTotal`。若 `ReqMiss` 持续走高，说明部分 API-Key 未绑定路由表或所有绑定表均未匹配；若 `ReqHitGlobal` 占比过高，则说明大量请求未命中 apikey/entity 级规则，可能需要细化路由策略。

## 关键代码片段

### 1. 模块注册位置

`bfe/bfe_modules/bfe_modules.go`：

```go
// mod_ai_route
// Requirement: after mod_ai_token_auth (needs ClientApiKey)
mod_ai_route.NewModuleAiRoute(),
```

### 2. 路由查找与上下文写入

`bfe/bfe_modules/mod_ai_route/mod_ai_route.go`：

```go
result := m.routeTable.Search(apiKey, req)
if result == nil {
	m.state.ReqMiss.Inc(1)
	return bfe_module.BfeHandlerGoOn, nil
}

switch result.RouteType {
case RouteTypeApikey:
	m.state.ReqHitApikey.Inc(1)
case RouteTypeEntity:
	m.state.ReqHitEntity.Inc(1)
case RouteTypeGlobal:
	m.state.ReqHitGlobal.Inc(1)
}

req.SetAiRouteResult(result)
```

### 3. 加权随机选择 target

`bfe/bfe_server/reverseproxy.go`：

```go
func SelectTarget(targets []bfe_basic.AiRouteTarget) bfe_basic.AiRouteTarget {
	if len(targets) == 1 {
		return targets[0]
	}

	r := aiTargetRand.Intn(100)
	sum := 0
	for _, target := range targets {
		sum += target.Weight
		if r < sum {
			return target
		}
	}
	return targets[len(targets)-1]
}
```

### 4. 构造 attempts 列表与 fallback 循环

`bfe/bfe_server/reverseproxy.go` 中的核心片段（v0.10 起尝试链构造收拢到 `buildAiForwardAttempts()`）：

```go
// 加权随机选中主 target
if len(aiResult.Targets) > 0 {
	selectedTarget = SelectTarget(aiResult.Targets)
}

// build attempt chain: 选中 target + 其余 targets（按权重降序）+ fallbacks，
// 按 (cluster_name, model) 去重——多 target 规则先在自有集群间互为兜底，
// 全部失败后才进入配置的 fallbacks
attempts = buildAiForwardAttempts(aiResult.Targets, selectedTarget, aiResult.Fallbacks)

// ensure request body is rewindable before attempting fallbacks
if len(attempts) > 1 && basicReq.HttpRequest.Body != nil {
	if !prepareRequestBodyForRetry(basicReq.HttpRequest) {
		log.Logger.Warn("ServeHTTPForAI: request body is not rewindable, disable fallback")
		attempts = attempts[:1]
	}
}
```

整条链全部失败时的错误透出规则（v0.10 行为变更，提交 `c8924529`）：客户端收到**主尝试**（加权选中的 target）的错误响应，而非最后一个尝试的——fallback 的错误（如备用集群返回 `model_not_found`）不再掩盖主路径真实故障；仅当主尝试为纯传输错误（无响应可回传）时，才保留最后尝试的结果。

## 流程图

### 图 1：AI 网关请求处理流程

```mermaid
flowchart TD
    A[HTTP 请求接入] --> B[HandleBeforeLocation]
    B --> C[findProduct 租户识别]
    C --> D[HandleFoundProduct]
    D --> E[mod_ai_token_auth 鉴权]
    E --> CH{mod_ai_cache 缓存命中?}
    CH -->|命中| HIT[返回缓存响应<br/>路由不执行]
    CH -->|未命中| G[mod_ai_route 路由查找]
    G --> H{命中 AI 路由?}
    H -->|否| I[返回 404]
    H -->|是| J[ServeHTTPForAI 转发]
    J --> K[加权选择 target]
    K --> L[aiClusterInvoke 转发<br/>HandleAfterAITargetModel 校验 / 限流 / 压缩<br/>HandleForward 流量镜像]
    L --> M{成功?}
    M -->|否且可降级| N[尝试链上下一个<br/>其余 targets 降序 → fallbacks]
    N --> L
    M -->|是| O[返回响应]
```

### 图 2：三级路由表查找流程

```mermaid
flowchart TD
    A[从 AiBasicInfo 获取 ClientApiKey] --> B{ApikeyRouteTableBindings 是否存在?}
    B -->|否| Z[未命中]
    B -->|是| C[按绑定顺序取下一张路由表]
    C --> D{路由表是否存在?}
    D -->|否| E[取下一张]
    D -->|是| F[顺序匹配该表 rules]
    F --> G{命中规则?}
    G -->|是| H[返回 AiRouteResult]
    G -->|否| I{还有后续路由表?}
    I -->|是| C
    I -->|否| Z
```

## 本章小结

`mod_ai_route` 是壬远 AI 网关数据面中承上启下的路由模块：

- 它注册在 `HandleFoundProduct` 回调点，依赖 `mod_ai_token_auth` 写入的 `ClientApiKey` 进行路由查找；
- `mod_ai_cache` 位于鉴权与路由之间，缓存命中即短路返回，命中请求不执行路由查找、目标模型白/黑名单校验、限流与配额扣减，`ai_route_rule_hits`/`ai_target_model` 日志字段为空，报表改用 `ai_cache_status` 判定缓存命中；
- `/ai-cache-rules` 写入时保证 `rules[].cond` 集合内唯一（逐字节比较，重复返回 422），避免重复条件导致 BFE 整份 `ai_cache.data` 拒载；
- 通过 `ApikeyRouteTableBindings` 实现了 **apikey → entity → global** 三级优先级路由，每张路由表内部再按规则顺序匹配条件表达式；意图分类由 `mod_ai_intent` 懒解析提供，在 `req_ai_intent_in` 首次求值时触发；
- 系统时间原语 `time_weekday_in` 按星期做时段调度，其位掩码编译与时区解析全部在加载期完成，校验随 `condition.Build` 在热加载阶段一并执行；
- 配置文件采用 JSON DTO 与运行时结构分层设计，兼容 `route_rules`/`RouteRules` 与 `api_key`/`apikey` 等历史字段差异；
- 配置加载阶段完成条件表达式编译与权重校验，保证启动与热加载时的配置正确性；
- 热加载在校验完成后再原子替换内存路由表，失败不会影响当前运行中的规则；
- 命中后仅把 `AiRouteResult` 写入请求上下文，转发、加权选择、fallback 降级由 `ServeHTTPForAI()` 完成，保持模块职责清晰；
- fallback 降级依赖请求体可回退，请求体不可回退时会主动禁用 fallback；
- 通过 `ReqTotal`、`ReqHitApikey`、`ReqHitEntity`、`ReqHitGlobal`、`ReqMiss` 等指标暴露运行状态，便于运维观测。

理解 `mod_ai_route` 的实现，有助于在定位“请求被转发到了哪个集群/模型”以及“为何出现 404/降级失败”等问题时快速找到根因。

## 参考文档

- `bfe/bfe_modules/mod_ai_route/mod_ai_route.go`
- `bfe/bfe_modules/mod_ai_route/conf_load.go`
- `bfe/bfe_modules/mod_ai_route/data_load.go`
- `bfe/bfe_modules/mod_ai_route/route_rule.go`
- `bfe/bfe_modules/mod_ai_route/route_table.go`
- `bfe/bfe_modules/bfe_modules.go`
- `bfe/bfe_basic/request_ai_route.go`
- `bfe/bfe_basic/condition/`（`WeekdayMatcher`，`time_weekday_in` 原语）
- `bfe/bfe_server/reverseproxy.go`
- `bfe/bfe_model_protocol/`（协议适配层，`shouldTriggerFallback` 中的 ErrorNormalizer 挂钩来源）
- `bfe/bfe_modules/mod_ai_cache/mod_ai_cache.go`、`cache_rule_load.go`、`request.go`（缓存查找与命中短路）
- `bfe/bfe_modules/mod_ai_intent/mod_ai_intent.go`、`intent_resolve.go`、`decision_client.go`（意图懒解析）
- `bfe/docs/zh_cn/sys_design/model_protocol_adapter.md`
- `bfe/docs/zh_cn/sys_design/mod_ai_route.md`
- `bfe/docs/zh_cn/sys_design/mod_ai_intent.md`
- `bfe/docs/zh_cn/sys_design/ai_cache.md`
- `bfe/docs/zh_cn/modules/mod_ai_route/mod_ai_route.md`
- `bfe/docs/zh_cn/configuration/mod_ai_route/ai_route.data.md`
