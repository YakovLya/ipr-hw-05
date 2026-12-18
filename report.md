# Отчет по ДЗ 5

Я нарешал на **4** (пока что на 4!)

## 4. Готовый инструмент на localhost

### `initialize`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {
        "name": "yakovlya-client",
        "version": "1.0"
      }
    }
  }'
```

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 20:37:58 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Сервер вернул нужную версию протокола: `2025-11-25`. Я указал её в заголовке `MCP-Protocol-Version` в следующих запросах

### `notifications/initialized`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }'
```

```bash
HTTP/1.1 202 Accepted
date: Fri, 18 Dec 2026 20:41:14 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

Сервер вернул `HTTP 202` с пустым телом. Уведомление отправил без `id`, поэтому тела ответа и не ждал

### `tools/list`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list"
  }'
```

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 20:41:36 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

В списке оказался только `ping`. Посмотрел на его схему и увидел, что для его вызова аргументы не нужны. Поэтому дальше в `arguments` ничего не передал

### `tools/call`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "ping",
      "arguments": {}
    }
  }'
```

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 20:42:07 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

В ответ на `ping` получил `pong`. Все штатно
