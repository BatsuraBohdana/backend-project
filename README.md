# Музичний API Проєкт

Цей проєкт реалізований згідно з вашими вимогами та планом роботи.

## Функціональність
- **CRUD для треків**: Створення, читання, оновлення та видалення музичних треків.
- **Пошук**: Можливість пошуку за тегами та датою створення.
- **Експорт**: Можливість завантажити всі треки у файлі JSON.
- **Логування**: Всі запити зберігаються в `logs/requests.json` через Custom EventEmitter.
- **Безпека**: Маскування конфіденційних полів (email, password, token) у логах.
- **Обмеження запитів**: Реалізовано Rate limiting (100 запитів за 15 хв).
- **Продуктивність**: Заголовок `X-Response-Time` у кожній відповіді.

## Як запустити
1. Перейдіть у папку проєкту: `cd Documents/BackEnd/Проєкт`
2. Встановіть залежності (вже зроблено): `npm install`
3. Налаштуйте MongoDB Atlas:
   - Створіть кластер на [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
   - Отримайте рядок підключення (Connection String).
   - Вставте його у файл `.env` замість `your_mongodb_atlas_connection_string_here`.
4. Запустіть сервер: `npm start` або `npm run dev` (для розробки з nodemon).

## Структура API
- `GET /api/v1/tracks` - отримати всі треки
- `GET /api/v1/tracks/:id` - отримати один трек
- `POST /api/v1/tracks` - створити трек
- `PATCH /api/v1/tracks/:id` - оновити трек
- `DELETE /api/v1/tracks/:id` - видалити трек
- `GET /api/v1/tracks/export` - експортувати треки в JSON

## Приклад пошуку
- `GET /api/v1/tracks?tags=rock,classic`
- `GET /api/v1/tracks?createdAt[gte]=2024-01-01`
