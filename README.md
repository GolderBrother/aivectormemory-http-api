# AIVectorMemory HTTP API

将 AIVectorMemory MCP 工具包装成 HTTP 接口，供多个 Agent 调用。

## 功能

- `/health` - 健康检查
- `/remember` - 存入记忆
- `/recall` - 语义搜索
- `/forget` - 删除记忆
- `/status` - 会话状态
- `/track` - 问题跟踪
- `/task` - 任务管理
- `/readme` - README 生成
- `/auto_save` - 自动保存偏好

## 安装

```bash
git clone <repository-url>
cd aivectormemory-http-api
npm install
```

## 使用

```bash
# 启动服务
node aivectormemory-http-server.js

# 或者指定端口
PORT=9090 node aivectormemory-http-server.js
```

### API 示例

```bash
# 健康检查
curl http://localhost:9081/health

# 存入记忆
curl -X POST http://localhost:9081/remember \
  -H "Content-Type: application/json" \
  -d '{"content": "这是一个重要的知识点", "tags": ["note", "important"]}'

# 语义搜索
curl -X POST http://localhost:9081/recall \
  -H "Content-Type: application/json" \
  -d '{"query": "搜索相关内容", "top_k": 5}'

# 获取状态
curl http://localhost:9081/status

# 创建问题跟踪
curl -X POST http://localhost:9081/track \
  -H "Content-Type: application/json" \
  -d '{"action": "create", "title": "Bug标题", "content": "问题描述"}'
```

## 环境变量

| 变量 | 默认值 | 说明 |
|------|--------|------|
| PORT | 9081 | HTTP 服务端口 |
| AIVECTOR_MEMORY_PORT | 9080 | AIVectorMemory 服务端口 |

## 依赖

- Node.js 18+
- AIVectorMemory 服务（可选，用于高级功能）

## License

MIT
