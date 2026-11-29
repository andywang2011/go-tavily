---
name: go-tavily-dev
description: >-
  Modify, extend, or fix the go-tavily library (Tavily Search API client:
  web search, optional answer/raw content). Use when the user asks to change
  go-tavily itself or a defect is found. Not for writing app-side RAG or
  search product features.
---

# go-tavily 库开发

事实以 [CLAUDE.md](../../../CLAUDE.md) 为单一事实源；通用规范见 [docs/GO_LIBS.md](../../../../docs/GO_LIBS.md)。

## Hard rules

- 依赖 go-httplib（间接 go-logging）；勿在本库引入第二个出站 HTTP 栈。
- `Client` 接口与 `Search` 请求/响应 JSON 契约变更 = 破坏性 → CHANGELOG + major。
- 无 viper/env/Fatal/单例；Secret 禁入日志；超时经 Config 注入。
- 提醒人打 tag；不碰应用侧 go.mod。

## 流程

1. 读 [doc.go](../../../doc.go) + `go doc .`（对照 [Tavily Search API](https://docs.tavily.com/api-reference/endpoint/search)）。
2. 实现 + 测试（`NewClientWithDoer` + httptest，覆盖校验失败/HTTP 错误）。
3. 同步 doc.go / example_test.go / CHANGELOG.md。
4. `go build ./... && go test ./...`。
5. 提醒打 tag。

## Done checklist

- [ ] API key 未写入日志或错误字符串
- [ ] mock doer 覆盖主要路径
- [ ] CHANGELOG / example 已同步；已提醒打 tag