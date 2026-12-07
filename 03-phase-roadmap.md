# 12-Week Roadmap & Phase Checklists

## Timeline Overview
- **Weeks 1–2:** Phase 1 — Core Banking (6 Services)
- **Weeks 3–4:** Phase 2 — Expand to 20 Services
- **Weeks 5–6:** Phase 3 — CI/CD, Observability & Security Hardening
- **Weeks 7–8:** Phase 4 — Red Team Operations
- **Weeks 9–10:** Phase 5 — Blue Team, SIEM & Deception
- **Weeks 11–12:** Phase 6 — SRE Drills, Load Testing & Postmortems

---

## Phase 1: Core Banking (6 Services)
- **Objective:** Prove financial correctness (idempotency, append-only ledger, zero-PII logs) on `k3s`.
- **Tools:** Docker, `k3s`, `kind`, Postgres, Redis, Helm, `kubectl`.
- **Deliverable:** Working 6-service core (`api-gateway`, `auth`, `user`, `account`, `transaction`, `ledger`).
- **Done-When:**
  - [ ] `k3s` healthy on 2nd laptop; `kubectl` works from main laptop.
  - [ ] Duplicate `Idempotency-Key` requests do not double-spend.
  - [ ] `ledger-service` DB role has `INSERT` + `SELECT` only.
  - [ ] Zero passwords, OTPs, or full card numbers in logs.

## Phase 2: Expand to 20 Services
- **Objective:** Add remaining 14 services decoupled via Kafka (KRaft).
- **Tools:** Apache Kafka (KRaft), Helm umbrella chart, Postgres, MinIO (local PV).
- **Deliverable:** All 20 services deployed via one `helm upgrade --install`.
- **Done-When:**
  - [ ] All 20 pods `Running` and passing `/healthz` + `/readyz`.
  - [ ] Kafka topics active (`transactions.created`, `fraud.alerts`, `audit.events`).
  - [ ] `fraud-detection-service` flags high-velocity transfers asynchronously.

## Phase 3: CI/CD + Monitoring + Security Hardening
- **Objective:** Automate build/scan/deploy and add full observability + baseline k8s hardening.
- **Tools:** Jenkins, GitHub Actions, Trivy, Semgrep, Prometheus, Grafana, Loki, SealedSecrets.
- **Deliverable:** Git push -> scan -> build -> Helm deploy to `k3s` with live dashboards.
- **Done-When:**
  - [ ] CI fails on Critical/High CVEs (Trivy) or SAST findings (Semgrep).
  - [ ] Grafana shows RED metrics + SLO burn-rate alerts.
  - [ ] Loki ingests logs with PII redaction active.
  - [ ] Pods run as non-root with resource limits.

## Phase 4: Red Team
- **Objective:** Recon and exploit Black Bank across app, API, CI/CD, and cluster layers.
- **Tools:** Nmap, GitLeaks, Burp Suite, `sqlmap`, Semgrep, Python race-condition scripts, `kubectl`.
- **Deliverable:** Red Team Attack Report with 6+ PoCs.
- **Done-When:**
  - [ ] GitLeaks scan completed on full git history.
  - [ ] Race condition / duplicate transfer tested.
  - [ ] JWT tampering and SQLi attempted.
  - [ ] Pod-kill executed mid-transfer.

## Phase 5: Blue Team
- **Objective:** Detect all Red Team attacks in real time, block lateral movement, and deploy traps.
- **Tools:** Falco, Wazuh, Sysmon/auditd, ELK SIEM, `NetworkPolicy`, Honeypots.
- **Deliverable:** ELK/Wazuh SIEM with MITRE ATT&CK alerts, NetworkPolicies, and honeypots.
- **Done-When:**
  - [ ] Default-deny `NetworkPolicy` enforced across namespaces.
  - [ ] Falco alerts on shell spawn in pod or sensitive file reads.
  - [ ] Wazuh + Sysmon/auditd capture host-level privilege escalation.
  - [ ] Honeypots (`/admin-legacy`, fake `.env`) trigger immediate alerts.

## Phase 6: SRE
- **Objective:** Prove resilience under load, recover from DB loss, and run Red vs Blue drills.
- **Tools:** `k6`, `pg_dump`/`pg_restore`, `etcd` snapshots, Helm rollback, Alertmanager.
- **Deliverable:** Runbooks, Postmortems, DR drill logs, Load test reports.
- **Done-When:**
  - [ ] `k6` sustains target TPS with zero ledger drift (`SUM(ledger) == balances`).
  - [ ] Postgres wiped and restored in < 15 minutes.
  - [ ] Auto-rollback triggered on bad canary/deployment.
  - [ ] 2+ Red vs Blue drills completed with blameless postmortems.
