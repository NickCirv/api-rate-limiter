# api-rate-limiter — implementation reference

Source revision: `de3964cdab145e0446ea310e529adf2269292bc6`. This reference records source declarations; it is not a transcript of a successful run.

## Entrypoint and runtime

[package.json](https://github.com/NickCirv/api-rate-limiter/blob/de3964cdab145e0446ea310e529adf2269292bc6/package.json) declares `index.js`. Node.js `>=18` and npm.

Executable mapping: `api-rate-limiter` → `./index.js`, `rl` → `./index.js`.

## Supported workflow

Global, per-IP or per-path limits; burst allowance; injected delay and errors; JSON configuration and local statistics.

Starting the proxy opens a listener and forwards real traffic. State is process-local; this is a development test tool, not a distributed production gateway. Optional delay/error settings alter responses.

## Command reference

The commands below use the installed executable name. From the pinned checkout, replace it with the `node` entrypoint shown above. Options and command branches were cross-checked against captured source; examples are not execution transcripts.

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

## Package scripts

| Script | Exact command |
| --- | --- |
| `test` | `node --test` |

## Implementation sources

[index.js](https://github.com/NickCirv/api-rate-limiter/blob/de3964cdab145e0446ea310e529adf2269292bc6/index.js).

## Verification boundary

No repository code, tests, network operation, hook installer or migration was executed for this review. Source inspection supports the documented interface; runtime correctness and external-service compatibility remain unverified.
