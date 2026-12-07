# Black Bank — Project Overview & End-to-End Pattern

**Project Name:** Black Bank (Fake Bank Company)  
**Environment:** Dual-Laptop Local Lab (No Cloud / No AWS / No Terraform)  
- **Main Laptop:** Development, Git, Red Team tooling, `kind` (quick local tests only)
- **2nd Laptop (Local Server):** Ubuntu Server + `k3s` (Production Cluster), Jenkins, Databases, SIEM

---

## The 3 Roles (One Unified Project)
1. **Builder (Platform & Backend):** Build a 20-microservice banking system with strict financial invariants.
2. **Red Team (Attacker):** Recon, exploit, and run chaos/infrastructure attacks against Black Bank.
3. **Blue Team & SRE (Defender & Operator):** Detect attacks in real time, harden the cluster, run DR/load drills, and write blameless postmortems.

---

## Core Banking Rules (Non-Negotiable)
- **Idempotency:** Every transfer requires an `Idempotency-Key` header. Duplicate requests return the cached outcome—zero double-spend.
- **Append-Only Ledger:** `ledger-service` only performs `INSERT`s. Account balance = `SUM(ledger_entries)`.
- **Immutable Audit Trail:** Every money movement logs `who`, `what`, `when`, `IP`, `device`, and `trace_id`.
- **Zero-PII Logging:** Passwords, OTPs, CVVs, and full card numbers are never written to logs (masked before stdout/Loki/ELK).

---

## End-to-End Pattern (How Everything Connects)

```text
[1. CODE & CI/CD]
  Main Laptop (Git Push)
    -> GitHub Actions (Lint, Unit Tests, Semgrep SAST)
    -> Jenkins on 2nd Laptop (Docker Build -> Trivy Scan -> Helm Deploy to k3s)

[2. TRAFFIC & BANKING FLOW]
  Client -> api-gateway (Rate Limit + JWT Check)
    -> transaction-service (Idempotency Check in Redis)
    -> ledger-service (Append-only INSERT in Postgres)
    -> Kafka (transactions.created)
       |-> fraud-detection-service (Velocity/Geo scoring)
       |-> notification-service (Alerts)
       |-> audit-service (Immutable who/what/when/IP/device)

[3. OBSERVABILITY & SECURITY]
  Pods & Host -> Prometheus (Metrics/SLOs) + Loki (PII-Redacted Logs) -> Grafana
  Pods (eBPF) -> Falco -> ELK SIEM
  Ubuntu Host -> Wazuh + Sysmon/auditd -> ELK SIEM
  Deception   -> Honeypots (/admin-legacy, fake .env) -> High-Severity Alert

[4. RED TEAM -> BLUE TEAM -> SRE LOOP]
  Red Team (Burp, sqlmap, GitLeaks, Pod Kill)
    -> Blue Team Detects (Falco/Wazuh/ELK + MITRE ATT&CK)
    -> SRE Responds (Runbook -> Auto-Rollback / Fix -> k6 Load Test -> Postmortem)
```
