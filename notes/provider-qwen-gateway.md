# 对标笔记：qwen3.8-27b 统一网关（供应商能力探测记录）

> 探测日期：2026-12-01　|　协议：OpenAI 兼容 `/chat/completions`　|　用途：Lcode 闭环一 models 模块的适配依据
>
> 原则：**以真实端点实测为准，不迷信接口文档**。本文件记录实测观察到的行为；接入第二个供应商时用同一组探测项复测，对比差异。

## 0. 接入约定

- Base URL：`http://<host>:<port>/v1`——**不写死在代码里**，经环境变量 / 本地配置注入（公网无鉴权地址，不进公开仓库）
- 模型：`qwen3.8-27b`（用户指定只关注此模型）
- 鉴权：无
- 带工具的请求**必须**同时带：`"tool_choice": "auto"` + `"chat_template_kwargs": {"enable_thinking": false}`
- 思考模式 + 工具调用的组合**未测**，不在 v1 范围

## 1. 探测结果

| # | 探测项 | 结果 | 关键观察 |
|---|---|---|---|
| ① | 纯文本流式 | ✅ | 标准 OpenAI SSE；首片 `delta.role`，末片 `finish_reason:"stop"`，`data: [DONE]` 结束 |
| ② | 工具调用（流式） | ❌→✅ | 首次 400：服务端缺 `--enable-auto-tool-choice` / `--tool-call-parser`；重启后通过 |
| ③ | 工具结果回填多轮 | ✅ | 回填后模型给出最终回答，`finish_reason:"stop"`，不再请求工具——**一整圈 agent 循环跑通** |

## 2. 流式工具调用的真实分片（② 的原始数据，解析器的直接依据）

```text
片1  delta: {role:"assistant", content:""}                                   ← 开头，只有角色
片2  delta: {tool_calls:[{id:"call_7a4b…", type:"function", index:0,
                          function:{name:"search", arguments:""}}]}         ← ★ id 和 name 只出现这一次
片3  delta: {tool_calls:[{index:0, function:{arguments:"{"}}]}              ← 之后每片只有 arguments 的碎片
片4  delta: {tool_calls:[{index:0, function:{arguments:"\"pattern\": \"todo\""}}]}
片5  delta: {tool_calls:[{index:0, function:{arguments:", \"path\": \".\""}}]}
片6  delta: {tool_calls:[{index:0, function:{arguments:"}"}}]}
片7  delta: {content:""}, finish_reason:"tool_calls"                         ← 结束原因 = 工具调用
     data: [DONE]
```

**由此确认的解析规则**（与 PLAN §4.3 核心循环一致）：

1. **参数是增量字符串**，必须按 `index` 分别累积，**收齐后**（收到 `finish_reason:"tool_calls"`）再 `JSON.parse`——任何一片单独拿出来都不是合法 JSON（片3 只是 `{`）
2. `id` / `name` 只在首片出现，后续片**不带**——累积时必须记住首片的信息
3. 用 `index` 区分并行调用（本次只出现 index 0；多工具并行场景待闭环一实测）
4. 调度前提 = `finish_reason` 为 `"tool_calls"`，**不是**“参数看起来能解析”（F6 流中断规则的依据）

## 3. 工具结果回填的格式（③）

```json
{"role": "assistant", "content": "",
 "tool_calls": [{"id": "call_…", "type": "function",
                 "function": {"name": "search", "arguments": "{\"pattern\": \"todo\", \"path\": \".\"}"}}]},
{"role": "tool", "tool_call_id": "call_…", "content": "<工具输出文本>"}
```

要点：assistant 消息里要**原样回传** `tool_calls`；tool 消息靠 `tool_call_id` 配对（这就是 PLAN 里“结果回到正确的 ID”在协议层的含义）；`arguments` 回传时是**字符串**而非对象。

## 4. 文档与实测的差异

- 文档列了 `Qwen3.6-35B-A3B`，实测 `/v1/models` 中**不存在**（未部署）——用户决定只关注 qwen3.8-27b
- 文档未提及工具调用；首次带 `tools` 请求返回 400，需服务端启动参数支持

## 5. 待实测项（闭环一中验证）

- 并行工具调用：一条响应含多个 `index` 时分片是否交错
- 流中断：连接在 `finish_reason` 之前断开时的表现（配合 F6 用例）
- 取消：客户端断开连接后服务端是否停止生成
- 错误路径：`finish_reason:"length"`、`content_filter` 的出现条件；400/502 响应体格式

## 6. 探测脚本

请求体样本见 `notes/probe/`（p1 文本流式 / p2 工具调用 / p3 结果回填），命令形如：

```bash
curl -N http://$LCODE_BASE_URL/chat/completions -H "Content-Type: application/json" -d @p2.json
```
