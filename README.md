# DnD — Мир приключений ждёт вас

Консольная RPG-игра, созданная на Python и запускающаяся в терминале VS Code.

Выбирайте одного из шести персонажей, проходите десять этапов, сражайтесь с противниками с помощью броска кубика и доберитесь до финального босса — Директора.

## 📚 Документация

- [Техническое задание](docs/technical-specification.md)
- [Функциональные требования](docs/requirements/functional.md)
- [Нефункциональные требования](docs/requirements/non-functional.md)
- [Пользовательские истории (User Stories)](docs/requirements/user-stories.md)
- [ERD и диаграммы БД](docs/diagrams/erd/README.md)

## 🛠 Технологии

- **Python** — игровая логика
- **PostgreSQL** — хранение данных
- **pgAdmin** — управление БД
- **VS Code** — среда разработки и запуск в терминале
- **GitHub** — хранение проекта и документации

## 📂 Структура проекта

```text
DnD/
├── main.py
├── characters.py
├── game_logic.py
├── story.py
├── database.py
├── README.md
└── docs/
