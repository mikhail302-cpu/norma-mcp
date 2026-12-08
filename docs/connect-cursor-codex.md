# Подключение к Cursor, Codex и другим MCP-клиентам

Адрес коннектора: `https://connector.normamcp.ru/mcp`
Транспорт: Streamable HTTP. Авторизация: OAuth (вход по email).

## Cursor

Добавьте сервер в настройках MCP или в файл `mcp.json`:

```json
{
  "mcpServers": {
    "norma-mcp": {
      "url": "https://connector.normamcp.ru/mcp"
    }
  }
}
```

После сохранения Cursor предложит пройти вход (Authenticate / Connect). Войдите в Norma MCP по email и разрешите доступ. Если автоматическая регистрация клиента вам не подходит, обратитесь к документации Cursor.

## Codex

В приложении: **MCP servers → Add server**, имя `Norma MCP`, тип **Streamable HTTP**, адрес сервера. Нажмите **Authenticate**, войдите по email и подтвердите доступ в браузере; затем введите `/mcp`, чтобы проверить подключение.

Через терминал (Codex CLI):

```bash
codex mcp add norma_mcp --url https://connector.normamcp.ru/mcp
# если сервер добавлен без входа:
codex mcp login norma_mcp
```

## Другие клиенты

Подойдёт любой клиент с поддержкой удалённых MCP-серверов (Streamable HTTP) и OAuth. Общий шаблон:

```json
{
  "name": "norma-mcp",
  "type": "streamable-http",
  "url": "https://connector.normamcp.ru/mcp",
  "auth": "oauth"
}
```

Названия полей зависят от клиента — сверьтесь с его документацией.

## Проверка

> Используй Norma MCP и процитируй пункт 1 статьи 196 ГК РФ со ссылкой на источник.
