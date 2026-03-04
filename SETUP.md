# Настройка проекта

## Конфигурация через .env

Все порты и URL настраиваются через файл `.env` в корне проекта.

### Основные переменные

```env
# Database Configuration
DB_USER=postgres
DB_PASSWORD=postgres_password_123
DB_NAME=DiplomEnglish
DB_PORT=5433                    # Внешний порт PostgreSQL

# API Configuration
API_PORT=9090                   # Внешний порт API
API_URL=http://localhost:9090   # URL для доступа к API

# Frontend Configuration
FRONTEND_PORT=3000              # Внешний порт фронтенда

# Adminer Configuration
ADMINER_PORT=8080               # Порт для Adminer (веб-интерфейс БД)
```

### Как изменить порты

1. Отредактируй `.env` файл
2. Измени нужные порты (например, `API_PORT=8000`)
3. Пересобери контейнеры:
   ```bash
   docker-compose down
   docker-compose up --build
   ```

### Доступ к сервисам

После запуска `docker-compose up`:

- **Frontend**: http://localhost:3000 (или значение `FRONTEND_PORT`)
- **API**: http://localhost:9090 (или значение `API_PORT`)
- **Swagger**: http://localhost:9090/swagger/index.html
- **Adminer**: http://localhost:8080 (или значение `ADMINER_PORT`)
- **PostgreSQL**: localhost:5433 (или значение `DB_PORT`)

### Разработка без Docker

Для локальной разработки фронтенда:

1. Создай `frontend/.env`:
   ```env
   VITE_API_URL=http://localhost:9090/api
   ```

2. Запусти dev-сервер:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

3. Фронтенд будет доступен на http://localhost:5173

### Важно

- Все изменения портов делай только в `.env` файле
- После изменения `.env` нужна пересборка контейнеров
- `API_URL` должен совпадать с `API_PORT` для корректной работы
