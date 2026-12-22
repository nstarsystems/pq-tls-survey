# NorthStar Post-Quantum TLS Survey

A monthly, handshake-only measurement of post-quantum key exchange adoption across the Tranco top 100,000 domains, published by NorthStar Systems and Operations, LLC under CC BY 4.0.

| Release | Data | Notebook | SHA-256 |
|---|---|---|---|
| 2026-12 | [data/2026-12/pq-tls-survey-2026-12.csv](data/2026-12/pq-tls-survey-2026-12.csv) | [notebooks/pq-tls-survey-2026-12.ipynb](notebooks/pq-tls-survey-2026-12.ipynb) | `758926b3416657e3341fbaba915f5de8294d114031b0bca8f7a935263c24df50` |

Opt out or read the method: https://nstarsystems.com/research/pq-tls-survey/

Repository: https://github.com/nstarsystems/pq-tls-survey

---

## December 2026 release

> **Correction, 22 December 2026.** The first version of this card reported 64.5% (55,557 of 86,130). That count wrongly included 2,119 handshakes whose key exchange group could not be read (`indeterminate`). They are now left out of the denominator: 66.1% of 84,011. The popularity bands moved for the same reason (was 63.0 / 63.9 / 64.6%). Issuer figures and all data rows are unchanged.

What a modern browser gets from the Tranco top 100,000 domains: post-quantum or classical key exchange, TLS version, and the certificate algorithms behind it. One handshake per domain, measured 2026-12-21 02:06 to 02:46 UTC.

- Publisher: NorthStar Systems and Operations, LLC (nstarsystems.com)
- License: CC BY 4.0. Cite as: NorthStar, "Post-Quantum TLS Survey, December 2026", https://nstarsystems.com/research/pq-tls-survey/
- Method and opt-out: https://nstarsystems.com/research/pq-tls-survey/
- Domain sample: Tranco list LGNZ4 (https://tranco-list.eu/list/LGNZ4), top 100,000. The list itself is not redistributed here.

## Headline numbers

| Measure | Value |
|---|---|
| Domains in sample | 99,998 (2 of the top 100,000 were not measured this month) |
| Completed a readable TLS handshake | 84,011 (84.0%) |
| Post-quantum key exchange by default (X25519MLKEM768) | 55,557 (66.1% of readable handshakes) |
| TLS 1.3 with a classical group | 18,195 |
| TLS 1.2 only | 10,259 |
| Group not readable (`indeterminate`, not counted either way) | 2,119 |
| Leaf certificates with a post-quantum signature | 0 (all RSA or ECDSA) |

Post-quantum share was flat across popularity: 64.5% in the top 1,000, 65.1% in ranks 1,001 to 10,000, 66.3% in ranks 10,001 to 100,000. It tracks hosting more than popularity: 97.6% of sites with Google Trust Services certificates negotiated ML-KEM, against 32 to 36% for Sectigo and GlobalSign.

## Columns (`data/2026-12/pq-tls-survey-2026-12.csv`)

| Column | Meaning |
|---|---|
| `tranco_rank`, `domain` | Position and domain in Tranco list LGNZ4 |
| `host_probed` | `domain`, or `www.domain` when the bare domain did not answer |
| `ip` | Address that answered |
| `protocol` | Negotiated TLS version |
| `kex_group`, `kex_class` | Negotiated key exchange group; `pq_hybrid`, `pq_pure` or `classical` |
| `verdict` | `pq_default`, `classical_default`, `no_tls13`, `indeterminate`, `unreachable` |
| `cert_public_key_algorithm`, `cert_public_key_bits`, `cert_curve` | Leaf certificate key |
| `cert_signature_algorithm` | Leaf certificate signature algorithm |
| `cert_issuer_org` | Issuing CA organization |
| `cert_quantum_vulnerable` | True when the leaf key or signature is RSA, ECDSA or EdDSA |
| `cert_verify_ok` | Chain verified against the Debian CA bundle |
| `measured_at` | When the shard containing the row finished (UTC) |

## Method

OpenSSL 3.5.10 `s_client` with its default group offer (X25519MLKEM768 first, as in current browsers), SNI set, 8-second timeout, port 443. When the bare domain did not complete a handshake, one try on `www.<domain>`. No HTTP request, no group enumeration, no vulnerability test. Measured from Cloudflare Containers (one vantage point). Every domain on the list is measured the same way; only domains whose owners opted out are removed before measurement.

## Caveats

- `classical_default` includes servers that support ML-KEM but prefer a classical group: the survey reports what a browser gets, not every group a server accepts.
- `unreachable` mixes domains that serve no HTTPS on 443 (API, CDN and tracking hosts are common in top lists) with transient failures.
- 2,119 TLS 1.3 handshakes reported no readable group (OpenSSL printed `<NULL>`) and no certificate; they are `indeterminate`, not counted either way.
- One vantage point; results from other regions or networks can differ.
