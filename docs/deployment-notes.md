# Searchkeep deployment, 30 December 2026

Searchkeep is running on Cloudflare behind an owner-only sign-in. The deployment checks passed.
We have not yet verified a signed-in `ready` result or a successful data sync.

## What went live

- Workers Builds deployed the fork's `main` branch from `apps/cloudflare` using `pnpm run build`
  and `pnpm run deploy`. The first build rejected an account-owned token. We disabled that token
  and verified the next build succeeded with a user-owned build token.
- Cloudflare provisioned D1 and applied all 18 migrations. A scheduled task checks for work every
  15 minutes. It only syncs after an authenticated request establishes readiness.
- Cloudflare Access covers the entire HTTPS hostname with one allowed email. Managed OAuth protects
  MCP. We disabled `workers.dev` and preview URLs and left the organization-wide session unchanged.
- The Worker stores its Access configuration and read-only Cloudflare runtime credentials in four
  Worker Secrets. The runtime token is separate from the build token. External writes remain off.

Before Access went live, Searchkeep showed its locked page and returned 403 for the status API and
MCP. Afterward, browsers reached Cloudflare sign-in. Anonymous API requests and both GET and POST
to `/mcp` returned 401. These checks confirm anonymous requests were blocked, not that sign-in or
data imports succeeded.

## First sign-in and ongoing maintenance

1. Sign in and open **Settings → Setup checks**. Confirm `ready` before connecting sources.
2. Add a site under **Settings → Sites**. Connect the sources you use following the
   [deployment guide](deploy.md#11-add-your-sites). Run **Settings → Sync → Sync now** and check
   that data arrives. Large history imports can take several days.
3. Monthly, check the last successful sync, skipped work, CPU errors and D1 storage. Review the
   Access allowlist and token permissions whenever access changes.
4. Before upgrading, read the [release notes](../CHANGELOG.md) and [upgrade steps](deploy.md#upgrading).
   Sync the fork's `main` branch, then check the build and readiness. Only changes under
   `apps/cloudflare/*`, `packages/*` or `pnpm-lock.yaml` trigger deployment. This document lives
   on a separate branch to keep `main` aligned with upstream.

## Annual hosting budget in USD

For one owner and modest usage, estimate **$0 extra per year** within the free allowances, excluding
domain renewal and maintenance time. This is a pricing estimate as of 30 December 2026, not a billing
statement. Other projects share account quotas.

- [Workers Free](https://developers.cloudflare.com/workers/platform/pricing/) includes 100,000 requests
  per day and 10 ms of CPU per invocation. The schedule runs 96 times a day, but heavy imports can
  hit the CPU limit even with very few visitors.
- [D1 Free](https://developers.cloudflare.com/d1/platform/pricing/) includes 5 million rows read and
  100,000 written daily. Watch the [500 MB per database limit](https://developers.cloudflare.com/d1/platform/limits/)
  as history grows. Hitting a free limit can interrupt sync rather than generate an overage bill.
- [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/limits-and-pricing/) includes
  3,000 free build minutes per month. [Browser Run](https://developers.cloudflare.com/browser-run/pricing/)
  includes 10 free minutes per day for fallback requests such as Bing retries.

Consider Workers Paid if sync repeatedly hits CPU limits or D1 approaches its size limit. The base
price is **$5 per month ($60 per year) per account**, plus usage above included allowances. If the
account already pays for Workers, adding Searchkeep does not incur another base subscription.
