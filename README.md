# llms-txt-check action

Validate your site's `llms.txt` against what the deployed site actually serves, as a CI step. When a listed URL stops serving content (404, empty body, HTML shell where markdown should be), the step fails and the deploy that broke it goes red instead of shipping quietly.

Wraps [llms-txt-check](https://github.com/portdeveloper/llms-txt-check). Found 71 dead links in Drizzle ORM's llms.txt and broken files at Cursor, tRPC, and Grafana in its first week, all shipped by sites with green builds.

## Usage

```yaml
- uses: portdeveloper/llms-txt-check-action@v1
  with:
    url: https://docs.example.com
```

Run it after your deploy step, or on a schedule to catch serving-layer breakage between deploys (host redirect rules and CDN config change without a commit):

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

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `url` | required | Deployed site URL; the action fetches `<url>/llms.txt`, or pass the `.txt` URL directly |
| `sample` | all | Check at most n URLs, spread evenly across the file |
| `concurrency` | 8 | Parallel requests |
| `timeout` | 15000 | Per-request timeout in ms |
| `version` | 0.1.4 | llms-txt-check npm version to run |

## What it checks

1. `/llms.txt` exists, returns 200, and is markdown rather than an HTML app shell.
2. The file parses against the spec, with lint warnings for structural issues (duplicates, relative URLs, missing title). Warnings never fail the build.
3. Every listed URL is fetched against the live site. HTTP errors, empty bodies, and `.md` URLs that return HTML fail the build.

## License

MIT
