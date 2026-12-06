# Server Defense Outcome Report — `masjup.my.id`

> **Result:** **0 Security Breaches** | **2,737 Hostile Requests Intercepted** | **2,454 Distinct Attacking Actors Blocked** | **4,341 IP Addresses Evaluated**

This repository publishes the complete, sanitized security audit report and interactive evidence portal for `masjup.my.id` following a multi-day automated attack campaign peaking in a sustained 12-hour coordinated botnet wave on **December 4–5, 2026 (UTC)**.

All raw client IPv4/IPv6 addresses, private API routes, session/cookie identifiers, and internal infrastructure topology details have been redacted in accordance with responsible operational security practices while preserving **100% of the recorded incident ledger (`2,454` entries / `2,737` blocked hits)**.

---

## 1. Executive Summary

| Metric | Verified Total | Notes |
| :--- | :---: | :--- |
| **Security Breaches / Compromised Assets** | **0** | Zero unauthorized logins, zero leaked files, zero dropped availability |
| **Total Blocked Attack Requests** | **2,737** | 100% of detected hostile requests intercepted automatically |
| **Distinct Attacking Actors** | **2,454** | Published individually in [evidence.json](evidence.json) as salted SHA-256 hashes |
| **Total IP Addresses Evaluated** | **4,341** | Tracked across active enforcement states |
| **Permanently Banned IPs** | **1,225** | Escalated for high-severity exploit, injection, admin, or botnet activity |
| **24-Hour Active Watchlist** | **3,115** | Short-term behavioral watchlist entries (`+1` permanent watch) |
| **Peak Single-Day Wave (`2026-12-05`)** | **2,311 hits** | Driven by `2,044` distinct threat actors in one UTC day |
| **Peak Single-Hour Burst (`2026-12-05T04:00Z`)** | **792 hits** | Sent by `647` distinct attacking actors within 60 minutes |
| **Audit Period (UTC)** | `2026-11-23` → `2026-12-06` | Continuous automated edge & application-layer mitigation |

**Live Interactive Evidence Portal:** Look through every chart, filter, GeoIP summary, and all **2,454 sanitized attack rows** interactively in [`index.html`](index.html) (or download the complete JSON dataset directly from [`evidence.json`](evidence.json)).

---

## 2. Attack Timeline Breakdown

### A. Daily Volume (`2026-11-23` to `2026-12-06 UTC`)

Baseline automated internet background noise averaged **1–10 blocked attempts/day** prior to December 4. On **December 4–5, 2026**, coordinated botnet sweeps spiked traffic by over **250x**:

| UTC Date | Unique Attacking Actors | Blocked Hits | Phase |
| :--- | :---: | :---: | :--- |
| `2026-11-23` | 6 | 8 | Baseline scanner noise |
| `2026-11-24` | 2 | 3 | Baseline scanner noise |
| `2026-11-25` | 7 | 10 | Baseline scanner noise |
| `2026-11-26` | 1 | 2 | Baseline scanner noise |
| `2026-11-28` | 1 | 2 | Baseline scanner noise |
| `2026-11-30` | 2 | 3 | Baseline scanner noise |
| `2026-12-01` | 4 | 8 | Baseline scanner noise |
| `2026-12-02` | 3 | 5 | Baseline scanner noise |
| `2026-12-03` | 1 | 1 | Pre-surge quiet window |
| **`2026-12-04`** | **378** | **379** | **Coordinated Wave Begins (`22:00Z`)** |
| **`2026-12-05`** | **2,044** | **2,311** | **Peak Multi-Wave Botnet Siege** |
| `2026-12-06` | 5 | 5 | Residual verification probes |

### B. Peak 12-Hour Siege Progression (`2026-12-04T20:00Z` – `2026-12-05T10:00Z`)

Almost **98% of the entire campaign (`2,417` actors / `2,685` hits)** occurred inside a single 12-hour window starting at `2026-12-04T22:00 UTC`:

| Hour Window (UTC) | Unique Actors | Blocked Hits | Observed Pattern |
| :--- | :---: | :---: | :--- |
| `2026-12-04T20:00Z` | 1 | 1 | Early reconnaissance probe |
| `2026-12-04T21:00Z` | 1 | 1 | Early reconnaissance probe |
| **`2026-12-04T22:00Z`** | **288** | **289** | **Burst 1: Distributed scanner sweep triggers auto-ban** |
| `2026-12-04T23:00Z` | 82 | 82 | Sustained automated endpoint probing |
| `2026-12-05T00:00Z` | 229 | 232 | Admin & console path enumeration surge |
| **`2026-12-05T01:00Z`** | **458** | **460** | **Escalation across rotated proxy IPs** |
| `2026-12-05T02:00Z` | 30 | 32 | Brief inter-wave pause |
| **`2026-12-05T03:00Z`** | **635** | **715** | **Burst 2: Heavy unauthorized admin & scanner flood** |
| **`2026-12-05T04:00Z`** | **647** | **792** | **Peak Intensity Hour (`792` hostile requests)** |
| `2026-12-05T05:00Z` | 10 | 19 | Targeted post-burst exploit & SQLi/XSS checks |
| `2026-12-05T06:00Z` | 7 | 12 | Exploit & traversal follow-up probes |
| `2026-12-05T07:00Z` | 10 | 16 | Follow-up CMS/admin probes |
| `2026-12-05T08:00Z` | 10 | 20 | Follow-up exploit probes |
| `2026-12-05T09:00Z` | 6 | 11 | Late tail probes |
| `2026-12-05T10:00Z` | 2 | 2 | Wave subsided |

---

## 3. Attack Vector & Payload Classification

Every intercepted attempt was categorized by hostile signature behavior across all **2,454 entries**:

| Threat Category | Unique Actors | Blocked Hits | Primary Attack Signatures Observed |
| :--- | :---: | :---: | :--- |
| **Admin & Backup Probe** | 1,452 | 1,691 | Unauthorized administrative login/token probing and backup discovery |
| **Automated Scanner / Bot** | 741 | 742 | Scripted headless botnets (`python-requests/2.`, `go-http-client/1.`) |
| **Exploit & CMS Path Scan** | 186 | 199 | `/console`, `/actuator`, `/xmlrpc.php`, `/wp-login.php`, `/wp-admin`, `/phpmyadmin`, `/.env`, `/backup.tar` |
| **SQLi / XSS / Path Traversal** | 49 | 55 | `../` traversal, `/etc/passwd`, `' or '1'='1`, `union select`, `<script`, `onload=`, `onerror=` |
| **Unauthorized Webhook Probe** | 14 | 23 | Invalid/unauthenticated external webhook calls |
| **Subnet Auto-Escalation** | 6 | 18 | Coordinated `/24` / `/64` subnet bans triggered when 3+ IPs from one range attacked |
| **Rate Limit Violation** | 4 | 7 | Abusive burst request throttling |
| **Auth / Session Tampering** | 2 | 2 | Tampered session cookies / session validation anomalies |

---

## 4. Geographic Origin Summary (GeoIP)

Attack traffic spanned **25 resolved countries** alongside **UNRESOLVED** edge-proxied/CGNAT scanner pools (`2,383` actors / `2,639` hits where origin headers were anonymized/unresolved at proxy handoff). Top resolved origin countries by blocked hits include:

- **Indonesia (`ID`):** 21 actors / 31 hits
- **United States (`US`):** 12 actors / 15 hits
- **Japan (`JP`):** 6 actors / 10 hits
- **Germany (`DE`):** 6 actors / 6 hits
- **Singapore (`SG`):** 3 actors / 5 hits
- **Andorra (`AD`):** 2 actors / 4 hits
- **United Kingdom (`GB`):** 2 actors / 3 hits
- Additional origins (`1–2` hits each): `UA`, `RU`, `IN`, `HK`, `BE`, `AU`, `TN`, `RO`, `PK`, `PH`, `NL`, `MD`, `KR`, `IQ`, `ES`, `CH`, `CA`, `BR`

---

## 5. Sanitization & Operational Privacy Guarantees

To share verifiable attack proof transparently without introducing security risks, the published dataset (`evidence.json` + `index.html`) enforces strict redaction:

1. **IP Address Anonymization:** Every source IPv4, IPv6, and CIDR subnet string is transformed via a domain-salted SHA-256 hash into an irreversible tag (`ipv4#<8hex>`, `ipv6#<8hex>`, `subnet#<8hex>`). No raw attacker or user IPs are stored or published.
2. **Private Route & Token Redaction:** Common public exploit payloads (`/wp-login.php`, `/xmlrpc.php`, `/console`, `/actuator`, `/.env`, `/etc/passwd`, SQLi/XSS payloads) are retained verbatim as forensic signatures, while any application-specific routes, webhook slugs, or cookie identifiers are replaced with neutral placeholders (`[redacted-webhook-endpoint]`, `[admin-auth-probe]`, `[redacted-billing-route]`, etc.).
3. **Zero Internal Topology Disclosure:** Host operating system paths, database schemas, deployment configs, and internal service internals are excluded from this repository.
4. **Checksum Integrity:** All metrics and all **2,454 incident rows** are covered by a canonical JSON SHA-256 checksum (`integrity_sha256`) inspectable via the **Verify SHA-256** modal on the web page.

---

## 6. Repository Contents

- [`index.html`](index.html) — Self-contained interactive report displaying daily/hourly SVG charts, enforcement summary, GeoIP distribution, and a searchable/filterable/sortable/paginated ledger of **all 2,454 sanitized threat entries**.
- [`evidence.json`](evidence.json) — Complete standalone sanitized JSON snapshot (`2,454` incident records + aggregated hourly/daily/vector/GeoIP statistics).
- [`README.md`](README.md) — This full sanitized post-incident documentation.
