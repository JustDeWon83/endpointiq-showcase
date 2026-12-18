# Engineering and delivery

EndpointIQ is a demonstration, but it is tested and released with the discipline expected of an enterprise product.

## CI/CD architecture

```mermaid
flowchart LR
    C["Code change"] --> PR["Pull request"]
    PR --> V["Verify<br/>vulnerability check, types,<br/>unit tests, build"]
    PR --> E["Browser tests<br/>three engines, Docker container"]
    V --> D["Integration branch"]
    E --> D
    D --> P["Promotion pull request<br/>same checks again"]
    P --> M["Main branch"]
    M --> L["Vercel deploys<br/>to production"]
    M --> T["Checks on main,<br/>then version tag"]
```

- **GitHub Actions** runs both sets of checks on every push and pull request.
- **Docker** is used for browser testing. A fixed version of the official Playwright container gives each run the same browsers. The application itself is not deployed as a container.
- **One fixed Node.js version** is used for local development and the build pipeline.
- **Vercel** deploys automatically from the main branch.

## Automated testing strategy

v0.4.2 passes **392 automated tests**:

| Type | Count | Focus |
|---|---|---|
| Unit tests | 110 | Calculations, data consistency, input validation, security rules |
| Browser tests | 282 | 94 tests, each run in Chromium, Firefox and WebKit |

Browser tests run against the production build and cover:

- layouts on desktop, tablet and mobile, in light and dark themes;
- dashboard, inventory, compliance and navigation journeys;
- security headers, script blocking and API refusals.

Two rules keep the results trustworthy:

1. **No retries.** A test that fails once fails the build.
2. **Unexpected browser errors fail the test,** even if the page looks right. One well-understood WebKit message about cancelled background requests is tolerated under narrow conditions, and every occurrence is logged.

## Release governance

| Step | Practice |
|---|---|
| Change | Work is done on a branch and reviewed through a pull request |
| Integrate | Merged after the checks pass, then checked again |
| Approve | The architect explicitly approves promotion to production |
| Release | Version tag and release notes, including known limitations and rollback steps |
| Validate | The live site is checked after deployment |

v0.4.2, the Professional Branding Update on December 18, 2026, followed the same path. The architect approved screenshots in light mode, dark mode and on mobile before anything merged, and the live About page was checked after deployment.

These steps are followed as a process. The hosting plan for the private repository doesn't enforce them automatically.

Claude Code assisted with implementation, testing, investigation and documentation. The architect set the direction, scope and constraints, and approved the release.

## Example: finding the real cause

Browser tests occasionally failed because the build machine ran out of disk space. Rather than rerunning until they passed, the project added disk measurements to each run. They showed crash files from a test browser using up to 9.4 GiB for less than a minute.

Turning off those files fixed the problem without removing tests or relaxing limits. Every validation and release run after the fix passed on the first attempt. Why the test browser crashes is still unknown, and the release notes say so.

## Quality assurance and public launch validation

Before launch, the live site was compared with a local build of the same version. The text of six pages and all 8,500 endpoint records matched, and no unexpected browser errors appeared in the three engines.

After public access was enabled on December 8, 2026, eight checks were run on v0.4.1 as an anonymous visitor:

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

The rate limit was tested once, from one location. This was launch validation, not a load test.

[Back to the README](../README.md)
