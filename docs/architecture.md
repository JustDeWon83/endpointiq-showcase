# Architecture

EndpointIQ is a read-only web application. Pages are rendered on the server, and all data comes from one simulated fleet held in memory. There is no database, user login or connection to an outside system.

## System architecture

```mermaid
flowchart TB
    B["Visitor's browser"]
    subgraph Vercel
        E["HTTPS and firewall<br/>API rate limiting"]
        subgraph App["EndpointIQ application"]
            S["Security policy<br/>new for each page request"]
            W["Pages<br/>dashboard, inventory, compliance"]
            A["Read-only API"]
            V["Input validation"]
            L["Business logic<br/>scoring, recommendations, savings"]
            R["Data access layer"]
            M[("Simulated fleet<br/>8,500 endpoints")]
        end
    end
    B --> E
    E --> S --> W
    E --> A
    W --> V
    A --> V
    V --> R
    R --> M
    R --> L
```

## Components

| Component | Responsibility |
|---|---|
| **Pages** | Dashboard, inventory, endpoint detail, compliance, documentation and About the Architect |
| **Read-only API** | Returns filtered, sorted and paged endpoint records |
| **Input validation** | Checks filters, page sizes and assumptions against allowed values and ranges |
| **Business logic** | Calculates health, compliance scores, recommendations and modeled savings |
| **Data access layer** | The single route to fleet data for pages and the API |
| **Simulated fleet** | 8,500 generated endpoints, identical every time the application starts |

## Data flow

This is what happens when someone filters the dashboard to one platform:

```mermaid
sequenceDiagram
    participant B as Browser
    participant P as Dashboard page
    participant V as Validation
    participant D as Data access layer
    B->>P: Request with the platform in the address
    P->>V: Check the filter and assumptions
    V-->>P: Safe values
    P->>D: Ask for that platform's results
    D-->>P: Totals, scores and trend
    P-->>B: Finished page
```

The filter lives in the page address, so the same link reproduces the same view.

## Architectural decisions

| Decision | Why | Trade-off |
|---|---|---|
| **One data access layer** | Pages and the API always agree, and a database could be added behind it | An extra layer for a small application |
| **Filters and assumptions in the address** | Views can be shared and bookmarked, and filter forms don't depend on JavaScript | Longer addresses |
| **Repeatable simulated data** | Tests can check exact figures, and no real data is needed | It can't show live change |
| **Pages rendered for every request** | Each page gets its own single-use script approval code, a stronger defense against injected scripts | Pages can't be served from a shared cache |
| **Rules instead of AI for recommendations** | Results are repeatable and can be explained | Less flexible than a model |
| **Read-only by design** | Visitors can't change anything, which limits risk | No remediation from the application |

## Consistency as a requirement

Automated tests confirm that the figures reconcile:

- platform totals add up to the fleet total;
- each failing-control count equals the matching inventory list;
- savings by platform add up to the headline figure;
- the last point on the trend equals the current score.

## Current limits

- The in-memory design suits a demonstration. A production version would need a database, user access controls and real integrations.
- In Firefox and WebKit, entering a new address just after clicking a link in the application can open the clicked page instead. This comes from the web framework and remains open.

[Back to the README](../README.md)
