# ims-project

Развёртывание приложения IMS (Industrial Equipment Monitoring System).
Содержит Docker Compose, конфигурацию запуска сервисов и настройку развёртывания.
Исходный код Backend и Frontend хранится в отдельных репозиториях
(`backend`, `frontend`) и не размещается здесь (AGENTS.md §13.1).

## Запуск

1. Скопируйте пример конфигурации и заполните реальными значениями:

   ```bash
   cp .env.example .env
   ```

   `.env` не коммитится в Git. Секреты (JWT_SECRET, пароли) задаются только
   через переменные окружения / `.env` (AGENTS.md §15).

2. Поднимите сервисы:

   ```bash
   docker compose up -d
   ```

3. Проверьте состояние:

   ```bash
   docker compose ps
   ```

Сервисы:

| Сервис   | Порт хоста       | Назначение                                        |
|----------|------------------|---------------------------------------------------|
| postgres | 127.0.0.1:5432   | База данных PostgreSQL 16 (том `ims_postgres_data`) |
| backend  | 127.0.0.1:8000   | API (`ghcr.io/ims-practic/backend:latest`)         |
| frontend | 8080             | Веб-интерфейс (`ghcr.io/ims-practic/frontend:latest`) |

Порты postgres и backend привязаны к 127.0.0.1 — снаружи доступен только
frontend (порт 8080), который сам проксирует `/api/` и `/ws/` на backend.

Backend ждёт готовности PostgreSQL (healthcheck `pg_isready`), данные БД
хранятся в именованном томе и сохраняются после остановки контейнеров.

Остановка:

```bash
docker compose down
```

Удаление данных БД: `docker compose down -v` (осторожно, история показаний будет потеряна).

## Сборка образов и публикация в GHCR

Образы собираются в репозиториях `backend` и `frontend` и публикуются в
GitHub Container Registry (AGENTS.md §4.6). Локально:

```bash
# backend (из репозитория backend)
cd ../backend
docker build -t ghcr.io/ims-practic/backend:latest .

# frontend (из репозитория frontend)
cd ../frontend
docker build -t ghcr.io/ims-practic/frontend:latest .
```

Публикация (нужен залогиненный `gh`/`docker` с правом на запись в GHCR):

```bash
echo $GITHUB_TOKEN | docker login ghcr.io -u <ваш-логин> --password-stdin
docker push ghcr.io/ims-practic/backend:latest
docker push ghcr.io/ims-practic/frontend:latest
```

Для CI/CD публикация выполняется GitHub Actions (отдельная настройка в репозиториях
`backend` и `frontend`); здесь описан только порядок ручного процесса.

## Публикация с доменом (HTTPS)

1. В `.env` укажите свой домен в `CORS_ORIGINS` и перезапустите backend:

   ```
   CORS_ORIGINS=["https://ваш-домен"]
   ```

2. Поставьте перед frontend (порт 8080) реверс-прокси с TLS, например Caddy:

   ```
   ваш-домен.com {
       reverse_proxy 127.0.0.1:8080
   }
   ```

   Caddy сам получит сертификат Let's Encrypt. WebSocket-соединение
   `/ws/telemetry` проходит через nginx frontend-контейнера и прокси корректно.

3. Смените пароли по умолчанию (`POSTGRES_PASSWORD`, `ADMIN_PASSWORD`) и
   `JWT_SECRET` на длинные случайные значения.

## Ресурсы

Ориентировочное потребление для демонстрационного стенда (14 датчиков,
интервал опроса 2–3 с):

| Компонент            | RAM            | CPU        |
|----------------------|----------------|------------|
| PostgreSQL 16        | ~150–250 МБ    | минимальная |
| Backend (uvicorn)    | ~100–150 МБ    | минимальная |
| Frontend (nginx)     | ~20–50 МБ      | минимальная |
| **Итого**            | **~0,5 ГБ**    | **1 vCPU достаточно** |

Диск растёт из-за показаний и журнала событий: ~500 строк/с суммарно,
примерно 150–200 МБ/сутки (~5 ГБ/месяц). Для долгоиграющего публичного демо:

- увеличьте `sampling_interval` датчиков до 5 с (рост примерно вдвое);
- периодически удаляйте старые данные (например, показаний старше 30 дней);
- образы контейнеров занимают ~0,5 ГБ, том БД — согласно оценке роста выше.

Минимальный VPS: 1 vCPU / 1–2 ГБ RAM / 10–20 ГБ диска.

## Структура репозитория

```
ims-project/
├── docker-compose.yml   # запуск postgres + backend + frontend
├── .env.example         # пример конфигурации (плейсхолдеры)
├── .gitignore           # игнорирует .env и локальные файлы
└── README.md            # этот файл
```

Связанные репозитории организации `ims-practic`:
`ims-project` (развёртывание), `backend` (исходный код Backend),
`frontend` (исходный код Frontend), `study` (учебные материалы).