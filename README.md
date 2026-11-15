# public-ws-client

从 `src/utils/web-socket/websocket-client.ts` 抽出的**无业务、无 Sentry、无自定义 windowEventBus** 的 WebSocket 客户端 + 心跳 Worker，可在本仓库或其它项目中复用。

## 本仓库用法

业务仍通过 `import { WebSocketClient, webSocketClientEmitter } from '@/utils/web-socket/websocket-client'` 使用；该文件已对 `PublicWebSocketClient` 做薄封装并接入 Sentry。

若只想用公共层：

```ts
import {
  PublicWebSocketClient,
  publicWebSocketEmitter,
  configurePublicWsTelemetry,
  getWsEventMessageSubName,
} from '@/utils/public-ws-client';

PublicWebSocketClient.init();
PublicWebSocketClient.connect({
  name: 'demo',
  url: 'wss://example.com/ws',
  heartbeatMessage: () => JSON.stringify({ method: 'ping' }),
});

publicWebSocketEmitter.on(getWsEventMessageSubName('demo'), data => {
  console.log(data);
});
```

## 拷贝到其他项目

复制整个目录 `src/utils/public-ws-client/`，依赖：`eventemitter3`、`pako`，构建需支持 `new Worker(new URL('./websocket-worker.ts', import.meta.url))`。

## 与旧实现差异（改进）

- Blob + gzip 消息在 **FileReader.onload 内再 emit**，避免异步解析却同步 emit。
- 心跳 Worker 对同名连接 **先 clearInterval 再 setInterval**，避免重复心跳。
- `reconnectInterval` / `maxBufferedMessages` 等使用 **合并后的 options**，不再写死覆盖。
- 网络与可见性使用 **原生 `window` / `document` 事件**，不依赖项目内 `windowEventBus`。
