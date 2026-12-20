# Отчет по ДЗ 5

Я нарешал на 10 balls

## 4. Готовый инструмент на localhost

- `initialize`:

```bash
curl --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {
          "name": "ExampleClient",
          "title": "Example Client Display Name",
          "version": "1.0.0",
          "description": "An example MCP client application",
          "icons": [
            {
              "src": "https://example.com/icon.png",
              "mimeType": "image/png",
              "sizes": ["48x48"]
            }
          ],
          "websiteUrl": "https://example.com"
      }
    }
  }' http://127.0.0.1:8000/mcp
```

Ответ:
`
{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
`

Сервер вернул ту же версию `2025-11-25`

- `notifications/initialized`:

```bash
curl --include \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }' http://127.0.0.1:8000/mcp
```

Ответ:

```
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 18:41:45 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

Видим, что код 202 и тело пустое

- `tools/list`:

```bash
curl --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list",
    "params": {}
  }' http://127.0.0.1:8000/mcp
  ```

Ответ:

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

Видим единственный инструмент `ping` и в его `inputSchema` видим что `"properties": {}`, значит аргументов нет

- `tools/call`:

```bash
curl --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "ping",
      "arguments": {}
    }
  }' http://127.0.0.1:8000/mcp
```

Ответ:
`{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}`

Результат у нас `pong`

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

На, то, что `"properties": {}` и понял, что параметров нет

## 6. Поиск аудитории на localhost

- Вывод тестов:

```
batr@MacBook-Pro-batr starter % .venv/bin/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

- Список инструментов после регистрации поиска:

`tools/list`:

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

У нас есть `ping` (всё также без аргументов) и `lookup_club_room` с аргументом `Club Id`

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

1. `orbit`

```bash
curl --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "orbit"
      }
    }
  }' http://127.0.0.1:8000/mcp
```

Ответ:

```json
{
  "jsonrpc": "2.0",
  "id": 4,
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

Видим результат - комната Б-204

2. `ORBIT`

```bash
curl --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "tools/call",
    "params": {
      "name": "lookup_club_room",
      "arguments": {
        "club_id": "ORBIT"
      }
    }
  }' http://127.0.0.1:8000/mcp
```

Ответ:

```json
{
  "jsonrpc": "2.0",
  "id": 4,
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

Видим, что "Клуб не найден"

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:

`sudo docker compose up`

![](starter/img/composeup.png)

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

1. `sudo docker ps`:

```
CONTAINER ID   IMAGE         COMMAND                  CREATED          STATUS          PORTS                      NAMES
d1e52ef8e528   ipr-mcp-mcp   "python ./server.py …"   29 seconds ago   Up 26 seconds   127.0.0.1:8000->8000/tcp   ipr-mcp-mcp-1
```

![](starter/img/dockerps.png)

2. `tools/list`:

`{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}`

![](starter/img/tools.png)

3. `orbit`:

`{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}`

Видим результат - комната Б-204

![](starter/img/orbit.png)

4`ORBIT`:

`{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}`

Видим, что "Клуб не найден"

![](starter/img/caps_orbit.png)



## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):

Сервер подключён через `ssh -N -L 127.0.0.1:18000:127.0.0.1:8000 user@VM_IP`

- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

Вопрос: "Где встречается клуб с идентификатором orbit?"

Ответ: "Клуб orbit встречается в аудитории Б-204."

![](starter/img/agent.png)

Использовался vs code и github copilot

![](starter/img/vscode-mcp-settings.png)
![](starter/img/vscode-mcp-config.png)

![](starter/img/class.jpg)