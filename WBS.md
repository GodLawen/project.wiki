# WBS — структурная декомпозиция и бэклог

Основания декомпозиции: 1-й уровень — релизы (MVP, Release-1), 2-й уровень — функциональные блоки и элементы архитектуры, 3-й уровень — задачи (Issues) с фазами жизненного цикла. Бэклог: [Issues](https://github.com/GodLawen/project/issues).

## Дерево работ

- **1. MVP**
  - **1.1 Каркас, БД и запуск**
    - 1.1.1 Каркас бота: запуск и команда /start
    - 1.1.2 Схема БД и миграции
  - **1.2 Регистрация**
    - 1.2.1 Регистрация пользователя и сохранение часового пояса
  - **1.3 Привычки**
    - 1.3.1 Команда /add
    - 1.3.2 Команда /list
    - 1.3.3 Команда /delete
  - **1.4 Напоминания**
    - 1.4.1 Планировщик напоминаний
    - 1.4.2 Сообщение-напоминание с кнопкой «Выполнено»
  - **1.5 Отметки и streaks**
    - 1.5.1 Отметка выполнения (/done и кнопка)
    - 1.5.2 Расчёт streak
  - **1.6 Тестирование и развёртывание**
    - 1.6.1 Автотесты логики streaks и напоминаний
    - 1.6.2 Развёртывание бота на VPS
- **2. Release-1**
  - **2.1 Статистика**
    - 2.1.1 Команда /stats
  - **2.2 Гибкие напоминания**
    - 2.2.1 Отложить напоминание (snooze)
    - 2.2.2 Команда /edit
  - **2.3 Администрирование**
    - 2.3.1 Админ-команда /admin_stats
  - **2.4 Надёжность**
    - 2.4.1 Ежедневное резервное копирование БД
- **3. Вне версии (Won't have)**
  - **3.1 Интеграции**
    - 3.1.1 Интеграция с Google Calendar

## Связь с бэклогом и приоритетами

| WBS | Задача (Issue) | Лейблы | MoSCoW |
| --- | --- | --- | --- |
| 1.1.1 | Каркас бота: запуск и команда /start | backend, bot-ui, implementation, MVP | must |
| 1.1.2 | Схема БД и миграции | db, design, MVP | must |
| 1.2.1 | Регистрация пользователя и сохранение часового пояса | backend, db, implementation, MVP | must |
| 1.3.1 | Команда /add | backend, bot-ui, implementation, MVP | must |
| 1.3.2 | Команда /list | bot-ui, implementation, MVP | must |
| 1.3.3 | Команда /delete | backend, bot-ui, implementation, MVP | should |
| 1.4.1 | Планировщик напоминаний | backend, implementation, MVP | must |
| 1.4.2 | Сообщение-напоминание с кнопкой | bot-ui, integration, implementation, MVP | must |
| 1.5.1 | Отметка выполнения | backend, bot-ui, implementation, MVP | must |
| 1.5.2 | Расчёт streak | backend, implementation, MVP | must |
| 1.6.1 | Автотесты логики | testing, MVP | must |
| 1.6.2 | Развёртывание на VPS | deployment, MVP | should |
| 2.1.1 | Команда /stats | backend, bot-ui, implementation, Release-1 | should |
| 2.2.1 | Отложить напоминание | bot-ui, implementation, Release-1 | could |
| 2.2.2 | Команда /edit | backend, bot-ui, implementation, Release-1 | could |
| 2.3.1 | Админ-команда /admin_stats | backend, implementation, Release-1 | could |
| 2.4.1 | Ежедневное резервное копирование | db, deployment, Release-1 | should |
| 3.1.1 | Интеграция с Google Calendar | integration, analysis, Release-1 | wont |

Схема приоритизации: MoSCoW (лейблы must, should, could, wont).

## Использование LLM

Черновик WBS был сгенерирован с помощью LLM и проверен вручную:
- дубли задач убраны (например, отметка выполнения и кнопка в напоминании объединены в одну задачу);
- по функциональным требованиям FR-01–FR-08 добавлены пропущенные работы (изменение времени, резервное копирование, админ-команда);
- декомпозиция доведена до трёх уровней.

Назад: [Requirements](https://github.com/GodLawen/project/wiki/Requirements).