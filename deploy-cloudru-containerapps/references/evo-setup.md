# Выбор MCP-клиента

| Кто управляет MCP в сеансе | Значение `--client` |
|---|---|
| Claude Code, включая сеанс в Claude.app | `claude-code` |
| Claude Desktop, обычный чат | `claude-desktop` |
| Cursor | `cursor` |
| VS Code с Copilot | `vscode` |
| Gemini CLI | `gemini` |
| Codex, включая расширение VS Code | `codex` |

Codex и Claude Desktop по умолчанию используют область пользователя. Для остальных проверь открытую папку проекта. Если она не выбрана, уточни папку или согласуй `--scope user`. Плагин Cursor `cloud.ru-evolution` может уже запускать сервер.

Для клиента вне таблицы выполни `evo agent setup --client cursor --profile agent --toolsets all --print json`. Здесь cursor задаёт формат. Передай человеку команду и аргументы из `mcpServers.evo`, сохрани выбранные ограничения. Для GigaAgent используй `evo agent setup --client gigaagent --profile agent --read-only --print json`.

Перед предложением плагина уточни, что установка действует для пользователя, а в Codex и Claude Code добавляет локальный каталог cloudru-evo. После отдельного согласия следуй инструкции для этого клиента и сообщи результат установки. [Установка плагина](https://github.com/cloud-ru/evo-cmcp/blob/main/docs/agent-plugin.md)

После отзыва браузерного ключа ранее выданные токены действуют до срока, который покажет evo, максимум час. Владелец при необходимости снимает роль сервисного аккаунта в кабинете. Для ручного ключа logout удаляет лишь локальный профиль. [Управление доступом](https://github.com/cloud-ru/evo-cmcp/blob/main/docs/auth.md)
