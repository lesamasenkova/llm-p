# llm-p

FastAPI-сервис с JWT-аутентификацией, SQLite и проксированием запросов к LLM через OpenRouter.

---

## Структура проекта

```
llm_p/
├── pyproject.toml
├── .env.example
├── README.md
└── app/
    ├── main.py
    ├── core/        # config, security, errors
    ├── db/          # base, session, models
    ├── schemas/     # pydantic-схемы
    ├── repositories/
    ├── services/    # openrouter client
    ├── usecases/    # бизнес-логика
    └── api/         # роутеры и deps
```

---

## Установка и запуск

### 1. Установить uv

```bash
pip install uv
```

### 2. Инициализировать проект

```bash
uv init
```

### 3. Создать виртуальное окружение

```bash
uv venv
```

### 4. Активировать окружение

```bash
# MacOS/Linux
source .venv/bin/activate

# Windows
.venv\Scripts\activate.bat
```

### 5. Скопировать зависимости в pyproject.toml (уже есть в репозитории)

### 6. Установить зависимости

```bash
uv pip install -r <(uv pip compile pyproject.toml)
```

### 7. Настроить окружение

Скопировать `.env.example` в `.env` и заполнить:

```bash
cp .env.example .env
```

Вставить свой API-ключ OpenRouter:

```
OPENROUTER_API_KEY=sk-or-...
```

Получить ключ можно на [openrouter.ai](https://openrouter.ai).

### 8. Запустить приложение

```bash
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Swagger UI доступен по адресу: [http://localhost:8000/docs](http://localhost:8000/docs)

---

## Проверка качества кода

```bash
ruff check
```

Ожидаемый результат:

```
All checks passed!
```

---

## Эндпоинты

| Метод | Путь | Описание |
|-------|------|----------|
| GET | /health | Статус сервиса |
| POST | /auth/register | Регистрация пользователя |
| POST | /auth/login | Вход и получение JWT |
| GET | /auth/me | Профиль текущего пользователя |
| POST | /chat | Запрос к LLM |
| GET | /chat/history | История диалога |
| DELETE | /chat/history | Очистка истории |

---

## Примеры использования

### Регистрация

```bash
curl -X POST http://localhost:8000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "student_surname@email.com", "password": "secret123"}'
```

### Логин

```bash
curl -X POST http://localhost:8000/auth/login \
  -d "username=student_surname@email.com&password=secret123"
```

### Запрос к LLM

```bash
curl -X POST http://localhost:8000/chat \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Привет! Как дела?"}'
```

### История

```bash
curl http://localhost:8000/chat/history \
  -H "Authorization: Bearer <token>"
```

---

## Скриншоты

> Скриншоты работы эндпоинтов необходимо добавить после запуска и тестирования приложения.
> При регистрации использовать email формата `student_surname@email.com`.

### 1. Регистрация пользователя — POST /auth/register
![Регистрация](screenshots/01_register.png)

### 2. Логин и получение JWT — POST /auth/login
![Логин](screenshots/02_login.png)

### 3. Авторизация через Swagger
![Authorize](screenshots/03_authorize.png)

### 4. Запрос к LLM — POST /chat
![Chat](screenshots/04_chat.png)

### 5. История диалога — GET /chat/history
![History](screenshots/05_history.png)

### 6. Удаление истории — DELETE /chat/history
![Delete](screenshots/06_delete.png)

