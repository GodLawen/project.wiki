## Документация GodLawen Bot

[Открыть пользовательскую документацию](https://godlawen.github.io/project/)

| Файл в docs/ | Назначение |
|---|---|
| index.md | Описание трекера привычек и переходы к разделам |
| quick-start.md | Первый запуск и добавление привычки |
| user-guide.md | Команды, отметки выполнения и статистика |
| faq.md | Что проверить, если бот, команда или напоминание не работают |

## Публикация

Источник Pages — GitHub Actions. Workflow запускается после push в main или вручную через workflow_dispatch. Job build собирает docs/ с помощью Jekyll и загружает артефакт. Job deploy публикует его в окружении github-pages. Для публикации выдаются только права contents: read, pages: write и id-token: write. Последнее разрешает получить OIDC-токен для подтверждения задания при деплое.

[Первый успешный прогон](https://github.com/GodLawen/project/actions/runs/47050899572)

[Успешное автоматическое обновление после push в main](https://github.com/GodLawen/project/actions/runs/47051036644) — после изменения docs/index.md на сайте появилась секция «Что сделать сегодня».
