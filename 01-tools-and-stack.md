# Tools & Tech Stack

All tools run locally on the **Main Laptop** or **2nd Laptop (Ubuntu Server + k3s)**. Zero cloud services.

| Category | Tools | Purpose |
| :--- | :--- | :--- |
| **Container & Orchestration** | Docker, `k3s`, `kind`, Helm | `k3s` on 2nd laptop for prod; `kind` for quick local tests; Helm umbrella chart for 20 services. |
| **Data & Messaging** | PostgreSQL, Redis, Apache Kafka (KRaft) | Postgres for ACID/ledger; Redis for idempotency & sessions; Kafka (no Zookeeper) for async events. |
| **CI/CD & Supply Chain** | Jenkins, GitHub Actions, Trivy, Semgrep | GitHub Actions for PR checks; Jenkins on 2nd laptop for image build, Trivy CVE scan, and Helm deploy. |
| **Observability** | Prometheus, Grafana, Loki, Alertmanager | RED/USE metrics, SLO burn-rate alerts, and PII-redacted log aggregation. |
| **Red Team (Offense)** | Nmap, Amass-style enum, GitLeaks, Burp Suite, `sqlmap`, `kubectl` | Recon, secret scanning, API/JWT/SQLi exploits, race-condition scripts, pod-kill chaos. |
| **Blue Team (Defense/SIEM)** | Falco, Wazuh, Sysmon/auditd, ELK Stack, k8s `NetworkPolicy`, Honeypots | Runtime eBPF detection, host IDS, centralized SIEM, zero-trust networking, deception traps. |
| **SRE & Resilience** | `k6` (or Locust), `pg_dump`/`pg_restore`, `etcd` snapshots | Load testing (1,000+ TPS), backup/restore DR drills, auto-rollback, runbooks & postmortems. |
