# Repository Structure & 20 Microservices

Use a **monorepo** so CI/CD can run path-filtered builds while keeping Helm charts, security rules, and SRE runbooks together.

```text
black-bank/
├── .github/workflows/              # GitHub Actions (lint, Semgrep, unit tests)
├── jenkins/Jenkinsfile             # Local CI/CD (Docker build -> Trivy -> Helm deploy)
├── services/                       # 20 Microservices
│   ├── 01-api-gateway/             # Reverse proxy, rate limiting, JWT validation
│   ├── 02-auth-service/            # OAuth2/JWT, MFA/OTP, session revocation (Redis)
│   ├── 03-user-service/            # Customer profiles, KYC status, device fingerprints
│   ├── 04-account-service/         # Checking/savings accounts, freeze/unfreeze
│   ├── 05-transaction-service/     # Transfer orchestration, idempotency-key enforcement
│   ├── 06-ledger-service/          # Append-only double-entry bookkeeping (Postgres)
│   ├── 07-notification-service/    # Kafka consumer -> simulated Email/SMS/Push
│   ├── 08-card-service/            # Virtual/physical cards, PIN/CVV vault, freeze
│   ├── 09-loan-service/            # Loan origination, EMI schedule, interest
│   ├── 10-bill-pay-service/        # Utility/merchant payments, recurring bills
│   ├── 11-fraud-detection-service/ # Kafka stream: velocity checks, geo-anomaly
│   ├── 12-audit-service/           # Immutable audit sink (who, what, when, IP, device)
│   ├── 13-compliance-service/      # AML/KYC rules, transaction limits, SAR flags
│   ├── 14-statement-service/       # Async PDF/CSV monthly statement generator
│   ├── 15-currency-service/        # FX rates, multi-currency conversion
│   ├── 16-admin-service/           # Internal ops API (strict RBAC + mTLS)
│   ├── 17-reporting-service/       # Daily reconciliation & regulatory reports
│   ├── 18-webhook-service/         # Outbound partner webhooks with HMAC signatures
│   ├── 19-kyc-file-service/        # ID upload, magic-byte check, local MinIO/PV
│   └── 20-support-service/         # Dispute/ticket system linked to transaction IDs
├── deploy/
│   ├── helm/black-bank-umbrella/   # Umbrella chart for all 20 services
│   ├── k3s-infra/                  # Traefik/MetalLB, local-path-provisioner, SealedSecrets
│   └── databases/                  # Postgres, Redis, Kafka (KRaft) manifests
├── observability/                  # Prometheus, Grafana dashboards, Loki PII-redaction
├── security/                       # NetworkPolicies, Falco, Wazuh, ELK, Honeypots, Semgrep
├── red-team/                       # Recon, Burp/sqlmap/JWT exploits, chaos scripts
├── sre/                            # Runbooks, Postmortems, DR drills, k6 load tests
└── docs/                           # Architecture diagrams, STRIDE threat model, MITRE matrix
```
