# AI 对话 GraphQL Worker

基于 **Cloudflare Workers + Hono + GraphQL Yoga + OpenAI SDK + Cloudflare KV** 构建的边缘 AI 对话 API 服务。Worker 负责托管 GraphQL 端点、持久化会话上下文，并将请求安全地转发到 OpenAI。

## 功能特性
- `/graphql` 端点支持 Query/Mutation，默认提供 `health` 查询与 `chat` 对话能力。
- 通过 Cloudflare KV (`CONVERSATIONS`) 记录最近多轮对话历史，实现无状态客户端的上下文记忆。
- 使用 OpenAI 官方 SDK，并支持自定义 `OPENAI_BASE_URL`/`DEFAULT_OPENAI_MODEL`。
- Hono 中间件提供 CORS 处理、错误兜底及额外路由（如 `/healthz`）。

## 技术栈
- Cloudflare Workers（运行时 & 部署）
- Hono（HTTP 路由/CORS）
- GraphQL Yoga（GraphQL Server）
- OpenAI Node SDK（AI 对接）
- Cloudflare KV（会话存储）

## 目录结构
```
├── package.json
├── README.md
├── src/
│   └── worker.ts        # Hono + GraphQL Yoga Worker 入口
├── tsconfig.json
└── wrangler.toml        # Worker 配置、KV 绑定、默认变量
```

## 环境变量 & 绑定
| 名称 | 类型 | 说明 |
| ---- | ---- | ---- |
| `OPENAI_API_KEY` | secret | 必填，OpenAI API Key，使用 `wrangler secret put OPENAI_API_KEY` 设置。 |
| `OPENAI_BASE_URL` | var | 可选，自定义 OpenAI 兼容接口地址。默认 `https://api.openai.com`。 |
| `DEFAULT_OPENAI_MODEL` | var | 可选，GraphQL `chat` 未指定模型时使用的默认模型。默认 `gpt-4o-mini`。 |
| `CORS_ORIGIN` | var | 可选，设置允许的前端域；默认允许所有来源。 |
| `CONVERSATIONS` | KV | 必填，Cloudflare KV 命名空间，用于保存会话历史。`wrangler.toml` 中的 `REPLACE_WITH_YOUR_*` 需替换为真实 ID。 |

> 在 Cloudflare Dashboard 创建一个 KV Namespace，然后将其 `id`、`preview_id` 更新到 `wrangler.toml`。

## 本地开发
```bash
npm install
npx wrangler kv namespace create CONVERSATIONS          # 生成本地/预览 ID（一次即可）
npx wrangler secret put OPENAI_API_KEY
npm run dev                                             # http://127.0.0.1:8787
```

## GraphQL 示例
`Mutation.chat` 将客户端消息与 KV 中的历史合并后发送给 OpenAI，并返回助手回复：

```bash
curl -X POST http://127.0.0.1:8787/graphql \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation($input: ChatInput!) { chat(input: $input) { conversationId response usage { totalTokens } } }",
    "variables": {
      "input": {
        "messages": [
          {"role": "system", "content": "你是耐心的中文助理"},
          {"role": "user", "content": "介绍一下 Cloudflare Workers"}
        ]
      }
    }
  }'
```

成功响应示例：
```json
{
  "data": {
    "chat": {
      "conversationId": "8a0e...",
      "response": "Cloudflare Workers 是一款...",
      "usage": { "totalTokens": 152 }
    }
  }
}
```

后续请求携带 `conversationId` 即可延续上下文。

## 部署到 Cloudflare Workers
```bash
npm install
npx wrangler login
# 更新 wrangler.toml 中的 KV namespace id/preview_id
npx wrangler secret put OPENAI_API_KEY
npm run deploy
```

## 下一步可拓展
1. 在 GraphQL Schema 中新增用户体系、计费字段或自定义指令。
2. 针对不同前端应用创建多路由/多模型策略，并将参数存储在 KV/D1。
3. 引入 GraphQL Subscriptions 或 SSE 通道以支持实时流式响应。
