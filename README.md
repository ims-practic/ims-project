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
| frontend | 127.0.0.1:8080   | Веб-интерфейс (`ghcr.io/ims-practic/frontend:latest`) |

Порты всех сервисов привязаны к 127.0.0.1 — снаружи доступен только хостовый
nginx (80/443), который проксирует весь трафик на frontend `127.0.0.1:8080`;
сам frontend раздаёт статику и проксирует `/api/` и `/ws/` на backend.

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

Frontend-контейнер опубликован только на `127.0.0.1:8080` и сам раздаёт
статику и проксирует `/api/` и `/ws/` на backend. Для домена и TLS нужен
реверс-прокси на хосте, проксирующий весь трафик на `127.0.0.1:8080`.

1. В `.env` укажите свой домен в `CORS_ORIGINS` и перезапустите backend:

   ```
   CORS_ORIGINS=["https://ваш-домен"]
   ```

2. Настройте реверс-прокси с TLS. Пример — nginx на хосте, файл
   `/etc/nginx/conf.d/ваш-домен.conf` (пути к сертификатам, логам и каталогу
   ACME — примеры, адаптируйте под свой сервер):

   ```nginx
   # ──────────────────────────────────────────────────────────────
   # ваш-домен.com — reverse proxy для IMS
   #
   # Весь трафик идёт в frontend-контейнер (опубликован на 127.0.0.1:8080).
   # Он сам раздаёт статику и проксирует /api/ и /ws/ на backend:8000
   # (см. frontend/nginx.conf), поэтому здесь extra-логика не нужна.
   #
   # Пути к сертификатам — как при монтировании ./ssl в /etc/nginx/ssl
   # контейнера nginx. Если nginx стоит на хосте, замените на
   # /opt/ims/ssl/cloudflare/ваш-домен/...
   # ──────────────────────────────────────────────────────────────

   limit_req_zone $binary_remote_addr zone=ims_api:10m rate=20r/s;
   limit_conn_zone $binary_remote_addr zone=ims_conn:10m;

   # Для WebSocket: пустой Upgrade → обычный запрос, иначе — upgrade.
   map $http_upgrade $connection_upgrade {
       default upgrade;
       ''      close;
   }

   upstream ims_app {
       server 127.0.0.1:8080 max_fails=3 fail_timeout=10s;
   }

   # ─── HTTP → HTTPS ─────────────────────────────────────────────
   server {
       listen 80;
       listen [::]:80;
       server_name ваш-домен.com;
       server_tokens off;

       location /.well-known/acme-challenge/ {
           root /var/www/certbot;
           default_type "text/plain";
       }

       location / {
           return 301 https://ваш-домен.com$request_uri;
       }
   }

   # ─── HTTPS — приложение ───────────────────────────────────────
   server {
       listen 443 ssl;
       listen [::]:443 ssl;
       http2 on;
       server_name ваш-домен.com;
       server_tokens off;

       # ── TLS ───────────────────────────────────────────────────
       ssl_certificate     /opt/ims/ssl/cloudflare/ваш-домен/fullchain.pem;
       ssl_certificate_key /opt/ims/ssl/cloudflare/ваш-домен/privkey.key;
       ssl_protocols       TLSv1.2 TLSv1.3;
       ssl_session_cache   shared:IMSSSL:10m;
       ssl_session_timeout 1d;
       ssl_session_tickets off;

       # ── Security headers ──────────────────────────────────────
       add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
       add_header X-Content-Type-Options    "nosniff" always;
       add_header Referrer-Policy           "strict-origin-when-cross-origin" always;
       add_header Permissions-Policy        "geolocation=(), microphone=(), camera=()" always;

       access_log /var/log/nginx/ims.access.log combined buffer=32k flush=2s;
       error_log  /var/log/nginx/ims.error.log warn;

       client_max_body_size    1m;
       keepalive_timeout       65s;
       limit_conn ims_conn 30;

       gzip on;
       gzip_vary on;
       gzip_proxied any;
       gzip_comp_level 6;
       gzip_min_length 256;
       gzip_types
           application/javascript
           application/json
           image/svg+xml
           text/css
           text/plain;

       proxy_http_version 1.1;
       proxy_set_header Host              $host;
       proxy_set_header X-Real-IP         $remote_addr;
       proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
       proxy_set_header X-Forwarded-Proto $scheme;
       proxy_set_header Upgrade           $http_upgrade;
       proxy_set_header Connection        $connection_upgrade;

       # Хеш-ассеты Vite — безопасный долгий кеш.
       location ^~ /assets/ {
           proxy_pass http://ims_app;
           expires 7d;
           add_header Cache-Control "public, max-age=604800, immutable" always;
       }

       # WebSocket /ws/telemetry — без буферизации, долгие таймауты.
       location ^~ /ws/ {
           proxy_pass http://ims_app;
           proxy_buffering off;
           proxy_read_timeout 1h;
           proxy_send_timeout 1h;
       }

       location ^~ /api/ {
           limit_req zone=ims_api burst=40 nodelay;
           proxy_pass http://ims_app;
       }

       location / {
           proxy_pass http://ims_app;
       }
   }
   ```

   Конфиг поддерживает WebSocket (`map $http_upgrade`), ограничивает `/api/`
   (20 r/s, burst 40) и отдаёт хеш-ассеты Vite с кешем 7 дней.

3. Проверка: `nginx -t && systemctl reload nginx`, затем откройте
   `https://ваш-домен` и убедитесь, что WebSocket `/ws/telemetry`
   подключается (devtools → Network → WS).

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