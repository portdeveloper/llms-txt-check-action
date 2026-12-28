# llms-txt-check action

Validate your site's `llms.txt` against your built docs directory (pre-deploy PR CI) or against what the deployed site actually serves. When a listed URL stops serving content (404, empty body, HTML shell where markdown should be), the step fails instead of shipping broken AI docs quietly.

Wraps [llms-txt-check](https://github.com/portdeveloper/llms-txt-check). See the live weekly scan of 74+ major docs sites at the [llms.txt scoreboard](https://portdeveloper.github.io/llms-txt-scoreboard/).

## Usage

### Post-deploy or scheduled live check

```yaml
- uses: portdeveloper/llms-txt-check-action@v1
  with:
    url: https://docs.example.com
```

Run on a weekly schedule to catch serving-layer breakage between deploys (host redirect rules and CDN config changes):

```yaml
on:
  schedule:
    - cron: "0 8 * * 1"

jobs:
  llmstxt:
    runs-on: ubuntu-latest
    steps:
      - uses: portdeveloper/llms-txt-check-action@v1
        with:
          url: https://docs.example.com
```

### Pre-deploy offline check in PR CI

Catch dead links or empty markdown stubs *before* deploying (zero network calls):

```yaml
- uses: portdeveloper/llms-txt-check-action@v1
  with:
    dir: ./dist
    base-url: https://docs.example.com
```

### Ignoring intentional auth or API endpoints

```yaml
- uses: portdeveloper/llms-txt-check-action@v1
  with:
    url: https://docs.example.com
    ignore: |
      https://docs.example.com/api/v1/private
      https://docs.example.com/admin/
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `url` | — | Deployed site URL (`<url>/llms.txt` or `.txt` URL directly). Required unless `dir` is set |
| `dir` | — | Local built site directory to validate offline (e.g. `./dist`, `./build`) |
| `base-url` | auto | Site origin/base URL when using `dir` (auto-detected from `llms.txt` links if omitted) |
| `ignore` | — | Newline-separated URL prefixes to skip |
| `sample` | all | Check at most n URLs, spread evenly across the file (`url` mode) |
| `concurrency` | `8` | Parallel requests (`url` mode) |
| `timeout` | `15000` | Per-request timeout in ms (`url` mode) |
| `retries` | `1` | Retries on transient network, 429, and 5xx errors (`url` mode) |
| `version` | `git+https://github.com/portdeveloper/llms-txt-check.git#v0.3.0` | `llms-txt-check` npm version or git spec to run |

## What it checks

1. `/llms.txt` exists, is non-empty, and is markdown rather than an HTML app shell.
2. Spec lint checks (duplicate URLs, malformed links, non-HTTP schemes). Warnings never fail CI.
3. Every listed URL actually serves real content — skips `mailto:` and intentional MCP `401`/`405`/`406` endpoints, excludes GitHub/GitLab `blob` HTML viewers, retries transient `429`/`5xx`/network hiccups, and fails on genuine `404`s, empty/near-empty bodies, and `.md` URLs serving HTML shells.

## License

MIT © [port](https://portdeveloper.github.io/)
