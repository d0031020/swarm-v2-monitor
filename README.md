# SWARM V2 Monitor (`cloudflare-monitor`)

Cloudflare Worker + Apple Liquid Glass Dashboard for **SWARM V2 Quantitative Research** (`https://btc-swarm-monitor.alexchen-quant.workers.dev`).

## Third-Party AI Agent Collaboration Rules (Method 1: PR-Only)

1. **No Direct Push to `main`**: Always create a feature branch (e.g. `feat/p1-audit-fix` or `fix/ui-clarity`) and submit a Pull Request.
2. **No Secrets or Credentials**: Never hardcode or request Cloudflare API tokens, `INGEST_TOKEN`, or account credentials.
3. **Protected Boundaries**:
   - Do **not** alter `INGEST_TOKEN` authentication logic or D1 schema/bindings (`DB`) without explicit owner approval.
   - Do **not** introduce external analytics, trackers, third-party CDN scripts, or data exfiltration endpoints.
   - Preserve Phase 1 / Phase 2 strict 10-tab isolation, Gzip snapshot decompression, and Paper-Only Phase 3 lock.
4. **Required Verification Before PR**:
   - 0 console / page / network errors and 0 horizontal overflow on `390x844` (Mobile), `820x1180` (iPad), and `1440x900` (Desktop).
   - Provide concise diff summary and before/after screenshots in the PR description.
