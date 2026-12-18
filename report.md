# Отчет по ДЗ 5

Я нарешал на **8**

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

## 6. Поиск аудитории на localhost

### Тесты

```bash
python -m unittest discover -s tests -v
```

```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

Дописал `lookup_club_room`, прогнал тесты. Все 4 прошли

### `tools/list`

Дописал `lookup_club_room` в `server.py`, перезапустил сервер и еще раз запросил список инструментов

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 21:24:02 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

Теперь помимо `ping` в списке есть и `lookup_club_room`. Посмотрел на его схему и увидел, что для вызова нужно передать `club_id` строкой

### `tools/call` для `orbit`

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
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "orbit"
      }
    }
  }'
```

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 21:25:26 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

Для `orbit` получил `Б-204`. Теперь попробую передать тот же идентификатор в верхнем регистре

### `tools/call` для `ORBIT`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "ORBIT"
      }
    }
  }'
```

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 21:25:38 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

Получил `Клуб не найден`, как и ожидалось

## 8. Контейнер на ВМ

### Сборка и запуск

Запускал все локально. Докерфайл запостил по аналогии с прошлыми дз, потом собрал контейнер

```bash
docker build -t ipr-hw-05 .
```

```bash
docker run -d --name ipr-hw-05 -p 127.0.0.1:8000:8000 ipr-hw-05
```

```bash
docker start ipr-hw-05
```

### `docker ps`

```bash
docker ps
```

```text
CONTAINER ID   IMAGE       COMMAND                  CREATED         STATUS         PORTS                      NAMES
d37ce1ea693d   ipr-hw-05   "python server.py --…"   5 minutes ago   Up 4 minutes   127.0.0.1:8000->8000/tcp   ipr-hw-05
```

Дальше в том же терминале повторил запросы из предыдущей части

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
date: Fri, 18 Dec 2026 21:47:16 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

### `notifications/initialized`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

```http
HTTP/1.1 202 Accepted
date: Fri, 18 Dec 2026 21:47:19 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

### `tools/list`

```bash
curl -i http://127.0.0.1:8000/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 21:47:22 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

В списке те же два инструмента — `ping` и `lookup_club_room`

### `tools/call` для `orbit`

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
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "orbit"
      }
    }
  }'
```

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 21:47:25 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

Для `orbit` снова получил `Б-204`. Все штатно

## 10. Вопрос ассистенту

на ноуте запустил сервер через Докер:

```console
$ docker --context desktop-linux ps --filter name=ipr-hw-05
CONTAINER ID   IMAGE       COMMAND                  CREATED          STATUS         PORTS                      NAMES
6f7bcbc607fc   ipr-hw-05   "python server.py --…"   10 seconds ago   Up 9 seconds   127.0.0.1:8000->8000/tcp   ipr-hw-05
```

В качестве клиента взял Кодекс. Подключил к нему сервер под именем `clubs` по адресу `http://127.0.0.1:8000/mcp`

```bash
codex mcp add clubs --url http://127.0.0.1:8000/mcp
```

Спросил про два клуба. На скрине видны результаты

### `orbit`

> Где встречается клуб с идентификатором orbit? Посмотри через MCP-сервер clubs.

```json
{
  "type": "mcpToolCall",
  "server": "clubs",
  "tool": "lookup_club_room",
  "arguments": {
    "club_id": "orbit"
  },
  "status": "completed",
  "durationMs": 7
}
```

Результат из окна вызова

```json
{"result": "Б-204"}
```

Ответ Codex

> Клуб `orbit` встречается в аудитории **Б-204**.

### `rook`

> А где встречается клуб rook?

```json
{
  "type": "mcpToolCall",
  "server": "clubs",
  "tool": "lookup_club_room",
  "arguments": {
    "club_id": "rook"
  },
  "status": "completed",
  "durationMs": 5
}
```

Результат из окна вызова

```json
{"result": "А-112"}
```

Ответ Codex

> Клуб `rook` встречается в аудитории **А-112**.

### Скриншот диалога

![Вызовы lookup_club_room для orbit и rook в Codex Desktop](image.png)
