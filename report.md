# Отчет по ДЗ 5

Я нарешал на **8**

## 4. Готовый инструмент на localhost

### `initialize`

Команда:

```console
~ 🩵 curl --include --request POST http://127.0.0.1:8000/mcp \
    --header 'Content-Type: application/json' \
    --header 'Accept: application/json, text/event-stream' \
    --data '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
        "protocolVersion": "2025-11-25",
        "capabilities": {},
        "clientInfo": {
            "name": "ipr-client",
            "version": "0.0.1"
        }
    }
}'
```

Ответ:

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 14:15:45 GMT
server: uvicorn
content-type: application/json
content-length: 275
```

```json
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "capabilities": {
            "prompts": {
                "listChanged": false
            },
            "resources": {
                "listChanged": false,
                "subscribe": false
            },
            "tools": {
                "listChanged": false
            }
        },
        "protocolVersion": "2025-11-25",
        "serverInfo": {
            "name": "Клубное расписание",
            "version": "0.1.0"
        }
    }
}
```

Сервер вернул версию протокола `2025-11-25`.

### `notifications/initialized`

Команда:

```console
~ 🩵 curl --include --request POST http://127.0.0.1:8000/mcp \
    --header 'Content-Type: application/json' \
    --header 'Accept: application/json, text/event-stream' \
    --header 'MCP-Protocol-Version: 2025-11-25' \
    --data '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
}'
```

Ответ:

```http
HTTP/1.1 202 Accepted
date: Fri, 18 Dec 2026 14:22:28 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

### `tools/list`

Команда:

```console
~ 🩵 curl --include --request POST http://127.0.0.1:8000/mcp \
    --header 'Content-Type: application/json' \
    --header 'Accept: application/json, text/event-stream' \
    --header 'MCP-Protocol-Version: 2025-11-25' \
    --data '{
    "id": 2,
    "jsonrpc": "2.0",
    "method": "tools/list"
}'
```

Ответ:

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 14:24:09 GMT
server: uvicorn
content-type: application/json
content-length: 334
```

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "tools": [
            {
                "description": "Проверить связь с сервером",
                "inputSchema": {
                    "properties": {},
                    "type": "object",
                    "title": "pingArguments"
                },
                "name": "ping",
                "outputSchema": {
                    "properties": {
                        "result": {
                            "title": "Result",
                            "type": "string"
                        }
                    },
                    "required": [
                        "result"
                    ],
                    "type": "object",
                    "title": "pingOutput"
                }
            }
        ]
    }
}
```

В `inputSchema` у инструмента `ping` поле `properties` пустое, значит без агрументов. Поэтому пишем в запросе `arguments: {}`.

### `tools/call`

Команда:

```console
~ 🩵 curl --include --request POST http://127.0.0.1:8000/mcp \
    --header 'Content-Type: application/json' \
    --header 'Accept: application/json, text/event-stream' \
    --header 'MCP-Protocol-Version: 2025-11-25' \
    --data '{
    "id": 3,
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
        "name": "ping",
        "arguments": {}
    }
}'
```

Ответ:

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 14:45:08 GMT
server: uvicorn
content-type: application/json
content-length: 131
```

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "content": [
            {
                "text": "pong",
                "type": "text"
            }
        ],
        "isError": false,
        "structuredContent": {
            "result": "pong"
        }
    }
}
```

Получили в ответ `pong`.

## 6. Поиск аудитории на localhost

### Вывод тестов

```console
(.venv) starter 🩵 .venv/bin/python -m unittest discover -s tests -v
```

Ответ:

```console
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

### `tools/list` после регистрации поиска

Ответ:

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 15:29:41 GMT
server: uvicorn
content-type: application/json
content-length: 767
```

```json
{
    "jsonrpc": "2.0",
    "id": 2,
    "result": {
        "tools": [
            {
                "description": "Проверить связь с сервером",
                "inputSchema": {
                    "properties": {},
                    "type": "object",
                    "title": "pingArguments"
                },
                "name": "ping",
                "outputSchema": {
                    "properties": {
                        "result": {
                            "title": "Result",
                            "type": "string"
                        }
                    },
                    "required": [
                        "result"
                    ],
                    "type": "object",
                    "title": "pingOutput"
                }
            },
            {
                "description": "Найти аудиторию клуба по точному идентификатору",
                "inputSchema": {
                    "properties": {
                        "club_id": {
                            "title": "Club Id",
                            "type": "string"
                        }
                    },
                    "required": [
                        "club_id"
                    ],
                    "type": "object",
                    "title": "lookup_club_roomArguments"
                },
                "name": "lookup_club_room",
                "outputSchema": {
                    "properties": {
                        "result": {
                            "title": "Result",
                            "type": "string"
                        }
                    },
                    "required": [
                        "result"
                    ],
                    "type": "object",
                    "title": "lookup_club_roomOutput"
                }
            }
        ]
    }
}
```

### Поиск `orbit`

Команда:

```console
🩵 curl --include --request POST http://127.0.0.1:8000/mcp \
    --header 'Content-Type: application/json' \
    --header 'Accept: application/json, text/event-stream' \
    --header 'MCP-Protocol-Version: 2025-11-25' \
    --data '{
    "id": 3,
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
        "name": "lookup_club_room",
        "arguments": {
            "club_id": "orbit"
        }
    }
}'
```

Ответ:

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 15:33:22 GMT
server: uvicorn
content-type: application/json
content-length: 135
```

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "content": [
            {
                "text": "Б-204",
                "type": "text"
            }
        ],
        "isError": false,
        "structuredContent": {
            "result": "Б-204"
        }
    }
}
```

### Поиск `ORBIT`

Команда:

```console
🩵 curl --include --request POST http://127.0.0.1:8000/mcp \
    --header 'Content-Type: application/json' \
    --header 'Accept: application/json, text/event-stream' \
    --header 'MCP-Protocol-Version: 2025-11-25' \
    --data '{
    "id": 3,
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
        "name": "lookup_club_room",
        "arguments": {
            "club_id": "ORBIT"
        }
    }
}'
```

Ответ:

```http
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 15:34:04 GMT
server: uvicorn
content-type: application/json
content-length: 175
```

```json
{
    "jsonrpc": "2.0",
    "id": 3,
    "result": {
        "content": [
            {
                "text": "Клуб не найден",
                "type": "text"
            }
        ],
        "isError": false,
        "structuredContent": {
            "result": "Клуб не найден"
        }
    }
}
```

## 8. Контейнер на ВМ

[Dockerfile](starter/Dockerfile)

Копирование файлов из каталога `starter` на ВМ.

```console
🩵 scp -i ~/.ssh/ipr-hw-4 Dockerfile server.py tools.py schedule.json requirements.txt "${VM_USER}@${VM_IP}:~/mcp_server/starter/"
Dockerfile        100%
server.py         100%
tools.py          100%
schedule.json     100%
requirements.txt  100%
```

Сборка и запуск из каталога `starter` на ВМ.

```console
🩵 sudo docker build -t mcp-server .
🩵 sudo docker run -d --name mcp-container -p 127.0.0.1:8000:8000 mcp-server
```

Проверка на ВМ.

```console
🩵 sudo docker ps
CONTAINER ID   IMAGE        COMMAND                  CREATED          STATUS          PORTS                      NAMES
273a8c7fc335   mcp-server   "python server.py --…"   17 seconds ago   Up 16 seconds   127.0.0.1:8000->8000/tcp   mcp-container

🩵 curl --include --request POST http://127.0.0.1:8000/mcp \
    --header 'Content-Type: application/json' \
    --header 'Accept: application/json, text/event-stream' \
    --header 'MCP-Protocol-Version: 2025-11-25' \
    --data '{
    "id": 2,
    "jsonrpc": "2.0",
    "method": "tools/list"
}'
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

🩵 curl --include --request POST http://127.0.0.1:8000/mcp \
    --header 'Content-Type: application/json' \
    --header 'Accept: application/json, text/event-stream' \
    --header 'MCP-Protocol-Version: 2025-11-25' \
    --data '{
    "id": 3,
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": {
        "name": "lookup_club_room",
        "arguments": {
            "club_id": "orbit"
        }
    }
}'
HTTP/1.1 200 OK
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

Сервер на ВМ работает: `tools/list` и поиск вернули HTTP 200, а для `orbit` получена аудитория `Б-204`.

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
