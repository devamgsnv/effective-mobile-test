# Effective Mobile — DevOps Test Task

Простое веб-приложение на Python, доступное пользователю через nginx
в качестве reverse proxy. Оба сервиса запущены в Docker-контейнерах
и связаны через Docker Compose.

## Архитектура

 curl / browser

│

▼

┌─────────────┐

│    nginx    │   :80 (доступен снаружи)

│ (reverse    │

│   proxy)    │

└──────┬──────┘

│  proxy_pass http://backend:8080

▼

┌─────────────┐

│   backend   │   :8080 (только внутри docker-сети)

│  (Python    │

│ http.server)│

└─────────────┘
- **nginx** — единственный сервис, доступный с хост-машины (порт 80).
  Принимает HTTP-запросы и проксирует их на backend.
- **backend** — простой Python HTTP-сервер на встроенном модуле
  `http.server`. Порт 8080 открыт только внутри Docker-сети
  (`expose`, не `ports`) — снаружи недоступен.
- Оба контейнера общаются через собственную bridge-сеть `app-network`
  и находят друг друга по имени сервиса (`backend`).

## Используемые технологии

- Python 3.12 (slim) — backend
- Nginx (alpine) — reverse proxy
- Docker
- Docker Compose

## Структура проекта
.

├── backend/

│   ├── Dockerfile

│   └── app.py

├── nginx/

│   ├── Dockerfile

│   └── nginx.conf

├── docker-compose.yml

└── README.md

## Как запустить

1. Убедитесь, что установлены Docker и Docker Compose.
2. Клонируйте репозиторий:
```bash
   git clone <ссылка-на-репозиторий>
   cd effective-mobile-test
```
3. Запустите проект:
```bash
   docker compose up --build
```

## Как проверить результат

В отдельном терминале выполните:

```bash
curl http://localhost
```

Ожидаемый ответ:
Hello from Effective Mobile!

## Остановка проекта

```bash
docker compose down
```

## Безопасность

- Backend-контейнер запускается от непривилегированного пользователя
  (`appuser`), не от root.
- Backend не публикует порт наружу — доступ к нему возможен только
  изнутри Docker-сети, через nginx.
- Наружу открыт только порт 80 (nginx).
- Секреты и пароли в репозитории не хранятся.
