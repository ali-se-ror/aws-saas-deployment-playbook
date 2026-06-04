# aws-saas-deployment-playbook

> The production AWS deployment playbook I use for SaaS — EC2, RDS, Redis, Sidekiq, Nginx, SSL, CloudFront, S3, monitoring, backups, DR, and cost control.

![AWS](https://img.shields.io/badge/AWS-Production-FF9900?logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-RDS-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-ElastiCache-DC382D?logo=redis&logoColor=white)
![Status: Active](https://img.shields.io/badge/Status-Active-success)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

---

## Why this repository exists

Most "AWS guide" content stops at "launch an EC2 and SSH in." That gets you a side project, not a SaaS that handles a billing webhook at 3am while you sleep.

This is the deployment playbook I actually follow when standing up new production environments for SaaS products. It is what I had to learn the hard way across [Riax AI](https://joinriax.ai), [Qore Portal DBE](https://dbe.qoreportal.com/), and the marketplace platforms I have operated.

Opinions are calibrated for **early-stage to growth-stage SaaS** (1k–500k MAU). For hyperscale, your AWS solutions architect should be in the room.

---

## Table of contents

1. [Reference architecture](#reference-architecture)
2. [Folder structure](#folder-structure)
3. [Account & network setup](#account--network-setup)
4. [EC2 application tier](#ec2-application-tier)
5. [Nginx & SSL](#nginx--ssl)
6. [RDS PostgreSQL](#rds-postgresql)
7. [ElastiCache Redis](#elasticache-redis)
8. [Sidekiq workers](#sidekiq-workers)
9. [S3 & CloudFront](#s3--cloudfront)
10. [Monitoring & alerting](#monitoring--alerting)
11. [Backups & disaster recovery](#backups--disaster-recovery)
12. [Security hardening](#security-hardening)
13. [Cost optimization](#cost-optimization)
14. [CI/CD pipelines](#cicd-pipelines)
15. [Future enhancements](#future-enhancements)
16. [Contributing](#contributing)
17. [License](#license)

---

## Reference architecture

```mermaid
flowchart TB
  Internet((Internet))
  Internet --> R53[Route 53]
  R53 --> CF[CloudFront]
  CF --> WAF[AWS WAF]
  WAF --> ALB[Application Load Balancer]

  subgraph VPC["VPC 10.0.0.0/16"]
    subgraph AZ1["AZ us-east-1a"]
      direction TB
      subgraph PubA["Public Subnet"]
        ALB
        NATA[NAT GW]
      end
      subgraph AppA["Private App"]
        WebA[EC2 Web]
        WrkA[EC2 Worker]
      end
      subgraph DataA["Private Data"]
        RDSA[(RDS Primary)]
        ECA[(Redis Primary)]
      end
    end
    subgraph AZ2["AZ us-east-1b"]
      direction TB
      subgraph PubB["Public Subnet"]
        NATB[NAT GW]
      end
      subgraph AppB["Private App"]
        WebB[EC2 Web]
        WrkB[EC2 Worker]
      end
      subgraph DataB["Private Data"]
        RDSB[(RDS Standby)]
        ECB[(Redis Replica)]
      end
    end
  end

  ALB --> WebA & WebB
  WebA & WebB --> RDSA
  WebA & WebB --> ECA
  WrkA & WrkB --> RDSA
  WrkA & WrkB --> ECA
  WebA & WebB --> S3
  S3 --> CF
```

**Sizing baseline** (1k–10k MAU, ~50 RPS sustained):

| Component | Size | Notes |
|---|---|---|
| Web EC2 | 2× `t3.large` | ASG min 2 max 6 |
| Worker EC2 | 2× `t3.medium` | One per Sidekiq process group |
| RDS | `db.t3.medium` Multi-AZ | 100 GB gp3, scale to `db.m6g.large` at ~1k MAU |
| Redis | `cache.t3.micro` cluster mode disabled | Upgrade to `cache.m6g.large` when cache hit ratio dips |
| ALB | 1 | $20/month |
| NAT | 2 (one per AZ) | $65/month — biggest fixed cost |

---

## Folder structure

```
.
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── docs/
│   ├── 01-account-setup.md
│   ├── 02-network.md
│   ├── 03-ec2.md
│   ├── 04-nginx-ssl.md
│   ├── 05-rds.md
│   ├── 06-redis.md
│   ├── 07-sidekiq.md
│   ├── 08-s3-cloudfront.md
│   ├── 09-monitoring.md
│   ├── 10-backups-dr.md
│   ├── 11-security.md
│   ├── 12-cost.md
│   └── 13-ci-cd.md
├── diagrams/
│   ├── reference-architecture.mmd
│   ├── deploy-pipeline.mmd
│   └── dr-failover.mmd
└── examples/
    ├── nginx.conf
    ├── puma.rb
    ├── sidekiq.service
    ├── cloudwatch-alarms.tf
    └── github-actions-deploy.yml
```

---

## Account & network setup

### Account layout (AWS Organizations)

```mermaid
flowchart LR
  Root[Org Root] --> Prod[prod account]
  Root --> Stg[staging account]
  Root --> Dev[dev / sandbox account]
  Root --> Sec[security / log archive]
  Root --> Bill[billing / shared services]
```

**Separate accounts for prod and non-prod.** This is non-negotiable. A misconfigured IAM policy in dev cannot reach prod. Cost allocation is clean. Disaster blast radius is bounded.

### VPC layout

- **CIDR**: `10.0.0.0/16` for prod, `10.1.0.0/16` for staging.
- **3 subnet tiers** per AZ: public (ALB, NAT), private-app (EC2), private-data (RDS, Redis).
- **2 AZs minimum.** Multi-AZ RDS is meaningless if your app tier is in one AZ.
- **VPC Flow Logs to S3.** Cheap, invaluable for incident forensics.
- **PrivateLink / VPC endpoints** for S3 and SSM. Saves NAT bandwidth costs.

---

## EC2 application tier

### AMI strategy

- **Build a golden AMI per release** via Packer. Boot time on autoscale drops from ~5 minutes to ~45 seconds.
- AMI bakes: OS patches, Ruby, Node, system gems, monitoring agents, log shippers.
- App code ships via deploy (Capistrano, Mina, or container pull) — **not baked into AMI** to avoid full rebuild on every code change.

### Auto Scaling Group

```hcl
resource "aws_autoscaling_group" "web" {
  name                = "web-prod"
  min_size            = 2
  max_size            = 8
  desired_capacity    = 2
  vpc_zone_identifier = var.private_app_subnets
  target_group_arns   = [aws_lb_target_group.web.arn]
  health_check_type   = "ELB"
  health_check_grace_period = 120

  launch_template {
    id      = aws_launch_template.web.id
    version = "$Latest"
  }

  instance_refresh {
    strategy = "Rolling"
    preferences { min_healthy_percentage = 90 }
  }
}
```

**Scaling policy** is request-count-per-target, not CPU. CPU spikes lag user impact; queue depth and request rate are leading indicators.

### Puma configuration

```ruby
# config/puma.rb
workers Integer(ENV.fetch("WEB_CONCURRENCY", 2))
threads_count = Integer(ENV.fetch("RAILS_MAX_THREADS", 5))
threads threads_count, threads_count

preload_app!
rackup      DefaultRackup
port        ENV.fetch("PORT", 3000)
environment ENV.fetch("RAILS_ENV", "production")

on_worker_boot do
  ActiveRecord::Base.establish_connection
end
```

- **Workers = vCPUs** as a starting point.
- **Threads = 5** for a Rails app — beyond that, GIL contention dominates.
- **Preload + on_worker_boot** for copy-on-write memory savings.

---

## Nginx & SSL

Even with ALB terminating TLS, I run **Nginx in front of Puma** for:

- HTTP/2 to the upstream
- Static asset serving (`X-Accel-Redirect` for large file downloads)
- Request body buffering (Puma handles fewer slow clients)
- Per-route rate limiting that the ALB cannot do

### Example nginx.conf

```nginx
upstream puma {
  server unix:///var/www/app/shared/tmp/sockets/puma.sock fail_timeout=0;
}

server {
  listen 80 default_server;
  server_name _;

  root /var/www/app/current/public;
  access_log /var/log/nginx/app.access.log;
  error_log  /var/log/nginx/app.error.log;

  client_max_body_size 50M;
  keepalive_timeout 65;

  location ^~ /assets/ {
    gzip_static on;
    expires max;
    add_header Cache-Control public;
  }

  location / {
    try_files $uri @app;
  }

  location @app {
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $http_x_forwarded_proto;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    proxy_pass http://puma;
  }
}
```

### SSL / TLS

- **ACM certificate on the ALB**, renewed automatically.
- **TLS 1.2 minimum**, with `ELBSecurityPolicy-TLS13-1-2-2021-06`.
- **HSTS** with preload, set via Rails.
- **Public domains have CAA records** scoped to Amazon CAs.

---

## RDS PostgreSQL

```mermaid
flowchart LR
  App[App tier] --> Primary[(RDS Primary<br/>Multi-AZ)]
  Primary -.synchronous.-> Standby[(Standby AZ2)]
  Primary -.async.-> Replica[(Read Replica)]
  App -->|read-only routes| Replica
  Primary -->|snapshots| S3
  Primary -->|PITR| S3
```

### Setup baseline

- **Multi-AZ.** Not optional in production.
- **gp3 storage** with provisioned IOPS for predictable performance.
- **Automated backups: 30 days** retention (the maximum), plus daily manual snapshots copied to a second region for DR.
- **PITR enabled.** Worth every penny the one time you need it.
- **`rds.force_ssl = 1`.** Reject unencrypted connections at the parameter group level.
- **Enhanced Monitoring + Performance Insights enabled.** Cheap, and the only way to debug slow queries in prod without SSH.

### Parameter group highlights

```
shared_buffers          = 25% of RAM
work_mem                = 16MB
maintenance_work_mem    = 256MB
effective_cache_size    = 50% of RAM
log_min_duration_statement = 500ms
log_lock_waits          = on
log_temp_files          = 0
```

### Connection management

I always put **PgBouncer** between the app tier and RDS once connection count goes past ~200. Rails connection pool × Puma workers × instances exceeds RDS limits faster than you expect.

---

## ElastiCache Redis

- **Single Redis cluster** for cache, sessions, and Sidekiq early on. Split into separate clusters when contention or memory pressure forces it.
- **`maxmemory-policy allkeys-lru`** for cache nodes.
- **`noeviction`** for the Sidekiq node — losing a job because Redis evicted it is the worst kind of bug.
- **AUTH token** + **encryption in transit**. ElastiCache makes this checkbox-easy and there is no reason to skip it.
- **Multi-AZ with automatic failover** in production.

---

## Sidekiq workers

```mermaid
flowchart LR
  subgraph WorkerHost1["Worker EC2 #1"]
    SK1[Sidekiq critical]
    SK2[Sidekiq default]
  end
  subgraph WorkerHost2["Worker EC2 #2"]
    SK3[Sidekiq ai]
    SK4[Sidekiq mailers]
  end
  SK1 & SK2 & SK3 & SK4 --> Redis[(Redis)]
  SK1 & SK2 & SK3 & SK4 --> RDS[(Postgres)]
```

### systemd unit

```ini
# /etc/systemd/system/sidekiq-default.service
[Unit]
Description=sidekiq default
Wants=network.target
After=syslog.target network.target

[Service]
Type=simple
User=deploy
WorkingDirectory=/var/www/app/current
ExecStart=/var/www/app/current/bin/bundle exec sidekiq -C config/sidekiq.yml -q default -q mailers
Restart=always
RestartSec=5
KillSignal=SIGTERM
TimeoutStopSec=30
StandardOutput=append:/var/log/sidekiq/default.log
StandardError=append:/var/log/sidekiq/default.log

Environment=RAILS_ENV=production
Environment=DD_SERVICE=sidekiq
EnvironmentFile=/etc/app/env

[Install]
WantedBy=multi-user.target
```

- **`KillSignal=SIGTERM` + `TimeoutStopSec=30`** lets Sidekiq finish current jobs gracefully on deploy.
- **One systemd unit per logical queue group.** Restarting one queue does not interrupt others.
- **Sidekiq metrics** scraped to CloudWatch via custom metrics or DataDog.

---

## S3 & CloudFront

```mermaid
flowchart LR
  User --> CF[CloudFront]
  CF -->|origin| S3pub[(S3 - public assets)]
  CF -->|signed URL| S3priv[(S3 - private uploads)]
  App --> S3priv
  App --> S3pub
```

### S3 bucket layout

- `app-assets-prod` — public, behind CloudFront, versioned, immutable filenames.
- `app-uploads-prod` — private, served via signed URLs only, encryption SSE-S3 (or SSE-KMS for sensitive).
- `app-backups-prod` — private, object lock for compliance retention.
- `app-logs-prod` — VPC flow logs, ALB logs, CloudFront logs, with lifecycle rules to Glacier after 30 days.

### CloudFront

- **Origin Access Control (OAC)**, not legacy OAI.
- **Cache policies tuned per path.** Static assets: 1 year. JSON APIs (where cacheable): 60s with `s-maxage`. HTML: do not cache.
- **CloudFront Functions** for path normalization and basic A/B header injection.
- **CloudFront Logs to S3** for traffic analysis.

---

## Monitoring & alerting

```mermaid
flowchart LR
  EC2[EC2] --> CW[CloudWatch]
  RDS --> CW
  Redis --> CW
  ALB --> CW
  CF --> CW

  App[App logs] --> CW
  App --> Sentry
  App --> DD[DataDog]

  CW --> Alarms[CW Alarms]
  Alarms --> SNS[SNS]
  SNS --> PD[PagerDuty]
  SNS --> Slack
```

### The alarms I always set

| Metric | Threshold | Severity |
|---|---|---|
| ALB 5xx rate | > 1% over 5 min | P1 |
| ALB target response time p95 | > 2s over 5 min | P2 |
| RDS CPU | > 80% sustained 10 min | P2 |
| RDS free storage | < 20% | P1 |
| RDS replication lag | > 30s | P2 |
| Redis CPU | > 80% sustained 10 min | P2 |
| Redis evictions | > 0 per minute | P2 (cache) / P1 (sidekiq) |
| Sidekiq queue depth (per queue) | > N for > 5 min | P2 |
| Sidekiq dead set growth | > 0 over 10 min | P2 |
| Disk space (worker EC2) | < 15% | P2 |
| Certificate expiry | < 30 days | P3 |
| Stripe webhook failure | any | P1 |

### Logs

- **Application logs → CloudWatch Logs**, with metric filters for ERROR-level events.
- **Structured JSON logs** (Lograge). Querying free-form text logs at scale is suffering.
- **Sentry for exceptions** with release tagging — Sentry tells you which deploy broke things, not just which file.
- **DataDog APM** when budget allows. CloudWatch alone is fine to start.

---

## Backups & disaster recovery

### RPO / RTO targets

| Tier | RPO | RTO | Method |
|---|---|---|---|
| Customer data (RDS) | 5 min | 60 min | PITR + cross-region snapshot copy |
| User uploads (S3) | 0 (versioning) | minutes | Cross-region replication |
| Configuration (Terraform state) | 0 | 30 min | Versioned S3 + DynamoDB lock |
| Application code | 0 | 15 min | Git + container registry |

### DR drill cadence

- **Monthly**: restore latest RDS snapshot to a sandbox, verify schema and row counts.
- **Quarterly**: full failover drill to DR region. Application boots, runs smoke tests, traffic-shifts back.
- **Annually**: tabletop incident, all hands, with timing measured. Findings file Jira tickets.

Untested backups are not backups.

---

## Security hardening

A short checklist; full version in `docs/11-security.md`.

- **IAM**: no long-lived access keys for humans. SSO + assume-role only. Application instances use IAM Roles.
- **Secrets**: AWS Secrets Manager or SSM Parameter Store (SecureString). Rotate quarterly minimum.
- **Networking**: Security Groups deny by default. No EC2 has an inbound port 22 from `0.0.0.0/0`. SSM Session Manager replaces SSH.
- **Encryption**: at rest on RDS, Redis, S3, EBS. In transit everywhere (TLS 1.2+).
- **WAF**: AWS Managed Rules (Core, Known Bad Inputs, SQLi). Custom rate limit rule on `/login`, `/signup`, `/password`.
- **GuardDuty + Security Hub + Inspector** enabled. Findings route to a Slack channel.
- **CloudTrail** to a write-once S3 bucket in the log-archive account.
- **MFA enforced** on all IAM users and root account.
- **Root account** locked, MFA token in a safe, used only for billing changes.

---

## Cost optimization

The cost levers that have moved real money, in priority order:

1. **Right-size before you scale.** Most EC2 fleets I inherit are 30-50% over-provisioned.
2. **Compute Savings Plans** on baseline load. 1-year, no upfront — 30% savings with near-zero commitment risk.
3. **Reserved capacity for RDS** once you know your sizing. 40%+ savings on the biggest line item.
4. **NAT Gateway bandwidth**: VPC endpoints for S3 and DynamoDB, then bulk traffic through a NAT instance during scale-up phase.
5. **CloudFront in place of ALB egress** for any cacheable response.
6. **S3 lifecycle rules** moving old logs and backups to Glacier.
7. **Spot for non-critical workers** (batch jobs, ML training, dev environments).
8. **Stop dev/staging at night** via Lambda + EventBridge.
9. **CloudWatch logs retention**: default is "never expire" which is a slow-burn cost. Set it.
10. **Tag everything.** Cost Explorer is only useful if `Environment`, `Service`, `CostCenter` tags are present and enforced.

---

## CI/CD pipelines

```mermaid
flowchart LR
  PR[PR] --> CI[GitHub Actions]
  CI --> Lint
  CI --> Test
  CI --> Sec[Brakeman + bundler-audit]
  CI --> Build[Build AMI / Container]
  Build --> StageDeploy[Deploy staging]
  StageDeploy --> Smoke[Smoke tests]
  Smoke --> Approve{Manual approval}
  Approve -->|approved| ProdDeploy[Deploy prod]
  ProdDeploy --> Canary[Canary 10%]
  Canary --> Health[Health checks]
  Health -->|ok| Full[Full rollout]
  Health -->|fail| Rollback
```

**Pipeline rules:**

- **Trunk-based.** `main` is always shippable.
- **Every PR runs the full test suite.** Flaky tests are quarantined within 48 hours or deleted.
- **Staging deploys on merge.** No "click deploy to staging" button.
- **Production deploys are gated on a human click**, except for hotfixes which follow a documented expedited path.
- **Canary deploys for high-risk changes.** Traffic shifts 10% → 50% → 100% with auto-rollback on error budget burn.
- **Database migrations run before app deploy**, and must be backwards-compatible with the previous app version (zero-downtime invariant).
- **Rollback is one button.** Tested monthly.

---

## Future enhancements

- Reference Terraform module for the full stack
- Worked example of cross-region active-passive DR with Aurora Global
- ECS Fargate variant of the playbook for teams ready to move off EC2 management
- EKS variant for platform teams with K8s expertise
- Detailed cost case study (real numbers, sanitized)
- FedRAMP / SOC2 control mapping

---

## Contributing

Issues and PRs welcome. If you operate AWS infrastructure for SaaS and have lessons that contradict these patterns, file an issue — every product has different constraints and the right answer is contextual.

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT — see [LICENSE](LICENSE).

---

## Author

Built and operated by an engineer who has run production AWS infrastructure for SaaS across AI, marketplaces, and e-commerce.
