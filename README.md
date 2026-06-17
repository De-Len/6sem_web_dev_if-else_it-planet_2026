# if-else_it-planet_2026
## Быстрый старт

```bash
# Бэкенд
cd backend
npm install
# Создать .env (см. ниже)
npm run migrate  # создать таблицы в БД
npm run start

# Фронтенд (новый терминал)
cd frontend
npm install
npm run dev 
```


## .env (backend)

```dotenv
URL=http://localhost:11434/api/chat          # Ollama (опционально: анализ кандидата)
APIKEY=ваш_ключ                              # для парсинга (опционально)
URLINN=https://yearly-flexible-canvasback.cloudpub.ru/v1/parse-deep # для парсинга (опционально: поиск компании по ИНН)
```

## Стек

* Frontend: React + Vite
* Backend: Node.js
* DB: PostgreSQL
* AI: Ollama (локально)
* Парсинг: Внешний сервис