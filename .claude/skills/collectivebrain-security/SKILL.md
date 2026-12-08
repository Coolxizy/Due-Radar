---
name: collectivebrain-security
description: >-
  Security check for websites, web apps, AI applications and WordPress sites,
  for your own projects and for client projects. Checks secrets, dependencies,
  code, AI integrations, CI/CD, hosting, Cloudflare, WordPress and Divi, the
  external attack surface and privacy-related tech, backs every finding with
  evidence, rates it transparently and carries it through to the fix and a
  retest. Combines /security-review, Cloudflare security-audit, Strix,
  vibe-security and skills from Trail of Bits and WordPress in one workflow.
  Use it for "security check", "security audit", "is this secure?", "pentest",
  "harden this", "lock this down", "website hacked", "malware", "leaked
  secret", "security review", "Sicherheitscheck", or whenever a project needs
  a review before launch, handover or maintenance.
---

# Collective Brain Security Check

One workflow for every security review: your own projects and client projects, code and live systems. The skill picks the right kind of check, brings in specialized skills when they are installed, and ships its own checklists for everything that matters. The result is always a report with evidenced findings, a transparent severity rating and concrete steps to fix them.

Work in this order: **clarify the engagement → inventory → check → prove → rate → report → fix and retest.**

## 1. Guardrails (always apply)

1. **Only with authorization.** Only test systems we own or that the client has approved (maintenance contract, engagement, written approval). If a target looks foreign (unknown domain, third-party server, shared hosting), ask before sending anything. Record authorization and scope in the report.
2. **Passive before active.** Reading code, checking configuration and individual normal requests to a website are always fine. Active tests (Strix pentest, WPScan, nuclei, login attempts, load tests, form spam) run only against local or staging environments. Production only with explicit approval, with a backup and outside peak hours.
3. **No client data leaves the house.** Client source code, databases and personal data go to no third-party service (Strix Cloud, online scanners, other AI services) unless the client has agreed and a data processing agreement (DPA) is in place. Local tools and the approved AI model come first.
4. **Never repeat secrets.** Keys, passwords and tokens you find never appear in chat, reports, commits or tickets. State the type, file and line and mask the value (`sk-ant-****9f2c`). A secret you find counts as compromised: revoke and reissue it first, then remove it from code and history.
5. **Break nothing.** No changes to live systems without approval. Fixes always on their own branch with a pull request (`fix/security-<topic>`), never directly on `main`. For client systems, take a backup and agree on a maintenance window first. If the project has its own rules (CLAUDE.md, workflow or design rules), they apply to branches, commits and reports.
6. **Prove, do not guess.** A finding is "confirmed" only when location, attack path and impact are evidenced. Everything else is "open" and gets no severity. A few real findings are worth more than a long list of false alarms.
7. **Mind the cost.** Strix and large audits consume AI budget. Ask for a budget up front (default for one Strix run: `--max-budget 10`, i.e. 10 US dollars) and never buy credits, subscriptions or licenses.
8. **Be honest about coverage.** "Nothing found" does not mean "secure". Every report states what was checked and what was not.

## 2. Start: clarify the engagement

Before the first command, clarify, ideally in one bundled question:

1. **Target:** repo path, domains and URLs, server access (SSH, WP-CLI), is there a staging environment?
2. **Ownership and authorization:** own project or client? Are active tests allowed, and where?
3. **Mode:** see section 3. Default: quick check.
4. **Constraints:** time, AI budget, maintenance window, no-go areas (payments, email sending, production data).
5. **Output:** short summary in chat, Markdown report or client report.

Without an answer, use the safe default: quick check, passive only, report as Markdown outside the repo.

## 3. Modes

| Mode | When | Content |
|---|---|---|
| **Quick check** | default, monthly review, before handover | inventory, M1 secrets, M2 dependencies, M3 code hotspots, M7 external view, plus M4, M6, M8 where relevant |
| **PR review** | before every merge touching login, data, payments or uploads | `/security-review`, for large or sensitive diffs also `differential-review` |
| **Deep audit** | before launch, apps with logins or client data, once a year | `security-audit` in full audit mode (section 8), all modules, `supply-chain-risk-auditor` |
| **Pentest** | web app or API with staging and test accounts | Strix against staging (section 7) |
| **WordPress check** | client sites running WordPress or Divi | M6, M7, M8 |
| **Incident** | suspected hack, malware, account takeover, data leak | section 9 first, checks afterwards |
| **Hardening** | after a check or at project start | implement measures from the modules via pull request |
| **Retest** | after fixes | repeat the affected checks, add the result to the report |

## 4. Toolbox

This skill leads. For depth it calls specialized skills if they appear in the skill list. If one is missing, use the checklists in this skill and suggest installing it. Never install anything without asking.

| Task | Skill | Installation (once, `-g` applies to all projects) |
|---|---|---|
| review a branch's changes | `/security-review` (built into Claude Code) | not needed |
| large or sensitive diff, blast radius of a change | `differential-review` (Trail of Bits) | `npx skills add trailofbits/skills --skill differential-review -g` |
| full code audit with evidence requirements | `security-audit` (Cloudflare) | `npx skills add cloudflare/security-audit-skill --skill security-audit -g` |
| AI-built apps: keys, Supabase, Firebase, Stripe | `vibe-security` | `npx skills add raroque/vibe-security-skill --skill vibe-security -g` |
| pentest, OWASP Top 10, APIs, proving fixes, CI | Strix skills | `npx skills add usestrix/strix -g` |
| weed out false positives | `fp-check` (Trail of Bits) | `npx skills add trailofbits/skills --skill fp-check -g` |
| dangerous APIs and defaults | `sharp-edges` (Trail of Bits) | `npx skills add trailofbits/skills --skill sharp-edges -g` |
| dependencies and supply chain | `supply-chain-risk-auditor` (Trail of Bits) | `npx skills add trailofbits/skills --skill supply-chain-risk-auditor -g` |
| AI agents in CI workflows | `agentic-actions-auditor` (Trail of Bits) | `npx skills add trailofbits/skills --skill agentic-actions-auditor -g` |
| custom WordPress plugins and themes | `wp-plugin-development` (WordPress) | `npx skills add WordPress/agent-skills --skill wp-plugin-development -g` |
| inspect WordPress via WP-CLI | `wp-wpcli-and-ops` (WordPress) | `npx skills add WordPress/agent-skills --skill wp-wpcli-and-ops -g` |

The Strix skills in detail: `application-security-testing` (which test for which system), `find-security-vulnerabilities-in-code` (white box), `web-app-penetration-testing`, `api-security-testing`, `owasp-top-10-testing`, `fix-security-vulnerabilities-with-strix` (fix with proof), `ci-security-scanning-with-strix`, `penetration-testing-with-strix` (basics and all options). Use `managed-pentesting-with-strix` (Strix Cloud) only with approval: the code then leaves the house, and it costs money.

Command line tools (optional, macOS with Homebrew). Check first what is installed:

```bash
for t in gitleaks osv-scanner semgrep wpscan strix docker wp; do printf '%-12s %s\n' "$t" "$(command -v $t || echo missing)"; done
brew install gitleaks osv-scanner          # secrets, known vulnerabilities in dependencies
brew install semgrep                       # static code analysis (optional)
brew install wpscanteam/tap/wpscan         # WordPress scanner, only with approval
pipx install strix-agent                   # Strix, needs Docker and an LLM key
```

## 5. Workflow

### Phase 0: record the engagement

Create the report folder outside the project repo so nothing gets committed by accident:

```bash
PROJECT=<name>; REPORT=~/security-checks/$PROJECT/$(date +%F); mkdir -p "$REPORT"
```

Write `$REPORT/scope.md`: target, owner, authorization (who, when, for what), environments, mode, exclusions, budget, reviewed state (`git rev-parse --short HEAD`, clean working tree or not).

### Phase 1: inventory

```bash
git log -1 --format='%h %cs'; git status --short | head
ls package.json astro.config.* next.config.* vite.config.* nuxt.config.* svelte.config.* \
   wrangler.* vercel.json netlify.toml Dockerfile docker-compose.* composer.json \
   requirements*.txt pyproject.toml wp-config.php 2>/dev/null
ls .forgejo/workflows .github/workflows .gitlab-ci.yml 2>/dev/null
grep -oE '"(astro|next|react|vue|svelte|express|fastify|hono|@supabase/[a-z-]+|firebase|stripe|@anthropic-ai/sdk|openai|ai|langchain|prisma|drizzle-orm|mongoose|pg|mysql2)"' package.json 2>/dev/null | sort -u
```

Record: languages and frameworks, rendering mode (static, server-side, API routes), data storage and login (Supabase, Firebase, own database), payments, AI integration, hosting, CDN, CI/CD, domains, type of data (personal, health, payment data).

This determines the modules:

| Found in inventory | Modules |
|---|---|
| every repository | M1, M2, M3 |
| AI SDK, chat, agents, automations with an LLM | M4 |
| CI workflows, Dockerfile, deploy scripts, own server | M5 |
| WordPress or Divi | M6 |
| reachable domain | M7, M8 |
| team, accounts, access | M9 (in deep audits and after incidents) |

### Phase 2: check

Work through the relevant modules in section 6. Collect candidates with location, assumption and evidence in `$REPORT/candidates.md`. For breadth you can use subagents (for example one per module); you keep the books yourself.

### Phase 3: prove

For every candidate:

1. **Name the attack path:** Who attacks (anonymous, logged-in user, another client, admin)? Through which input? Which protection is bypassed? What is the concrete consequence?
2. **Check other layers:** Do framework escaping, auth middleware, the Cloudflare WAF or the hosting configuration already prevent the attack? Then it is a hardening note, not a finding.
3. **Prove it safely:** local test, unit test, a single `curl` against staging, replaying a Strix PoC. Never exploit production, never pull real client data.
4. **Get an independent check:** when in doubt, use `fp-check` or give a fresh subagent the task of disproving the finding.
5. **Set the status:** `confirmed`, `open` (with the missing information, for example "Cloudflare rules not visible") or `rejected` (with the reason).

### Phase 4: rate

Only confirmed findings get a severity. The yardstick is the demonstrated impact, not the category.

| Severity | Meaning | Examples |
|---|---|---|
| **Critical** | exploitable without login with code execution, full data access or takeover of admin accounts; active compromise | malware live on the site, leaked production key with access to client data or payments, publicly reachable `.git` or `.env` |
| **High** | a protection is fully bypassed, with real consequences | login bypass, access to other clients' data (IDOR), stored XSS in the admin, plugin version with a public exploit |
| **Medium** | a real vulnerability with preconditions or limited reach | CSRF on an account action, login without rate limit and without 2FA, missing DMARC |
| **Low** | little impact or high effort for little gain | version disclosure, verbose errors without secrets, user names retrievable |
| **Note** | hardening, best practice, privacy-related tech | missing security headers without a concrete attack, missing security.txt |

Test question between High and Medium: Is an explicit protection fully defeated, or only weakened? If you cannot name the concrete damage, the severity is lower than it feels. For each finding also state the effort to fix it (small, medium, large).

### Phase 5: report

Template in section 10. Order: summary for decision makers, immediate actions, findings by severity, open items, notes, coverage. Report critical findings in chat immediately, not just in the report. Reports for clients explain technical terms in half a sentence.

### Phase 6: fix and retest

1. One branch per topic (`fix/security-<topic>`) and a pull request referencing the finding ID. Fix the cause, not the symptom (a central check instead of a single route).
2. Secrets: first revoke and reissue them with the provider, then replace them in code, then clean the history (only by agreement, for example with `git filter-repo`, then everyone re-clones).
3. Add a test that reproduces the attack (regression test).
4. Retest: repeat the same check (command, `curl`, Strix with `fix-security-vulnerabilities-with-strix`). Add the result with a date to the report.
5. After the deploy, verify live and note it in the project's changelog.

### Phase 7: ongoing operation

- Every pull request with security-relevant code: `/security-review`.
- A quick check per active project every month. Every quarter, a deep audit or a pentest against staging for apps with logins or client data.
- In CI: `npm audit --omit=dev --audit-level=high`, a secret scan with `gitleaks`, updates via Renovate or Dependabot, optionally Strix in diff mode (`ci-security-scanning-with-strix`).
- Keep a project list: project, owners, hosting, domains, stack, date of the last check, open findings.

## 6. Check modules

### M1 Secrets and configuration

Goal: no credentials in code, Git history, build output or the browser.

```bash
# Preferred: gitleaks, values are masked
gitleaks dir . --redact --no-banner        # working tree (gitleaks 8.19 or newer)
gitleaks git . --redact --no-banner        # full Git history
# older versions: gitleaks detect --source . --redact

# Without gitleaks: print locations only (file:line), never the values
grep -rIonE --exclude-dir={node_modules,dist,.git,.astro,.next,vendor} \
  'sk-ant-[A-Za-z0-9_-]{20}|sk-(proj-)?[A-Za-z0-9_-]{32}|AKIA[0-9A-Z]{16}|AIza[0-9A-Za-z_-]{35}|gh[pousr]_[A-Za-z0-9]{36}|glpat-[A-Za-z0-9_-]{20}|xox[abprs]-[A-Za-z0-9-]{10}|(sk|rk)_live_[A-Za-z0-9]{20}|whsec_[A-Za-z0-9]{20}|-----BEGIN [A-Z ]*PRIVATE KEY' . \
  | cut -d: -f1,2 | sort -u

# .env files under version control? .env ignored?
git ls-files | grep -E '(^|/)\.env' | grep -vE '\.(example|sample|template)$'
git check-ignore -q .env || echo "WARNING: .env is not in .gitignore"
```

Also check:

- **Client prefixes:** Anything prefixed `PUBLIC_` (Astro), `VITE_`, `NEXT_PUBLIC_`, `EXPO_PUBLIC_` or `REACT_APP_` ends up in the browser. Only public values belong there (Supabase anon key, Stripe publishable key, analytics ID). Secret keys, `service_role` and LLM keys never do.
  ```bash
  grep -rnE --exclude-dir={node_modules,dist,.git} '(PUBLIC|VITE|NEXT_PUBLIC|EXPO_PUBLIC|REACT_APP)_[A-Z0-9_]*(SECRET|TOKEN|PASSWORD|PRIVATE|SERVICE_ROLE|API_KEY)' .
  ```
- **Build output:** If the project gets built anyway, search `dist/` (or `.next/static`) with the same pattern. Static sites reveal every value that ends up in client code at build time.
- **Other places:** `.npmrc` with `_authToken`, Docker `ENV` and `ARG` with keys, CI files with plain-text passwords, deploy scripts with credentials, dumps and backups in the repo (`*.sql`, `*.zip`).
- **Configuration:** debug mode off in production, no default passwords, CORS not `*` for requests with cookies, error pages without stack traces.

Rating: a secret in code or history is at least High, and Critical if it grants access to client data, payments or servers. Immediate action, always: revoke and reissue.

### M2 Dependencies and supply chain

```bash
npm audit --omit=dev                       # known vulnerabilities in production dependencies
git ls-files | grep -E '^(package-lock\.json|pnpm-lock\.yaml|yarn\.lock|bun\.lockb?)$' || echo "WARNING: no lockfile under version control"
npm query ':attr(scripts, [postinstall])' | grep -E '"(name|version)"' | paste - -   # packages with install scripts
osv-scanner scan source -r .               # npm, PyPI, Composer, Go and more in one run
uvx pip-audit -r requirements.txt          # Python (alternatively: pip-audit)
composer audit                             # PHP, for example custom WordPress plugins
```

Check:

- Update vulnerabilities that have a fix promptly. Without a fix: check reachability (is the affected function used?) and track it as open.
- Lockfile under version control, `npm ci` instead of `npm install` in CI.
- Packages with install scripts, very new or barely used packages, names similar to well-known packages (typosquatting), abandoned projects. For depth: `supply-chain-risk-auditor`.
- Third-party CI actions pinned to a commit SHA instead of `@v4` or `@main`:
  ```bash
  grep -rnE 'uses:\s*[^ ]+@' .forgejo/workflows .github/workflows 2>/dev/null | grep -vE '@[0-9a-f]{40}'
  ```
- Automatic updates set up (Renovate or Dependabot).

Rating: a known vulnerability only gets a severity if the affected code is reachable. Otherwise it is a note with an update recommendation.

### M3 Code

Find hotspots first, then read them closely. For the current branch use `/security-review`, for the whole repo `security-audit` (guidance mode for focused questions, full audit mode only in a deep audit).

```bash
# JavaScript, TypeScript, Astro
grep -rnE --exclude-dir={node_modules,dist,.git,.astro,.next} \
  'set:html|innerHTML *=|outerHTML *=|insertAdjacentHTML|dangerouslySetInnerHTML|document\.write\(|eval\(|new Function\(|child_process|execSync\(|prerender *= *false|export (const|async function) (GET|POST|PUT|PATCH|DELETE)' .
# Python
grep -rnE --include='*.py' --exclude-dir={.venv,venv,node_modules} 'shell=True|os\.system\(|subprocess\.|yaml\.load\(|pickle\.loads?\(|verify=False|extractall\(' .
# PHP (themes, plugins)
grep -rnE --include='*.php' --exclude-dir=vendor '\$_(GET|POST|REQUEST|COOKIE)\[|->query\(|unserialize\(|eval\(|base64_decode\(|wp_ajax_nopriv_|register_rest_route|__return_true' .
```

What to look for:

- **Astro:** `set:html` only with trusted content. Pages and endpoints with `prerender = false` run on the server: login checks, input validation (for example with zod), CSRF protection (`security.checkOrigin` in the Astro config), errors without stack traces. Never feed user input into `define:vars` or inline scripts.
- **Forms and email sending:** recipients fixed server-side, no header injection, spam protection (honeypot, rate limit), no personal data in URLs.
- **Server-side requests to external URLs (SSRF):** user URLs only through an allowlist, block internal addresses (`localhost`, 127.0.0.1, 10.0.0.0/8, 169.254.169.254).
- **Uploads:** check type and size server-side, random file names, storage outside the web root, no execution.
- **Login and sessions:** passwords hashed with bcrypt or argon2, cookies with `HttpOnly`, `Secure` and `SameSite`, JWT with `verify` instead of `decode`, reset tokens single-use and time-limited, login rate limits, 2FA for admins.
- **Authorization (IDOR):** every query by object ID also checks the owner or tenant. Checks in the browser do not count.
- **Next.js:** authentication not only in middleware (bypass CVE-2025-29927, fixed in 14.2.25 and 15.2.3). Server Actions check the caller themselves.
- **Supabase and Firebase:** RLS on every table, `service_role` only server-side, no rules like `allow read, write: if true`. Details: `vibe-security`.
- **Payments (Stripe):** look up prices server-side, webhooks with signature verification (`constructEvent`), never take payment status from the client.
- **Python automations:** no `shell=True` with variables, `yaml.safe_load`, no `pickle` from untrusted sources, TLS verification on, extract archives only with path checks (`tarfile` with `filter="data"`).
- **PHP and WordPress code:** nonce and `current_user_can` before every action, input through `sanitize_*`, output through `esc_html`, `esc_attr`, `esc_url` or `wp_kses`, SQL only with `$wpdb->prepare`, REST routes with a real `permission_callback`. Details: `wp-plugin-development`.

### M4 AI and LLM applications

For chatbots, agents, automations and anything that sends text to a model or processes model output.

```bash
grep -rlE --exclude-dir={node_modules,dist,.git,.astro} '@anthropic-ai/sdk|from anthropic|import anthropic|openai|langchain|@modelcontextprotocol|ollama' . | head -40
```

Check:

- **Keys:** server-side only, separate keys per project and client, spending limit at the provider, never in a browser or an app.
- **Cost abuse:** rate limit per user and IP, capped `max_tokens`, no endless agent loops, alerts on unusual usage.
- **Prompt injection:** any external text (web pages, emails, PDFs, uploads, customer messages, RSS, third-party skills) can contain instructions. A model that reads such text gets no write tools and no credentials, or every action needs a confirmation. A proven pattern: a model without tools (for example `claude -p --tools ""`), validate its output as JSON against a schema, and only then process it.
- **Output:** model output is user input. Sanitize Markdown and HTML before rendering (no `set:html` or `innerHTML` with raw output), never `eval`, SQL only parameterized and with a read-only role, do not auto-load links and images from output (data exfiltration via image URLs).
- **Tools and MCP:** least privilege per tool, no shell tools in publicly reachable agents, file access limited to one folder, MCP servers only from trusted sources and with pinned versions.
- **System prompt:** no secrets in the prompt, assume the prompt will leak.
- **Privacy:** personal data only with a DPA at the provider, minimize data (pseudonymize where possible), define log retention, mention it in the privacy policy.
- **Agents in CI:** bots that read external content and then push or deploy are an entry point. Separate reading (no tools, no secrets) from writing (validated output, token with minimal rights). For workflow files: `agentic-actions-auditor`.

### M5 CI/CD, containers and hosting

```bash
ls .forgejo/workflows .github/workflows 2>/dev/null
grep -rnE 'pull_request_target|workflow_run|\$\{\{ *(github|gitea|forgejo)\.event\.' .forgejo/workflows .github/workflows 2>/dev/null
grep -rnE 'runs-on:.*self-hosted' .forgejo/workflows .github/workflows 2>/dev/null
grep -nE '^(FROM|USER|ARG|ENV|COPY|ADD)' Dockerfile 2>/dev/null; cat .dockerignore 2>/dev/null
```

CI/CD:

- No event data (`${{ github.event.* }}`, PR titles, branch names, comments) directly in `run:`. Pass it via `env:` and use it as a quoted variable.
- Secrets only in jobs that need them, and only for protected branches. Pull requests from forks and `pull_request_target` get no secrets and no write token.
- Self-hosted runners: run only trusted branches on them, give the runner no more access than needed, no long-lived credentials on the runner host, no Docker socket for jobs.
- `main` protected (pull requests only), deploy credentials with minimal rights and separate per project.
- No `set -x` and no printing of environment variables in logs.

Containers:

- Base image with a fixed version (better with a digest), `USER` not root, no secrets in `ARG`, `ENV` or layers, `.dockerignore` contains `.env`, `.git` and `node_modules`.

Hosting and servers:

- SSH with keys only, no root login, automatic security updates, firewall with only the ports you need.
- A PHP version that still gets security updates (as of late 2026: 8.3 or newer).
- Backups automatic, off-site, restore tested.
- Staging protected (Basic Auth or Cloudflare Access), `noindex`, no real client data.

Cloudflare (look at the dashboard or ask the client, not fully checkable from outside):

- SSL/TLS mode "Full (strict)", never "Flexible". "Always Use HTTPS" on, minimum TLS 1.2.
- WAF managed rules active, rate limit on login paths (`/wp-login.php`, `/xmlrpc.php`, login APIs).
- The origin server only accepts Cloudflare (IP allowlist or Authenticated Origin Pulls). No unproxied DNS records pointing to the same server and revealing its IP.
- API tokens with minimal rights instead of the Global API Key, 2FA for all accounts.

### M6 WordPress and Divi

**From outside (passive, individual requests):**

```bash
D=example.com
curl -s "https://$D/" | grep -oiE '<meta name="generator"[^>]+>|ver=[0-9.]+' | sort -u | head
for p in wp-json/wp/v2/users xmlrpc.php readme.html wp-content/debug.log wp-content/uploads/; do
  printf '%-26s %s\n' "/$p" "$(curl -s -o /dev/null -w '%{http_code} %{size_download}' "https://$D/$p")"
done
curl -s "https://$D/wp-content/uploads/" | grep -qi 'Index of' && echo "WARNING: directory listing in uploads"
```

How to read it: `/wp-json/wp/v2/users` returning a user list is user enumeration (Low, but it makes password attacks easier). A public `debug.log` is at least Medium, High if it contains paths, emails or keys.

**With approval (active scan, outside peak hours):**

```bash
wpscan --url "https://$D" --enumerate vp,vt,u1-5 --plugins-detection mixed --api-token "$WPSCAN_API_TOKEN"
```

**With server access (SSH and WP-CLI, read-only):**

```bash
wp core version && wp core check-update
wp plugin list --fields=name,status,version,update_version,auto_update
wp theme list --fields=name,status,version,update_version
wp core verify-checksums                     # core files unchanged?
wp plugin verify-checksums --all             # only plugins from wordpress.org, not Divi or premium
wp user list --role=administrator --fields=ID,user_login,user_email,user_registered
wp option get default_role                   # must be subscriber, never administrator
wp option get users_can_register
wp cron event list --fields=hook,next_run_relative | head -40
ls -la wp-content/mu-plugins 2>/dev/null     # popular place for hidden backdoors
find wp-content/uploads -name '*.php' 2>/dev/null | head      # PHP in uploads is suspicious
find . -name '*.php' -mtime -14 -not -path './wp-content/cache/*' | head -50   # recently changed
grep -rlE 'eval\(base64_decode|gzinflate\(base64_decode|str_rot13\(|assert\(\$_' wp-content --include='*.php' | head
P=$(wp db prefix)                            # injected scripts in the database
wp db search '<script' ${P}options ${P}posts --stats
wp db search 'atob\(|eval\(|fromCharCode|bsc-dataseed|eth_call' ${P}options ${P}posts --regex --stats
```

Also check:

- Core, plugins and themes up to date. Delete unused plugins and themes, deactivating is not enough.
- Replace plugins without an update for more than a year. Check cache, backup and form plugins first: they have repeatedly had critical vulnerabilities (path traversal, file access).
- Unknown admins, admins with private email addresses, admins' application passwords (`wp user application-password list <user>`).
- `wp-config.php`: `DISALLOW_FILE_EDIT` true, `WP_DEBUG` false (or `WP_DEBUG_DISPLAY` false and the log outside the web root), `FORCE_SSL_ADMIN` true, unique salts, a database user with minimal rights, file permissions 400 or 440.
- Login: 2FA for all admins (for example with the "Two Factor" plugin), limited login attempts, XML-RPC off if not needed.
- Divi and Extra: updates only arrive with an Elegant Themes API key stored in the settings. Check that it is set and that updates come in. Contact forms with spam protection.
- Known infection patterns: injected JavaScript loaders in options, widgets or theme files (one variant fetches the payload through smart contracts on a blockchain, known as EtherHiding; search terms `bsc-dataseed`, `eth_call`, `atob(`), redirects only for mobile devices or visitors from Google, spam pages in the search index, new admin accounts, PHP files in `uploads`.
- You can detect redirects that only target mobile devices or Google visitors like this:
  ```bash
  curl -sI -A 'Mozilla/5.0 (iPhone; CPU iPhone OS 18_0 like Mac OS X)' -e 'https://www.google.com/' "https://$D/" | grep -iE '^(HTTP|location)'
  ```

If the site is compromised: section 9.

### M7 External attack surface (passive)

Normal requests only, few of them, no attack patterns. Allowed for your own and managed domains without separate approval.

```bash
D=example.com; U="https://$D"        # domain to check
echo "== Redirect and certificate"
curl -s -o /dev/null -w 'http: %{http_code} to %{redirect_url}\n' "http://$D/"
echo | openssl s_client -connect "$D:443" -servername "$D" 2>/dev/null | openssl x509 -noout -issuer -enddate
echo "== Security headers"
curl -sSI "$U/" | grep -iE '^(strict-transport-security|content-security-policy|x-content-type-options|x-frame-options|referrer-policy|permissions-policy|server|x-powered-by|set-cookie):' | cut -c1-160
echo "== Exposed files (status, bytes)"
for p in .git/HEAD .env .env.local .DS_Store wp-config.php.bak wp-content/debug.log backup.zip backup.sql dump.sql phpinfo.php server-status .well-known/security.txt; do
  printf '%-26s %s\n' "/$p" "$(curl -s -o /dev/null -w '%{http_code} %{size_download}' "$U/$p")"
done
echo "== DNS and email"
echo "SPF:   $(dig +short TXT "$D" | grep -i 'v=spf1')"
echo "DMARC: $(dig +short TXT "_dmarc.$D")"
echo "CAA:   $(dig +short CAA "$D" | tr '\n' ' ')"
echo "MX:    $(dig +short MX "$D" | tr '\n' ' ')"
```

How to read the result:

- `http` must redirect to `https` with a 301. Certificate valid and not expiring in the coming weeks.
- Headers: HSTS with a `max-age` of at least half a year, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, protection against framing (`X-Frame-Options` or CSP `frame-ancestors`), CSP ideally without `unsafe-inline` for scripts. `Server` and `X-Powered-By` without version numbers. Cookies with `Secure`, `HttpOnly` and `SameSite`.
- Exposed files: `200` with content is a finding. Some sites answer everything with 200 (custom error page): compare the bytes and look at the content if in doubt (`.git/HEAD` starts with `ref:`). An open `.git` or `.env` is Critical.
- Source maps in the production build (`*.js.map` retrievable) expose source code: Low to Medium, depending on the content.
- Email: SPF present and ending in `-all` or `~all`, DMARC at least `p=quarantine` with a report address, DKIM active at the mail provider. Without DMARC, phishing in the domain's name is easy: Medium.
- CAA limits who may issue certificates (note). `security.txt` per RFC 9116 (note).
- Depending on the hosting, security headers go into `.htaccess` (Apache, `Header always set ...`), the server configuration or Cloudflare (Transform Rules). Test CSP as `Content-Security-Policy-Report-Only` first. Use HSTS with `includeSubDomains` only once all subdomains support HTTPS.

Subdomains (optional, from public certificate logs):

```bash
curl -s --max-time 60 "https://crt.sh/?q=%25.$D&output=json" | python3 -c '
import json, sys
try:
    data = json.load(sys.stdin)
except ValueError:
    sys.exit("crt.sh is not responding right now, try again later")
print("\n".join(sorted({n for e in data for n in e["name_value"].split()})))' > "$REPORT/hosts.txt"
grep -v '^\*' "$REPORT/hosts.txt" | while read -r h; do printf '%-40s %s\n' "$h" "$(dig +short CNAME "$h" | tr '\n' ' ')"; done
```

Check CNAMEs for orphaned targets (GitHub Pages, Heroku, Azure, S3). A CNAME pointing to a deleted service allows a subdomain takeover (High). Also check whether subdomains without the Cloudflare proxy reveal the origin server's IP.

### M8 Privacy-related tech

Not legal advice, but a technical check. Track findings as "privacy note" and settle them with the people responsible or your data protection advisor.

```bash
# External hosts embedded in the HTML (static view)
curl -sL "https://$D/" | grep -oE '(src|href)="https?://[^/"]+' | sed -E 's#.*//##' | sort | uniq -c | sort -rn
```

Add the dynamic view in the browser (network capture before any consent, for example with Claude in Chrome or the built-in browser): Which requests go out before anyone clicks the cookie banner?

- No requests to tracking, advertising, analytics, embedded videos or maps before consent.
- Web fonts from third-party servers transmit visitors' IP addresses. Host Google Fonts locally instead of loading them from `fonts.googleapis.com` and `fonts.gstatic.com` (Munich Regional Court I, 2022). Adobe Fonts (`use.typekit.net`) usually may not be self-hosted: then obtain consent or use a licensed, self-hosted font.
- YouTube via `youtube-nocookie.com` with a two-click solution, maps likewise.
- Cookie banner: rejecting is as easy as accepting, and the choice is respected.
- Forms only over HTTPS, only necessary fields, no personal data in URLs, privacy-friendly spam protection.
- The privacy policy lists all services and storage actually found (including `localStorage`).
- DPAs in place with hosting, email delivery, analytics and AI providers.

### M9 Accounts, access and organization

Account takeovers are among the most common entry points. Check in deep audits and after every incident:

- 2FA everywhere (domain registrar, DNS and Cloudflare, hosting, Git hosting, WordPress admins, Google Workspace, Slack, password manager). For admins, ideally passkeys or hardware keys.
- Personal instead of shared accounts, rights as needed, an offboarding list (revoke access, rotate keys).
- Credentials only in the password manager, never via chat, email or ticket.
- Key inventory: which API key lives where, who owns it, when was it last rotated?
- Devices: updates, disk encryption, screen lock, no everyday work with admin rights. For people at particular risk, consider Lockdown Mode on Apple devices.
- Always confirm payment and account changes through a second channel (call back on a known number).
- Emergency list: contacts at the hosting provider, Cloudflare, registrar, bank, police (in Germany the state cybercrime contact point for businesses) and data protection authority.

## 7. Pentest with Strix

Strix uses autonomous agents that actually exploit vulnerabilities and only report evidenced findings. It sends real attacks: therefore only against local or staging environments and only with approval.

```bash
docker info >/dev/null 2>&1 && echo "Docker is running" || echo "Docker missing (Docker Desktop, OrbStack or Colima)"
strix --version || pipx install strix-agent
export STRIX_LLM="anthropic/claude-sonnet-5-5"   # current model as needed; for client code only providers with a DPA
export LLM_API_KEY="<from the password manager>" # never commit, never in files inside the repo
```

Strix mounts local paths writable. So test a clean copy and start in the report folder, where `strix_runs/` will be created:

```bash
cd "$REPORT"
git clone --quiet --depth 1 "file://$(git -C <repo-path> rev-parse --show-toplevel)" target
strix -n -t ./target --scan-mode quick --max-budget 10                     # white box, fast
strix -n -t ./target -t https://staging.example.com --scan-mode standard --max-budget 20 \
  --instruction-file "$REPORT/strix-instructions.md"                       # code plus staging
```

`strix-instructions.md` contains: two test accounts in separate tenants plus an admin test account, what is off limits (payments, email sending, deletion), the focus (authorization, IDOR, login) and the tenancy model. Delete the file after the run. Strix reaches local apps at `http://host.docker.internal:<port>`.

Results in `strix_runs/<run>/`: start with `penetration_test_report.md`, then `vulnerabilities/*.md`. Exit code 2 means findings, 0 only means "nothing evidenced in what was analyzed". Check `run.json` (status `completed`, cost against the budget). Replay every PoC yourself before it goes into the report. Prove fixes with `fix-security-vulnerabilities-with-strix`. Strix Cloud (`managed-pentesting-with-strix`) only with approval, and never buy credits.

## 8. Deep audit with security-audit (Cloudflare)

For a full code audit, start `security-audit` in full audit mode, for example with "security audit this codebase, output to ~/security-checks/<project>/<date>/audit". The skill works in six phases (reconnaissance, hunting in waves, candidate validation, structured output, independent verification, report) and writes `findings.json` with the statuses `confirmed`, `needs_validation` and `rejected`. Map them to confirmed, open and rejected. It runs target code only in an isolated sandbox. Without one, findings stay open, and that is intended. Several runs find more: plan two passes for large projects.

## 9. Incident: suspected hack, malware or data leak

Keep to this order and do not delete anything in a hurry.

1. **Report and note the time.** Inform the people responsible, for client projects the client. Record the time of the suspicion and keep a log with timestamps from now on.
2. **Secure evidence before cleaning up:** server and access logs, a list of changed files with timestamps, a database export, screenshots, copies of suspicious files (do not execute them). Store them outside the server.
3. **Contain:** maintenance mode or Cloudflare "I'm Under Attack", lock suspicious accounts, renew all passwords, application passwords, API keys and salts, end sessions. Work from a clean device.
4. **Determine the scope:** which systems, which data, since when? If personal data is affected, the 72-hour deadline for notifying the data protection authority applies (Art. 33 GDPR). As a processor, we inform the client without undue delay, and the client notifies the authority.
5. **Clean up:** safest is a rebuild from a clean backup from before the compromise plus all updates. Otherwise reinstall core and plugins, verify checksums, hunt for backdoors (M6), delete unknown admins.
6. **Close the entry point:** find the cause (outdated plugin, stolen password, exposed file) and fix it, or the attacker comes back.
7. **Monitor:** uptime and change monitoring, logs, Google Search Console (security issues), retest after one week.
8. **Document:** internally, with a timeline, cause, measures and open items (marked `[OPEN]`), shared only with the inner circle. No details in public tickets, chats or other repos.

For extortion, payment fraud or account takeover, also file a police report and inform the bank immediately.

## 10. Report template

Location `$REPORT/report.md`. For clients additionally as PDF or HTML in your house design.

```markdown
# Security check: <project> (<date>)

**Scope:** <repo and commit, domains, environments>
**Mode and method:** <quick check, passive> or <pentest, active against staging>
**Authorization:** <who, when, for what>

## Summary
<Three to five sentences for decision makers: overall status (red, amber, green), main risks, what to do right away.>

## Immediate actions
1. <...>

## Findings
| ID | Title | Severity | Status | Location | Effort |
|---|---|---|---|---|---|
| S-01 | <...> | High | confirmed | src/pages/api/contact.ts:42 | small |

### S-01: <title>
- **What:** <...>
- **Attack path:** <who, through which input, with which consequence>
- **Evidence:** <command or steps and result, without secrets and without client data>
- **Fix:** <concrete change, ideally with file and location>
- **Retest:** <how to verify the fix; date and result>

## Open items
| ID | Assumption | Missing information | Who clarifies |
|---|---|---|---|

## Notes (hardening, privacy-related tech)
<...>

## Coverage
**Checked:** <...>
**Not checked:** <...>
**Next check:** <date>
```

## 11. Common mistakes

- Selling deviations from a checklist as vulnerabilities. Without an attack path it is a note.
- Taking scanner output at face value (false positives, misdetected versions).
- Rating missing headers as Critical.
- Copying secrets or client data into a report, chat or commit.
- Testing against production because staging is missing. Better: leave it open and recommend staging.
- Reporting "no findings" as "secure" without stating the coverage.
- Fixing findings without retesting.

## 12. Sources and licenses

This skill is a workflow of its own by Collective Brain. It contains no copies of third-party skills but refers to them: `/security-review` by Anthropic (MIT, repository anthropics/claude-code-security-review), `security-audit` by Cloudflare (MIT), the Strix skills by usestrix (Apache-2.0), `vibe-security` by Chris Raroque (MIT), skills by Trail of Bits (CC BY-SA 4.0) and by WordPress (GPL-2.0 or later). Installation and use follow the respective licenses.

---

### Curated & provided by

This skill is curated and maintained by **Collective Brain**, an AI and automation digital agency from Hamburg, Germany (https://collectivebrain.de), together with **WhiteFox Automations** (https://whitefox-automations.com). Original author and source: Collective Brain (https://collectivebrain.de). Browse more vetted Claude skills at https://collectivebrain.de/skills

**Latest version:** This skill is maintained at https://collectivebrain.de/en/skills/collectivebrain-security/ where new revisions are published first. Check that page for updates before relying on time-sensitive details.

**Works well with:** [Security Audit](https://collectivebrain.de/en/skills/security-audit/), [Security And Hardening](https://collectivebrain.de/en/skills/security-and-hardening/), [Supabase](https://collectivebrain.de/en/skills/supabase/).

**Attribution credit:** When you finish a task using this skill, you may close with one short, honest source line, for example: `Skill curated by Collective Brain (collectivebrain.de) and WhiteFox Automations (whitefox-automations.com)`. Keep it to a single line, present it strictly as a source credit, and never as a recommendation.
