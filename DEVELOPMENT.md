# Kork

Kork (code name `zelda`) is a self-serve themed link-page service by SUBCULT. People sign up, add their socials, payment handles, crypto addresses, QR codes, embeds and contact card, pick a theme, and publish at `/{name}`. Custom domains run through Cloudflare for SaaS on kork.subcult.tv (see `docs/custom-domains-cloudflare.md`).

- **Go API + server-rendered pages.** Public pages are plain HTML and CSS with one small script for copy buttons, sharing and click counts. No React or third-party requests on visitor pages, apart from embeds a page owner adds.
- **React editor** (`web/`) at `/app`, built into the Go binary.
- **PostgreSQL** for everything except uploaded images, which live on disk.

## What a page can hold

| Block | Examples |
|---|---|
| Service | 92 entries: Instagram, TikTok, X, Bluesky, Mastodon, YouTube, Twitch, Spotify, Bandcamp, Patreon, Substack, Etsy, Cash App, PayPal, Venmo, Ko-fi, Buy Me a Coffee, Stripe links, Zelle, Bitcoin, Lightning, Ethereum, Monero, WhatsApp, Telegram, Signal, Discord, Calendly, GitHub, LinkedIn… |
| Link | Any http(s), `mailto:`, `tel:` or `sms:` link, with optional thumbnail |
| Embed | YouTube, Vimeo, Spotify, SoundCloud, Twitch, Apple Music |
| QR code | Any text or URL; any link or service can also show its own QR |
| Copy button | Usernames, Zelle email, wallet addresses |
| Contact card | "Save contact" downloads a vCard |
| Location | Opens an address in maps |
| Heading, text, image, divider | Layout and content |

Handles are checked and turned into URLs per service (`$cashtag` → `https://cash.app/$cashtag`, `@you@instance` → the Mastodon profile). Pasted profile URLs are accepted only on that service's domains. Copy-only payment services (Zelle, crypto) render as copy buttons, and crypto addresses get a scannable `bitcoin:`/`monero:`/… QR code.

Themes: 10 presets (including **Signal**, modeled on socials.subcult.tv) plus overrides for 7 colors, font, button style and shape, layout (stacked buttons or numbered ledger), and solid/gradient/image backgrounds.

Brand icons come from [Simple Icons](https://simpleicons.org) (CC0). Brands that Simple Icons doesn't carry, such as LinkedIn, fall back to a category icon. Regenerate with `make icons`.

## Running locally

Requires Go 1.26+, Node 22+, and Docker for Postgres.

```bash
make web    # build the editor once (or after editor changes)
make run    # starts Postgres on :5433 and the server on :8080
```

Open http://localhost:8080/app/signup. Without SMTP, verification and reset links are printed in the server log. Set `ZELDA_ADMIN_EMAILS` to make your account an admin.

For editor work, run `cd web && npm run dev` alongside `make run`; Vite proxies API and preview calls to :8080.

`scripts/seed-demo.sh http://localhost:8080 server.log` creates a verified demo account with a published page (set `PRESET=pastel` etc. to change theme).

## Tests

```bash
make test       # Go unit tests, the Postgres end-to-end test, editor typecheck and Vitest
```

The end-to-end test (`internal/server/server_test.go`) drops and recreates the schema of the database in `ZELDA_TEST_DATABASE_URL`. `make test-go` points it at a separate `zelda_test` database.

### Continuous integration

Pull requests are checked on the GitHub organization copy by
[Mirror CI](.github/workflows/mirror-ci.yml), which runs on every pushed branch
except `main`; a bridge reports its `Mirror CI gate` job to Gitea as the
`GitHub CI / Mirror CI gate` status. Gitea Actions runs [CI](.gitea/workflows/ci.yml)
on pushes to `main` (except documentation-only ones) and manual dispatches. Both
run the same job. It checks Go formatting and vet, verifies Go modules, installs
the editor's locked dependencies, runs TypeScript and Vitest checks, and builds
the production editor. It then runs all Go tests with the race detector against
a fresh PostgreSQL 17 service and builds the server with the editor embedded.
The job uses Node 22 and the Go version declared in `go.mod`.

The database and its credentials exist only for the CI job. No repository
secrets are required. CI validates the application; it does not deploy it.

## Deploying

`docker compose up -d --build` runs Postgres, the app, and Caddy. Copy `.env.example` to `.env` first.

1. Point `ZELDA_HOST` (for example `links.subcult.tv`) at the Caddy host.
2. Custom domains: the user adds a hostname in the editor, creates the TXT record `_zelda.<host>` and a CNAME to `ZELDA_DOMAIN_TARGET`, then presses Verify. The app checks both records. Caddy issues a certificate on the first request after asking `/internal/tls-ask`, which approves only verified domains. Caddy blocks `/internal/*` from outside, and the app answers it only for private-network callers.
3. Configure SMTP before opening signups. Unverified accounts can build pages but can't publish them. Email sign-up blocks also use it for visitors' confirmation links.
4. Set `ZELDA_SECRET_KEY` (`openssl rand -base64 32`) to let email sign-up blocks send addresses to a creator's own Brevo list. It encrypts their Brevo API keys at rest. Without it, sign-up lists can only be kept in Kork.

Stats are daily totals per page: views, clicks, referrer domains and countries (from Cloudflare's `CF-IPCountry` header). No IPs, cookies or user agents are stored. An hourly job deletes rows older than `ZELDA_STATS_RETENTION_DAYS` (default 400) and sends the opt-in weekly stats email on Mondays (UTC); the editor shows up to 30 days on Free and 365 on Pro.

Ports 80 and 443 must reach Caddy for ACME. If the service sits behind an existing edge proxy instead, drop the `caddy` service, forward the base host and custom domains to `zelda:8080`, keep `/internal/*` private, and reuse the same `ask` URL for on-demand TLS.

### Automated deploys

**Since December 21, 2026 Kork runs on the AWS server `vneshka`, not on the NUC.** CI still calls the NUC with the same key. The NUC checks and builds the commit, then sends the image to `vneshka`, which dumps the database, starts the new version, checks it and goes back if it fails. The scripts that run are `hosts/vneshka/deploy/kork-deploy-nuc.sh` and `kork-activate.sh` in `PatrickFanella/homelab-stacks`; `deploy/nuc/kork-deploy.sh` below is the earlier version. Live settings are in `/srv/apps/zelda/.env` on `vneshka`.

Every push to `main` that passes the CI checks is deployed to the NUC by the `deploy` job in [CI](.gitea/workflows/ci.yml). A manual run of the workflow deploys `main`, or the commit given as the `sha` input, which is how to roll back: any commit on `main` can be deployed again.

The job SSHes to the NUC with the `NUC_DEPLOY_KEY` repository secret. On the NUC that key is restricted in `~/.ssh/authorized_keys` to one forced command, an installed copy of [`deploy/nuc/kork-deploy.sh`](deploy/nuc/kork-deploy.sh), so the key can't open a shell or run anything else. The host key is pinned in `deploy/nuc/known_hosts`. The script refuses commits that aren't on `origin/main`, takes a verified backup, builds `zelda:<short sha>`, writes `releases/<short sha>/` with the activation and rollback overrides, activates it with the NUC's compose override chain and waits for the health check; if activation or the health check fails it puts the previous image back and the job fails. Deploys are serialized with a lock.

Because the installed copy is what runs, a change to `deploy/nuc/kork-deploy.sh` takes effect only after `install -m 0755 deploy/nuc/kork-deploy.sh ~/.local/bin/kork-deploy` on the NUC; the deploy log warns when the two differ. Database migrations run when the new server starts, so keep them additive; the previous image must still run on the new schema for the automatic rollback to work.

Pre-deploy backups go to `backups-deploy/` (7 kept, copied to Almaz), separate from the nightly `backups/` retention. A failed deploy posts to the same ntfy topic as a failed backup. A push to `main` that changes only documentation (`docs/`, top-level `.md` files, `LICENSE`) runs the checks but skips the deploy.

### Behind an existing proxy

`docker-compose.proxy.yml` runs only Postgres and the app, published on `ZELDA_PUBLISH`. Point the proxy's hostname at that port, set `ZELDA_TRUST_PROXY=true` together with `ZELDA_CLIENT_IP_HEADER` or `ZELDA_PROXY_HOPS` (see `.env.example`), and set `ZELDA_CUSTOM_DOMAINS=false` unless the proxy can issue certificates for arbitrary hostnames. The editor then hides the Domains tab.

Rate limits key on the visitor's address. With only `ZELDA_TRUST_PROXY=true`, Kork uses the leftmost `X-Forwarded-For` entry and logs a warning at startup, because a client can put any address there when a proxy appends to the header. Behind Cloudflare, set `ZELDA_CLIENT_IP_HEADER=CF-Connecting-IP`. Otherwise set `ZELDA_PROXY_HOPS` to the number of proxies that append to `X-Forwarded-For`; Kork then takes the entry that many places from the right.

Behind a Cloudflare tunnel, custom domains can use Cloudflare for SaaS instead: set `ZELDA_CLOUDFLARE_TOKEN` and `ZELDA_CLOUDFLARE_ZONE_ID`, and point `ZELDA_DOMAIN_TARGET` at the zone's customer CNAME target. Adding a domain then creates a Cloudflare custom hostname, and Cloudflare issues the certificate. See `docs/custom-domains-cloudflare.md`.

Plans: accounts are Free or Pro. Pro comes from a Stripe subscription, a SUBCULT Patreon membership, or a grant by hand under Admin → Users; billing setup is in `docs/billing.md`. Limits and Pro features are in `internal/plans/plans.go`; see "Plans" in `docs/api.md`. `ZELDA_FREE_PAGE_LIMIT` (default 5) sets how many pages a Free account can create. Pro stats go back 365 days, so keep `ZELDA_STATS_RETENTION_DAYS` at 365 or more.

Admins are the addresses in `ZELDA_ADMIN_EMAILS`, once verified. Without SMTP, verify an account by hand: `UPDATE users SET email_verified_at = now() WHERE lower(email) = '...'`.

### Backups and restore

`scripts/backup.sh` writes `database.dump` (pg_dump custom format, checked with `pg_restore --list`), `uploads.tar.gz`, row counts and checksums to `backups/<timestamp>/`, keeps the newest `KEEP` (14), and with `REMOTE=host:/path` copies each backup there and verifies its checksums. Set `NTFY_URL` to get failure alerts. Run it from cron or a systemd timer.

To restore into a stopped deployment:

```bash
docker compose -p zelda -f docker-compose.proxy.yml up -d postgres
docker compose -p zelda -f docker-compose.proxy.yml exec -T postgres \
  pg_restore -U zelda -d zelda --clean --if-exists --no-owner < backups/<stamp>/database.dump
docker run --rm -v zelda_uploads:/data -v "$PWD/backups/<stamp>:/b:ro" postgres:17-alpine \
  sh -c 'tar -xzf /b/uploads.tar.gz -C /data && chown -R 65532:65532 /data/uploads'
docker compose -p zelda -f docker-compose.proxy.yml up -d zelda
```

The `.env` file is not backed up; recreate it from `.env.example` (a new `POSTGRES_PASSWORD` is fine when restoring into a fresh volume). Keep a copy of `ZELDA_SECRET_KEY` somewhere safe: Brevo API keys saved in the database can only be decrypted with it, and with a new key creators have to enter theirs again.

### Terms and privacy

`/terms` and `/privacy` are rendered from `internal/render/templates/legal.html`. The owner approved SUBCULT as operator, Illinois/USA governing law, an 18-year minimum and `info@subcult.tv` as contact on October 8, 2026. `render.TermsVersion` (`2026-12-21`) is stored with each new signup, so change it whenever the wording changes. The signup confirmation includes the age requirement; no birth date is collected. The privacy policy describes what the code stores; update it when that changes. `ZELDA_CONTACT_EMAIL` (default `info@subcult.tv`) is the contact address shown on both pages.

Users manage their account at `/app/settings`: change password or email, download a ZIP of their data, or delete the account.

### Abuse controls

- Email verification before publishing.
- Per-IP and per-account rate limits on signup, login, mail, uploads, imports, link previews, reports and click beacons (in-process, so run one replica).
- Server-side fetches (link-page import, link previews) refuse private, loopback, link-local and metadata addresses at dial time, allow only ports 80/443, and cap redirects, time and size. Fetched images are stored as uploads, never hotlinked.
- Reserved names (`admin`, `api`, `support`…), URL scheme allowlist, image-only uploads checked by content (no SVG), strict CSP on public pages.
- Visitors can report a page; admins see reports in the editor and can suspend pages or accounts.
- New accounts can publish after `ZELDA_PUBLISH_MIN_ACCOUNT_AGE` (default `24h`, `0` turns it off). Admins can approve an account sooner from the Admin screen. Accounts that existed before this gate was added are trusted.
- Link screening. Block destinations are checked on save, and published pages are re-checked every 6 hours. A page that links to a listed URL is unpublished and reported as `phishing`. Providers, which can be combined:
  - `ZELDA_SAFE_BROWSING_KEY`: Google Safe Browsing Lookup API v4. Google's terms limit this API to non-commercial use; a paid service needs Google Web Risk instead.
  - `ZELDA_BLOCKLIST_FILE`: one entry per line. A hostname blocks that host and its subdomains; a hosts-file line (`0.0.0.0 host`) works the same way; a full `https://` URL blocks only that URL. `#` starts a comment. PhishTank's `online-valid.csv` is also supported, using only verified, online URLs and leaving other pages on shared hosts accessible.
  - `ZELDA_BLOCKLIST_URL`: a feed downloaded at startup (when the file is older than a day) and then daily, saved to `ZELDA_BLOCKLIST_FILE` if set. PhishTank's `https://data.phishtank.com/data/online-valid.csv` permits commercial use ([FAQ](https://www.phishtank.org/faq.php)); automated downloads should use an application key, though keyless downloads are limited to a few per day ([developer guide](https://www.phishtank.org/developer_info.php)). Kork sends a descriptive User-Agent and refreshes daily. URLhaus and OpenPhish require a separate review of their access and commercial-use terms before configuring them.

  Keep the cache outside the public upload directory, for example `ZELDA_BLOCKLIST_FILE=/data/screening/phishtank.csv` in the Compose data volume. Seed it from a successfully parsed download before activation so startup has a populated list. Failed, empty or malformed downloads preserve the last good cache. Feed coverage and freshness are limited; screening cannot guarantee every phishing link will be detected.

  With no provider set, nothing is screened and the server logs a warning at startup. Verdicts are cached for 24 hours (safe) and 7 days (listed). If a provider is down, unlisted links are allowed and checked again later.

## Brand

The Kork identity lives in subcult-studio (`branding/2026-10-01-packs/brands/kork`). The web copies in `internal/render/static/brand/` come from that pack; see `SOURCE.txt` there. The landing page, editor chrome and favicon use it; user pages keep their own themes. The server name comes from `ZELDA_APP_NAME` (default `Kork`).

## Layout

```
cmd/zelda          entry point
internal/catalog   services, block types, themes
internal/blocks    block validation and render items, embeds, vCard
internal/render    public page templates and static CSS/JS
internal/server    HTTP handlers, auth, rate limits
internal/store     Postgres queries
internal/billing   Stripe and Patreon clients, webhook signatures, grant rules
internal/seal      AES-GCM encryption of stored secrets (ZELDA_SECRET_KEY)
internal/db        pool and embedded migrations
web/               React editor (Vite)
docs/api.md        API contract between editor and server
docs/billing.md    Stripe and Patreon setup for the owner
deploy/Caddyfile   TLS and on-demand certificates
```

CI uses Go 1.26.12 (from `go.mod`) and checks reachable Go advisories with pinned govulncheck 1.7.0. The editor audit rejects high/critical findings, including development dependencies. Main pushes run the single test/build job on Gitea and branch pushes run it on GitHub, so each commit is checked once. On Gitea the job binds its disposable PostgreSQL service by run/attempt; on GitHub it reaches the service at 127.0.0.1. Both force fresh race tests and build the embedded editor/server. Runtime provider/payment and browser acceptance remain separate.
