# Hermes SOC Agent

A standard **Hermes Agent** (Nous Research) that connects to a **Wazuh** deployment, reads alerts, triages them, and **emails the owner** a summary.

**End state:** the agent runs on a schedule, pulls the latest Wazuh alerts, classifies each one by severity, writes a short triage digest, and emails it to you. You never have to watch the Wazuh dashboard.

- Hermes thinks: triage, summarise, email.
- Wazuh detects: rules, agents, alerts.
- No custom code is required — you supply the values shown in `<>` placeholders below.

---

## 1. Install a standard Hermes Agent

### 1.1 Prerequisites

- Linux (VM, VPS, or the Wazuh manager host), macOS, or WSL2.
- Network reachability to the Wazuh manager API (port 55000) and the Wazuh Indexer (port 9200).
- An LLM provider API key (OpenRouter, Anthropic, OpenAI, DeepSeek, …) or a Nous Portal subscription.

### 1.2 Install

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
source ~/.bashrc
hermes --version
```

### 1.3 Configure the model

```bash
hermes setup
hermes model
hermes doctor
hermes chat -q "Reply with the single word: ready"
```

Install layout: code in `~/.hermes/hermes-agent/`, launcher at `~/.local/bin/hermes`, user data in `~/.hermes/`. Docs: https://hermes-agent.nousresearch.com/docs

---

## 2. Give the agent Wazuh API access

Wazuh exposes two interfaces:

| Interface | Default address | What it serves |
|---|---|---|
| **Wazuh manager API** | `https://<wazuh-manager>:55000` | Agents, rules, syscheck, syscollector, cluster. JWT auth. |
| **Wazuh Indexer** (OpenSearch) | `https://<wazuh-indexer>:9200` | **Alert data** — index `wazuh-alerts-*`. HTTP Basic auth. |

The manager API does **not** serve alerts in Wazuh 4.x/5.x — alerts live in the Indexer (`wazuh-alerts-*`). Query both: manager for inventory/context, Indexer for the alerts.

Create a read-only API user,
```bash
TOKEN=$(curl -s -k -u wazuh:<BUILTIN_WAZUH_PASSWORD> -X POST "https://<WAZUH_MANAGER_HOST>:55000/security/user/authenticate?raw=true")
curl -s -k -X POST "https://<WAZUH_MANAGER_HOST>:55000/security/users?pretty=true" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"username":"hermes-agent","password":"<STRONG_PASSWORD>"}'
```

Store secrets in `~/.hermes/.env` (secrets NEVER go in config.yaml):

```bash
WAZUH_API_URL=https://<WAZUH_MANAGER_HOST>:55000
WAZUH_API_USER=hermes-agent
WAZUH_API_PASSWORD=<STRONG_PASSWORD>
WAZUH_INDEXER_URL=https://<WAZUH_INDEXER_HOST>:9200
WAZUH_INDEXER_USER=admin
WAZUH_INDEXER_PASSWORD=<INDEXER_PASSWORD>
```

Wazuh installs self-signed certs — either use `-k`/`verify=False` or copy the CA to `~/.hermes/wazuh-ca.pem` and use `--cacert`.

---

## 3. Query alerts for triage

Pull recent high-severity alerts from the Indexer:

```bash
curl -s -k -u "$WAZUH_INDEXER_USER:$WAZUH_INDEXER_PASSWORD" \
  "https://<WAZUH_INDEXER_HOST>:9200/wazuh-alerts-*/_search?pretty" \
  -H "Content-Type: application/json" \
  -d '{"size":50,"sort":[{"timestamp":{"order":"desc"}}],"query":{"bool":{"filter":[{"range":{"rule.level":{"gte":7}}},{"range":{"timestamp":{"gte":"now-1h"}}}]}}}'
```

`rule.level` is Wazuh severity 0-15. Triage loop each run: **Pull** (Indexer, since last run, level ≥ threshold) → **Dedupe** (by rule.id + agent.name) → **Classify** (severity buckets) → **Enrich** (manager API for rule/agent context) → **Summarise** (counts by severity, top rules, affected agents, one line each) → **Deliver** (email). Severity buckets: 0-3 Info, 4-6 Low, 7-11 Medium, 12-14 High, 15 Critical.

---

## 4. Email the triage summary

Hermes has a native email platform (IMAP + SMTP). Add to `~/.hermes/.env`:

```bash
EMAIL_ADDRESS=hermes-agent@example.com
EMAIL_PASSWORD=<APP_PASSWORD>
EMAIL_IMAP_HOST=imap.example.com
EMAIL_SMTP_HOST=smtp.example.com
EMAIL_ALLOWED_USERS=you@example.com
EMAIL_AUTHSERV_ID=mx.example.com
EMAIL_HOME_ADDRESS=you@example.com
```

Then `hermes gateway install` (runs the cron scheduler too). Include `MEDIA:/path/to/file` in a response to attach a file to the outgoing email. Docs: https://hermes-agent.nousresearch.com/docs/user-guide/messaging/email

---

## 5. Schedule the loop

Create a recurring cron job (via the dashboard, or the `cronjob` tool) with the triage prompt, a schedule (e.g. every 15 minutes), and Email as the delivery target:

```
Triage Wazuh alerts. Pull alerts from the Wazuh Indexer (wazuh-alerts-*) for the last
15 minutes with rule.level >= 7. Dedupe by rule.id + agent.name. Classify by severity.
Pull agent context for the top items from the Wazuh manager API. Write a concise digest:
counts by severity, top rules, affected agents, and one line of rationale per item.
Email the digest to the owner.
```

---

## 6. End state

The Hermes gateway runs as a background service; every N minutes the cron job fires the triage prompt; the agent authenticates to Wazuh, queries the Indexer, classifies/dedupes/summarises, and emails the digest. No dashboard watching, no custom integration code.

---

## 7. Placeholders to fill in

| Placeholder | What to put |
|---|---|
| `<WAZUH_MANAGER_HOST>` / `<WAZUH_INDEXER_HOST>` | Wazuh manager / Indexer hostnames or IPs |
| `<BUILTIN_WAZUH_PASSWORD>` | Password of the built-in `wazuh` API user |
| `<STRONG_PASSWORD>` / `<INDEXER_PASSWORD>` | Passwords for the agent user / Indexer |
| `hermes-agent@example.com` / `you@example.com` | Agent mailbox / your address |
| `imap.example.com` / `smtp.example.com` / `mx.example.com` | Your mail provider hosts + authserv-id |
| A real Wazuh alert JSON | Paste one in to shape the triage prompt |

---

## 8. References

- Hermes Agent docs — https://hermes-agent.nousresearch.com/docs
- Hermes Email platform — https://hermes-agent.nousresearch.com/docs/user-guide/messaging/email
- Wazuh API getting started — https://documentation.wazuh.com/current/user-manual/api/getting-started.html
- Wazuh RBAC — https://documentation.wazuh.com/current/user-manual/api/rbac/configuration.html
