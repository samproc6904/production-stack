# Proxy Panel (Xboard)

Self-hosted proxy storefront + admin panel (MIT license).

## Deploy
```bash
# 1) reset env and install with SQLite + built-in Redis
: > .env
docker compose run --rm -T -e ENABLE_SQLITE=true -e ENABLE_REDIS=true -e ADMIN_ACCOUNT=admin@example.com xboard php artisan xboard:install
# 2) start
docker compose up -d
```
Panel: http://SERVER_IP:7001

Notes:
- After install, `.env` gets `DB_CONNECTION=sqlite`, `INSTALLED=1`, and `REDIS_HOST=/data/redis.sock` (port 0).
- Admin path and password are printed by the install command.
- Node agent: https://github.com/cedar2025/xboard-node
