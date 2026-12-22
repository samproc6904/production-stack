# Production Stack

Two production-grade, self-hostable open-source services in one repo:

## 1. `llm-gateway/` — LiteLLM Proxy (MIT)
OpenAI-compatible multi-tenant LLM gateway. Users call your endpoint (`/v1`) with their own virtual key; provider keys stay on the server.

- Repo: https://github.com/BerriAI/litellm
- Features: 100+ providers, virtual keys, budgets, rate limits, spend logs, admin UI, Postgres-backed.
- Quick start:
  ```bash
  cd llm-gateway
  cp .env.example .env   # fill in keys
  docker compose up -d
  ```
- Public URL: `http://SERVER_IP:4000` (admin UI at `/ui/`)

## 2. `proxy-panel/` — Xboard (MIT)
Proxy service storefront + admin panel, similar to Quantum Proxy-style sites. Pairs with https://github.com/cedar2025/xboard-node (MPL-2.0) for VLESS/VMess/Trojan/Shadowsocks/Hysteria2 nodes.

- Quick start: see `proxy-panel/README.md`
- Public URL: `http://SERVER_IP:7001`

## Notes
- Both services are deployed with Docker Compose.
- Keep real secrets in `.env` files only; `.env.example` files contain placeholders.
