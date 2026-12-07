# SRE Drills, Portfolio Standout Tips & Posting Plan

## 10 Suggestions to Stand Out
1. **Ledger Reconciliation Script:** Prove `SUM(ledger_entries) == SUM(account_balances)` after every load test/chaos drill.
2. **Real SLOs & Error Budgets:** Track *99.95% Transfer Success* and *p99 < 250ms* with burn-rate alerts.
3. **STRIDE Threat Model:** Document threats in `docs/architecture/threat-model.md` before attacking.
4. **MITRE ATT&CK Matrix:** Map every Falco/Wazuh/ELK rule to a MITRE technique ID.
5. **Hardware Tuning Docs:** Show how you tuned `k3s`, Postgres, and Kafka to fit on a single 2nd laptop.
6. **Blameless Postmortems:** Write 2–3 real postmortems with timelines, 5-Whys, and action items.
7. **Recorded DR Drills:** Capture terminal logs of wiping Postgres and restoring in < 15 minutes.
8. **Zero-PII Proof:** Screenshot Loki/ELK showing `[REDACTED]` for PAN/OTP/passwords.
9. **Clean Diagrams:** Use Mermaid/Excalidraw in `README.md` for topology and Red/Blue/SRE loops.
10. **Lean Services:** Keep services lightweight (Go or FastAPI) so 80% of effort goes to Platform/Security/SRE.

---

## Common Risks & How to Avoid Them
- **RAM Exhaustion on 2nd Laptop:** Use Kafka KRaft (no Zookeeper), tune ES heap (`-Xms1g -Xmx1g`), set pod `resources.limits`.
- **Burnout on 20 Services:** Build the 6 core services deeply; keep the other 14 lean (100–200 lines each).
- **Alert Fatigue:** Tune Falco/Wazuh rules early; whitelist `kube-system` noise.
- **Missing Evidence:** Save Grafana screenshots, `k6` outputs, and postmortems at the end of every phase.

---

## LinkedIn Weekly Posting Plan (3 Days / Week)

| Week | Tue (Build) | Thu (Red vs Blue) | Sat (SRE / Lessons) |
| :--- | :--- | :--- | :--- |
| **1** | Why I'm building a 20-service bank on a 2nd laptop (`k3s`). | Append-only ledger & idempotency keys. | Tuning 20 services + Kafka on local hardware. |
| **2** | Local CI/CD with Jenkins, Trivy & Helm. | **Red:** Exploiting a race condition in my own API. | **Blue:** Catching container shells with Falco + Wazuh. |
| **3** | Zero-trust `NetworkPolicies` for banking. | Honeypots (`/admin-legacy` + canary `.env`). | **Chaos:** Killing `transaction-service` mid-transfer. |
| **4** | Prometheus SLOs + PII-redacted Loki logs. | Mapping my SIEM to **MITRE ATT&CK**. | **DR Drill:** Wiping & restoring Postgres in <15 mins. |
