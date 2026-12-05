# Bibgg DeepSeek MCP Hub

Mobile-first AI client & MCP hub designed for **Bibgg**, with **DeepSeek** set as the default active model, automatic/dynamic open-source model listing, plugin/MCP connectors, and a **Cloudflare Workers** backend.

## Repository Structure
* `worker/` — Cloudflare Worker API gateway, model registry, and MCP/tool router
* `mcp-connectors/` — Custom MCP server & connector templates (GitHub, tools, webhooks)
* `client-web/` — Mobile-friendly AI chat & plugin/MCP workspace (Cherry Studio-inspired layout)
* `android-app/` — Native Android starter notes & API client structure (keeps heavy models/storage off-device)
* `docs/` — Architecture, environment variables, and deployment notes
