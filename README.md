![Nicholas Ashkar — api-rate-limiter](assets/nicholas-ashkar/banner.png)

# api-rate-limiter

Runs an HTTP proxy that deliberately throttles requests for client-resilience testing.



<a id="usage"></a>

<a id="check-live-stats-from-a-running-proxy"></a>

## What it does

- Global, per-IP or per-path limits.
- Burst allowance.
- Injected delay and errors.
- JSON configuration and local statistics.


<a id="install"></a>

## Quickstart

Prerequisites: Node.js `>=18` and npm. The checkout below pins the source used for this documentation.

```sh
git clone https://github.com/NickCirv/api-rate-limiter.git
cd api-rate-limiter
git checkout de3964cdab145e0446ea310e529adf2269292bc6
node index.js start --port 3001 --target http://localhost:3000 --limit 10/min
```

**Expected behavior (illustrative, not captured):** Starts a proxy in front of a local upstream; requests beyond its configured allowance receive throttling responses.

Examples are source-inspected, **not runtime-tested**. See the research record for verification gaps.



<a id="proxy-3001--3000-limit-to-10-requestsmin-globally"></a>

<a id="per-ip-limit--artificial-delay--5-chaos-errors"></a>

## Boundaries and data

Starting the proxy opens a listener and forwards real traffic. State is process-local; this is a development test tool, not a distributed production gateway. Optional delay/error settings alter responses.

## Development

The manifest defines `npm test` as:

```sh
node --test
```

The captured suite is a smoke check, not end-to-end behavior coverage. Examples include “entry is valid JavaScript”, “--help exits 0”. Tests were not run for this documentation revision.

See [implementation and command reference](docs/REFERENCE.md) for the package scripts and inspected interfaces, and [research record](docs/RESEARCH.md) for the pinned source, document decisions and unresolved checks.

## License and contact

See [LICENSE](LICENSE) for the original terms and attribution. Legal text is unchanged.

[Nicholas Ashkar](https://nicholashkar.com/) · [Discuss a project](https://nicholashkar.com/#oxblood-contact)
