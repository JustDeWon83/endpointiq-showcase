# EndpointIQ

**Endpoint health, compliance and financial impact in one executive view.**

Created by **DeWon Farris**, Platform Architect · **[Open the live application](https://endpointiq.vercel.app)** · v0.4.2 · Launched December 8, 2026 · Updated December 18, 2026

![EndpointIQ executive dashboard showing fleet health, compliance scores and ranked recommendations for 8,500 simulated endpoints](screenshots/dashboard.png)

> EndpointIQ is an independent technology demonstration. All data and integrations are simulated, and it has no customer deployments. This repository contains documentation only; the application source is private.

## Executive overview

Large organizations often manage Macs, Windows PCs and Chromebooks with separate tools. Each tool reports on its own devices, so leaders struggle to get one answer to a simple question: how healthy is our fleet, and what should we fix first?

EndpointIQ shows what that answer could look like. It is designed as a vendor-neutral layer above endpoint management platforms, not a replacement for them. The demonstration runs on 8,500 simulated endpoints and lets a reader move from an executive metric to the exact devices behind it.

| | |
|---|---|
| **8,500** | simulated endpoints across macOS, Windows and ChromeOS |
| **392** | automated tests passing: 110 unit tests and 282 browser tests |
| **3** | browser engines tested: Chromium, Firefox and WebKit |
| **8 of 8** | public launch validation checks passed |

## Business problems addressed

| Problem | How EndpointIQ approaches it |
|---|---|
| **Fragmented visibility.** Each management tool sees only part of the fleet. | One view of health, patching and compliance across platforms |
| **Patch and update risk.** Uneven updates leave known vulnerabilities open. | A measured patch backlog, with a direct link to the affected devices |
| **Audit pressure.** Control evidence is gathered by hand, often late. | Device checks mapped to selected CIS and NIST items, scored against targets |
| **Unproven return on investment.** Tooling spend is hard to tie to outcomes. | A savings model with visible, adjustable assumptions |

## Key platform capabilities

- **Executive dashboard:** six headline metrics, platform filters, compliance targets and ranked recommendations.
- **Endpoint inventory:** search, filters, sorting and a detail page for every device.
- **Compliance view:** pass rates by control and platform, linked to the failing endpoints.
- **Explainable recommendations:** each one shows the rule that triggered it. They come from fixed rules, not AI.
- **Read-only API:** validated queries over the same simulated data.

| Inventory | Compliance | Endpoint detail |
|---|---|---|
| ![Endpoint inventory with search, filters and sortable columns](screenshots/inventory.png) | ![Compliance view with CIS scores, coverage and control results](screenshots/compliance.png) | ![Detail page for one simulated Windows endpoint](screenshots/endpoint-detail.png) |

The [product overview](docs/product-overview.md) separates what works today from what is simulated or only planned.

## Architecture overview

```mermaid
flowchart LR
    U["Visitor's browser"] -->|HTTPS| V["Vercel<br/>hosting and firewall"]
    V --> P["Pages<br/>rendered on the server"]
    V --> A["Read-only API"]
    P --> Q["Input validation"]
    A --> Q
    Q --> R["Data access layer"]
    R --> D[("8,500 simulated<br/>endpoints")]
    R -.->|planned| F["Database and<br/>management platforms"]
```

Pages and the API share one data access layer, so a number on the dashboard matches the list behind it. More in [Architecture](docs/architecture.md).

## Technology stack

| Area | Technology |
|---|---|
| Application | Next.js 16, React 19, TypeScript, Tailwind CSS, Recharts |
| Runtime | Node.js 24 LTS |
| Testing | Playwright, Vitest |
| Delivery | GitHub Actions, with browser tests in a Docker container |
| Hosting | Vercel |
| AI-assisted development | Claude Code |

## Engineering and security accomplishments

- **Upgraded the platform** to Next.js 16 and Node.js 24 while preserving features, data and security controls.
- **Cut known dependency vulnerabilities from 8 to 0.** The build fails if a new one appears in production dependencies.
- **Enforced a strict script policy.** Browser tests inject hostile markup and confirm that it is blocked.
- **Kept test retries off,** so an intermittent failure fails the build instead of being hidden.
- **Traced intermittent build failures to their cause.** Crash files from a test browser were briefly filling the build machine's disk. With them disabled, the lowest free space during tests rose from 0.06 GiB to over 9 GiB.

More in [Security](docs/security.md) and [Engineering and delivery](docs/engineering-delivery.md).

## Public launch validation

EndpointIQ v0.4.1 was checked on the live site as an anonymous visitor at launch on December 8, 2026.

| Check | Result |
|---|---|
| Anonymous access to all application pages | Pass |
| Live version is v0.4.1 | Pass |
| 8,500 simulated endpoints reported | Pass |
| Preview deployments remain protected | Pass |
| API rate limit returns HTTP 429 | Pass |
| API recovers after the limit | Pass |
| Pages stay available while the API is limited | Pass |
| HTTPS and security headers in place | Pass |

## About the Architect

![About the Architect page with DeWon Farris's portrait, career highlights and biography](screenshots/about.png)

**DeWon Farris** is the Platform Architect and creator of EndpointIQ, and an enterprise technology and engineering leader with over 18 years of experience. That work spans enterprise architecture, endpoint modernization, cybersecurity, automation and building engineering teams.

Selected career accomplishments, separate from EndpointIQ:

- Transformed a traditional Desktop Support team into an Endpoint Engineering function.
- Supported enterprise environments exceeding 6,000 managed Macs.
- Reduced vulnerability remediation meetings from three a week to one of about 15 minutes.

> "EndpointIQ represents my vision for unifying fragmented endpoint management ecosystems into a centralized platform for operational intelligence, security governance and executive decision-making."

EndpointIQ was built with AI coding assistance from Claude Code. Product vision, architecture decisions and acceptance remained with the architect. The portrait on the About page is AI-assisted, and the page says so. [Read the full profile](https://endpointiq.vercel.app/about).

## Release history

| Version | Date | Highlights |
|---|---|---|
| v0.4.2 Professional Branding Update | December 18, 2026 | Architect's portrait on About the Architect, with an AI-assisted disclosure. No feature, data, API or security changes |
| v0.4.1 Test Reliability Maintenance | December 7, 2026 | Browser-test and CI reliability. Public launch followed on December 8 |
| v0.4.0 Next.js 16 Platform Upgrade | December 3, 2026 | Next.js 16 and Node.js 24, with dependency vulnerabilities at zero |

## Documentation

- [Product overview](docs/product-overview.md): use cases, value, and what is real, simulated or planned
- [Architecture](docs/architecture.md): components, data flow and design decisions
- [Security](docs/security.md): protections, how they were tested and known limits
- [Engineering and delivery](docs/engineering-delivery.md): build pipeline, testing and release process

---

EndpointIQ is not affiliated with or endorsed by any vendor or organization named here. Trademarks belong to their owners. No employer, client or real-environment data is used.
