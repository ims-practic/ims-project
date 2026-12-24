# ims-project

Развёртывание приложения IMS (Industrial Equipment Monitoring System).
Содержит Docker Compose, конфигурацию запуска сервисов и настройку развёртывания.
Исходный код Backend и Frontend хранится в отдельных репозиториях
(`backend`, `frontend`) и не размещается здесь.

## Установка на VPS (без клонирования репозитория)

Образы Backend и Frontend публикуются в GHCR, поэтому для развёртывания не
нужны исходный код и `git clone` — достаточно скачать два файла
(`docker-compose.yml` и `.env`) и запустить compose.

### Шаг 0. Установите Docker

Если Docker ещё не установлен (требуется плагин Docker Compose):

```bash
sudo curl -fsSL https://get.docker.com | sh
```

### Шаг 1. Скачайте файлы развёртывания

```bash
sudo mkdir -p /opt/ims
sudo chown "$USER:$USER" /opt/ims
cd /opt/ims
curl -o docker-compose.yml https://raw.githubusercontent.com/ims-practic/ims-project/main/docker-compose.yml
curl -o .env https://raw.githubusercontent.com/ims-practic/ims-project/main/.env.example
```

### Шаг 2. Сгенерируйте секреты

Замените плейсхолдеры случайными значениями. Минимальные длины диктует
`core/config.py`: `JWT_SECRET` ≥ 32 символа, `ADMIN_PASSWORD` ≥ 12 символов.

```bash
sed -i "s|^JWT_SECRET=.*|JWT_SECRET=$(openssl rand -hex 32)|" .env
sed -i "s|^ADMIN_PASSWORD=.*|ADMIN_PASSWORD=$(openssl rand -hex 12)|" .env
pgpw=$(openssl rand -hex 16)
sed -i "s|^POSTGRES_PASSWORD=.*|POSTGRES_PASSWORD=${pgpw}|" .env
sed -i "s|^DATABASE_URL=.*|DATABASE_URL=postgresql+asyncpg://ims:${pgpw}@postgres:5432/ims|" .env
```

Откройте `.env` и укажите реальный адрес frontend в `CORS_ORIGINS`
(для домена — `["https://ваш-домен"]`; для демо по IP значение можно оставить,
так как frontend проксирует `/api/` и `/ws/` сам).

Для демонстрационного стенда поставьте в `.env` `DEMO=on`: при первом запуске
с пустой базой создастся демо-реестр оборудования, а эмуляция включённых
датчиков запустится автоматически (и после каждого перезапуска backend).

### Шаг 3. Запустите контейнеры

```bash
docker compose up -d && docker compose logs -f -t
```

Проверьте состояние — все сервисы должны быть `running`/`healthy`:

```bash
docker compose ps
```

### Сервисы и порты

| Сервис   | Порт хоста       | Назначение                                          |
|----------|------------------|-----------------------------------------------------|
| postgres | 127.0.0.1:5432   | База данных PostgreSQL 16 (том `ims_postgres_data`) |
| backend  | 127.0.0.1:8000   | API (`ghcr.io/ims-practic/backend:latest`)          |
| frontend | 8080             | Веб-интерфейс (`ghcr.io/ims-practic/frontend:latest`) |

Порты postgres и backend привязаны к 127.0.0.1 — снаружи доступен только
frontend (порт 8080), который сам проксирует `/api/` и `/ws/` на backend.

Backend ждёт готовности PostgreSQL (healthcheck `pg_isready`), данные БД
хранятся в именованном томе и сохраняются после остановки контейнеров.

Остановка: `docker compose down`. Удаление данных БД: `docker compose down -v`
(осторожно, история показаний будет потеряна).

### Локальный запуск из репозитория

Если репозиторий уже склонирован, вместо Шага 1 выполните:

```bash
cp .env.example .env
```

и далее заполните секреты (Шаг 2) и запустите (Шаг 3). `.env` не коммитится
в Git.

## Сборка образов и публикация в GHCR

Образы собираются в репозиториях `backend` и `frontend` и публикуются в
GitHub Container Registry. Локально:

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