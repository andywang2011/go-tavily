# go-tavily AI 开发上下文

> 单一事实源（中文）。`AGENTS.md` 是指向本文件的符号链接。
> monorepo 规则见 [../AGENTS.md](../AGENTS.md)；建库/发布规范见 [../docs/GO_LIBS.md](../docs/GO_LIBS.md)；职责索引见 [../GO_MODULES.md](../GO_MODULES.md)。

## 定位

- 独立 module `github.com/andywang2011/go-tavily`：[Tavily Search API](https://docs.tavily.com/) 网页检索客户端（Bearer 鉴权、可选 answer / raw content）。
- 依赖 **go-httplib**（间接 **go-logging**）；与 go-alipay / go-aliyun / go-okta / go-wechat 同属 httplib 上层 SDK。改 go-httplib 时按依赖顺序 go-logging → go-httplib → 本库。
- 已发布 v0.2.0。

## Commands

```bash
go build ./... && go test ./...
go doc .
```

## API 概览（详见 doc.go / README）

| 入口 | 说明 |
|---|---|
| `NewClient(cfg) (Client, error)` | 使用 go-httplib 构造出站 HTTP client |
| `NewClientWithDoer(cfg, doer)` | 注入 HTTP doer 供单测 mock |
| `search.go` | `Search(ctx, *SearchRequest) (*SearchResponse, error)`；`TopicGeneral` / `TopicNews` |
| `client_iface.go` | `Client` 接口（`API` 为别名，兼容旧名） |

官方端点文档：`SearchPath`（`POST /search`）— https://docs.tavily.com/api-reference/endpoint/search

## 设计约束（doc.go 为事实源）

- 调用方注入 `Config`（Secret / Host / Timeout）；无 viper / 不读环境变量 / 无 `Fatal` / 无单例。
- `ConfigDefault()` 提供 host/timeout 默认；Secret 必填（`Validate`）。
- Bearer token 发往 `https://api.tavily.com`；API key 禁入日志/错误信息。

## 改库规则

- 公共 API（`Client`、请求/响应 JSON 字段语义）破坏性变更 → CHANGELOG + major；行为变更 → CHANGELOG + 提醒人打 tag；不碰应用侧 go.mod、不加 replace。
- 测试：`NewClientWithDoer` + httptest 覆盖成功/非 2xx/校验失败；不依赖真实 Tavily 密钥。
- README 仅四段；Quick start 与 `example_test.go` 逐字一致；导出标识符英文 godoc。

## 文档索引

[doc.go](doc.go) · [README.md](README.md) · [CHANGELOG.md](CHANGELOG.md) · [examples/search/](examples/search/) · [../docs/GO_LIBS.md](../docs/GO_LIBS.md)