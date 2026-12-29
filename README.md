# A11yEco WCAG 2.2 Accessibility Action

Automated **WCAG 2.2 accessibility testing** for GitHub Actions, powered by [`@a11yeco/cli`](https://www.npmjs.com/package/@a11yeco/cli), [axe-core](https://github.com/dequelabs/axe-core), and [Playwright](https://playwright.dev).

- **Multi-page crawling:** Crawl via internal links (`--crawl links`) or `sitemap.xml` (`--crawl sitemap`).
- **Baseline regression gating:** Commit `.a11yeco/baseline.json` and fail PRs only on **new** violations (`fail-on-new: 'true'`) without blocking on legacy debt.
- **GitHub Code Scanning (SARIF):** Emit SARIF 2.1.0 directly into your repository's **Security → Code scanning** tab, with every rule linking straight to copy-paste HTML fix guides at [a11yeco.com/wcag](https://a11yeco.com/wcag).
- **Zero accounts, zero telemetry:** Runs completely inside your GitHub Actions runner.

📖 **Docs:** [a11yeco.com/products/cli](https://a11yeco.com/products/cli) · [CI/CD Guide](https://a11yeco.com/solutions/ci-cd) · [Contrast Checker](https://a11yeco.com/tools/contrast-checker) · [MCP Server for AI Agents](https://a11yeco.com/products/mcp)

---

## Quick Start (Baseline Regression Gate + SARIF)

```yaml
name: Accessibility

on:
  pull_request:
    branches: [main]

permissions:
  contents: read
  security-events: write

jobs:
  a11y:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Start preview server
        run: |
          npm ci
          npm run build
          npm run start &
          npx --yes wait-on http://localhost:3000 --timeout 60000

      - name: Run A11yEco WCAG 2.2 scan
        uses: amber1rn14is015/a11yeco-action@v1
        with:
          url: http://localhost:3000
          crawl: sitemap
          sitemap: http://localhost:3000/sitemap.xml
          baseline: .a11yeco/baseline.json
          fail-on-new: "true"
          format: sarif
          output: a11yeco-report.sarif
          upload-sarif: "true"
```

## First-Time Baseline Creation

Run once locally to capture existing violations without stalling development:

```bash
npx @a11yeco/cli https://staging.example.com \
  --crawl sitemap \
  --sitemap https://staging.example.com/sitemap.xml \
  --save-baseline .a11yeco/baseline.json
```

Commit `.a11yeco/baseline.json` to your repository. From then on, pull requests fail only when a new violation is introduced or an existing issue gets more severe.

---

## Inputs

| Input | Default | Description |
|---|---|---|
| `url` | *(required)* | Target URL(s) or local HTML file path(s), space-separated. |
| `format` | `sarif` | Output format: `sarif`, `markdown`, `json`, or `html`. |
| `output` | `a11yeco-report.sarif` | Output file path. |
| `level` | `A,AA` | Comma-separated WCAG conformance levels (`A`, `AA`, `AAA`). |
| `crawl` | `""` | Optional crawl mode: `links` or `sitemap`. |
| `sitemap` | `""` | Sitemap URL (required when `crawl: sitemap`). |
| `max-pages` | `50` | Maximum pages to scan when crawling. |
| `concurrency` | `4` | Parallel pages scanned (1–32). |
| `selector` | `""` | Optional CSS selector for component-level scans. |
| `fail-on` | `""` | Fail if violations meet/exceed severity (`critical`, `serious`, `moderate`, `minor`). |
| `baseline` | `""` | Path to baseline JSON file for regression diffing. |
| `save-baseline` | `""` | Path to write refreshed baseline (only written when gates pass). |
| `fail-on-new` | `""` | `'true'` (any new violation) or severity threshold (`critical`–`minor`). |
| `bypass-csp` | `false` | Bypass CSP when injecting axe-core. |
| `verbose` | `false` | Include per-page details in multi-page reports. |
| `cli-version` | `latest` | npm version of `@a11yeco/cli` to install. |
| `install-playwright` | `true` | Install Playwright Chromium automatically. |
| `upload-sarif` | `false` | Upload SARIF report to GitHub Code Scanning (`security-events: write`). |

## Outputs

| Output | Description |
|---|---|
| `report-path` | Path to the generated report file. |
| `exit-code` | Exit code returned by `@a11yeco/cli`. |

---

## Companion Tools

- **[Chrome Extension](https://chromewebstore.google.com/detail/cphcghfaogclhhcfobcabdabebnfbbhn):** Auto-scan side panel with contrast auto-fix and **Copy AI Fix Prompt**.
- **[`@a11yeco/mcp`](https://github.com/amber1rn14is015/a11yeco-mcp):** MCP server for Cursor, Claude Code, and Antigravity.
- **[Free Web Scanner](https://a11yeco.com/scan):** Zero-install browser-based WCAG 2.2 scanner.
- **[WCAG 2.2 Rule Explorer](https://a11yeco.com/wcag):** Copy-paste failing vs. passing HTML examples for every axe-core rule.

## License

MIT © A11yEco
