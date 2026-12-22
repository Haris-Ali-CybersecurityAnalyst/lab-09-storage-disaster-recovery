![Storage, Database and Disaster Recovery](assets/banner.png)

# Storage, Database and Disaster Recovery

![Status](https://img.shields.io/badge/status-planned-6e7781)

A planned lab that will build PostgreSQL on LVM, back it up, destroy it, and measure how much data and time the recovery really costs.

> [!IMPORTANT]
> **This lab has not started.** The repository holds the design and the acceptance tests. There are no results yet.

## Question

*If the database server is lost at 14:37, how much data is gone, and when are users working again?*

## Planned design

![Planned design](assets/planned-design.png)

## Targets

| Measure | Target | How it will be measured |
|---|---:|---|
| Recovery point (RPO) | 5 minutes | Newest row that survives, compared with the time of failure |
| Recovery time (RTO) | 30 minutes | From the failure to the first successful query |
| Restore success | 3 of 3 | Three restores, each to an empty server |

These are targets, not results.

## Planned tests

| # | Failure | Passes when |
|---|---|---|
| 1 | A table is dropped by mistake | Data returns to the minute before the drop |
| 2 | The server is destroyed | A new server is built from backups only |
| 3 | A backup file is damaged | Verification rejects it before a restore begins |
| 4 | The WAL volume fills | An alert fires first, and the volume grows online |
| 5 | Backups stop without an error | An alert reports the age of the last good backup |

The work plan is in [`docs/plan.md`](docs/plan.md).

## Related labs

- [Lab 06: Linux Fleet Management](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-06-linux-fleet-management) will provide the server baseline.
- [Lab 08: Observability](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-08-enterprise-observability) will alert on backup age and disk growth.

---

**Haris Ali** · [GitHub](https://github.com/Haris-Ali-CybersecurityAnalyst) · [LinkedIn](https://www.linkedin.com/in/harisali-infosec) · [All labs](https://github.com/Haris-Ali-CybersecurityAnalyst/cybersecurity-labs-portfolio)
