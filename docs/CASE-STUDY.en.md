# Case study: public equipment life-cycle register

> Demonstration prototype with fictitious data. It is not in production.

## Problem
A piece of public equipment (borehole, solar streetlight, sports ground) breaks down. Who knows, who fixes it, with which part, and how is restored service proven?

## Users
| Role | Need |
|---|---|
| Resident | Report without an account, including by SMS |
| Municipality | Triage, assign, monitor indicators and spare parts |
| Technician | Work and record without a network |
| Regional agency | Compare municipalities and plan renewals |

## Architecture
```mermaid
flowchart LR
  H[Resident: QR or simulated SMS] --> API[Next.js API routes]
  C[Municipality and agency] --> UI[Web interface] --> API
  T[Technician] --> Q[(Local IndexedDB queue)] --> API
  API --> DB[(SQLite via Prisma)]
```

## Decisions and trade-offs
| Decision | Gain | Cost | For production |
|---|---|---|---|
| Single Next.js application (pages and API) | Easy to run and show | Scales as one block | Split the API for multiple clients |
| SQLite with Prisma | No server to install | No high availability | PostgreSQL, backups |
| QR code and account-free page | Immediate reporting | Abuse risk | Rate limiting, moderation |
| Local queue for technicians | Offline data entry | Conflicts not handled | Resolution rules, encryption |
| Simulated SMS gateway | Journey can be shown without a carrier | Nothing is really sent | Carrier gateway |
| Indicators as pure functions | Testable in isolation | Computed on demand | Pre-compute beyond a few thousand assets |

## Verification
24 unit tests on indicators and rules; 28 end-to-end runs (14 scenarios, desktop and mobile).

## Known limitations
See the in-app "Limites" page. Issues spotted on the screenshots, still to fix:
- the public page shows the equipment type under "maintained by";
- dashboard indicators do not match the values announced in the guide;
- the map shows only one visible marker.
