# Руководство по миграции БД

## Проблема

API возвращает ошибку 500 при запросе прогресса пользователя, потому что в таблице `user_cards` отсутствуют колонки для режимов обучения.

## Решение

Нужно применить миграцию к существующей базе данных.

### Вариант 1: Через Docker (рекомендуется)

1. Скопируй SQL файл в контейнер:
```bash
docker cp apply_mode_columns.sql english_learning_db:/tmp/
```

2. Примени миграцию:
```bash
docker exec -it english_learning_db psql -U postgres -d DiplomEnglish -f /tmp/apply_mode_columns.sql
```

3. Примени триггер для автоматического добавления в словарь:
```bash
docker cp create_vocabulary_trigger.sql english_learning_db:/tmp/
docker exec -it english_learning_db psql -U postgres -d DiplomEnglish -f /tmp/create_vocabulary_trigger.sql
```

### Вариант 2: Через Adminer (веб-интерфейс)

1. Открой http://localhost:8080
2. Войди с данными:
   - Система: PostgreSQL
   - Сервер: db
   - Пользователь: postgres
   - Пароль: postgres_password_123
   - База данных: DiplomEnglish

3. Перейди в "SQL команда"
4. Скопируй содержимое файла `apply_mode_columns.sql` и выполни
5. Скопируй содержимое файла `create_vocabulary_trigger.sql` и выполни

### Вариант 3: Пересоздать БД с нуля

Если в БД нет важных данных:

```bash
docker-compose down -v
docker-compose up --build
```

Это удалит все данные и создаст БД заново с правильной схемой.

## Проверка

После применения миграции проверь:

```bash
docker exec -it english_learning_db psql -U postgres -d DiplomEnglish -c "\d user_cards"
```

Должны быть видны колонки:
- mode_view
- mode_with_photo
- mode_without_photo
- mode_russian
- mode_constructor

## Как работает система

### Прогресс

1. Каждый пользователь имеет свой прогресс по каждой карточке в таблице `user_cards`
2. Для каждого режима обучения есть отдельная колонка (boolean)
3. Когда пользователь проходит режим, соответствующая колонка устанавливается в `TRUE`
4. Средний прогресс считается как процент пройденных режимов

### Личный словарь

1. Когда пользователь проходит ВСЕ 5 режимов для карточки, срабатывает триггер
2. Триггер автоматически добавляет слово в таблицу `personal_vocabulary`
3. Слово добавляется со статусом `learned`
4. Если слово уже есть в словаре, обновляется только статус

### Режимы обучения

1. **mode_view** - Просмотр (ознакомление с карточкой)
2. **mode_with_photo** - Угадай по фото
3. **mode_without_photo** - Угадай перевод
4. **mode_russian** - Переведи на английский
5. **mode_constructor** - Собери слово

## Обновление прогресса через API

Пример запроса для обновления прогресса:

```bash
PUT /api/user-cards/{id}
{
  "status": "learning",
  "correct_count": 5,
  "wrong_count": 1,
  "mode_with_photo": true
}
```

После прохождения всех режимов слово автоматически попадет в личный словарь.
