<div align="center">

# api-rate-limiter

**Local HTTP proxy that injects rate limiting into any endpoint — test 429 handling without touching your server**

[![License: MIT](https://img.shields.io/badge/License-MIT-0B0A09?style=flat-square&labelColor=0B0A09&color=555)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/dependencies-0-0B0A09?style=flat-square&labelColor=0B0A09&color=555)](package.json)
[![Node ≥ 18](https://img.shields.io/badge/node-%3E%3D18-0B0A09?style=flat-square&labelColor=0B0A09&color=555)](package.json)

</div>

## Install

```bash
npx github:NickCirv/api-rate-limiter start --target http://localhost:3000 --limit 10/min
```

## Usage

```bash
# Proxy :3001 → :3000, limit to 10 requests/min globally
npx github:NickCirv/api-rate-limiter start --port 3001 --target http://localhost:3000 --limit 10/min

# Per-IP limit + artificial delay + 5% chaos errors
npx github:NickCirv/api-rate-limiter start --target http://localhost:3000 --limit 20/min --per-ip --delay 200ms --error-rate 5

# Check live stats from a running proxy
npx github:NickCirv/api-rate-limiter stats
```

| Flag | Description | Default |
|------|-------------|---------|
| `--port <n>` | Proxy listen port | `3001` |
| `--target <url>` | Upstream URL to proxy | `http://localhost:3000` |
| `--limit <rate>` | Rate limit: `10/s`, `60/min`, `1000/hour` | `60/min` |
| `--per-ip` | Separate limit per client IP | global |
| `--per-path` | Separate limit per URL path | global |
| `--burst <n>` | Allow N extra requests on top of limit | none |
| `--delay <ms>` | Add artificial delay (`300ms`, `2s`) | none |
| `--error-rate <pct>` | Randomly fail N% of requests with 500 | none |
| `--config <file>` | Load options from JSON file | none |

## What it does

Starts a local HTTP proxy on a port you choose, forwards all traffic to your target server, and injects 429 responses (with `Retry-After`, `X-RateLimit-*` headers) once the configured limit is reached. Uses a two-bucket sliding-window approximation — more accurate than a fixed window without the memory cost of a full sliding log. Useful for testing retry logic, simulating slow upstreams, and chaos engineering locally before hitting real API limits.

---

<sub>Zero dependencies · Node ≥ 18 · MIT · by <a href="https://github.com/NickCirv">NickCirv</a></sub>
