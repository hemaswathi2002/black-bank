# Red vs Blue Playbook (6 Scenarios)

| # | Scenario | Attack Steps (Red Team) | Expected Detection (Blue Team) | SRE / Engineering Fix |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Double-Spend Race Condition** | Send 20 concurrent `POST /transfers` requests with identical payload via Burp/Python. | Spike in 409/429s; `fraud-detection-service` velocity alert; `audit-service` identical timestamps. | Redis `SETNX` on `Idempotency-Key` + DB unique constraint `(account_id, idempotency_key)`. |
| **2** | **JWT Tampering** | Modify JWT `role` to `admin` or set `alg: none`, replay against `/admin/users`. | `api-gateway` & `auth-service` signature-failure logs; ELK correlates repeated 401/403s. | Reject `alg: none`, enforce RS256/EdDSA, validate `aud`/`iss`/`exp`, rate-limit IP. |
| **3** | **Pod Kill Mid-Transfer** | Start transfer and immediately `kubectl delete pod transaction-service-xxx --force`. | Prometheus pod-restart alert; reconciliation job flags orphan pending tx. | Outbox pattern + Kafka transactions; atomic ledger commit; reconciliation cron. |
| **4** | **CI/CD Poisoning** | Commit malicious `Jenkinsfile` step to exfiltrate DB creds during build. | GitLeaks/Semgrep flags suspicious curl; Falco alerts on outbound call from build pod. | Pin action SHAs, restrict Jenkins egress via NetworkPolicy, require PR reviews. |
| **5** | **Container Escape / Shell** | Exploit command injection to spawn `/bin/sh` and read `/etc/shadow` or SA token. | **Falco** fires `Terminal shell in container`; **Wazuh** logs host process tree. | `automountServiceAccountToken: false`, `readOnlyRootFilesystem: true`, drop `ALL` capabilities. |
| **6** | **Honeypot Tripwire** | Attacker hits `/admin-legacy` or uses canary API key from fake `.env`. | **100% High-Confidence Alert** in ELK/Wazuh—zero false positives. | Auto-block IP at `api-gateway`/Traefik and trigger Incident Response runbook. |
