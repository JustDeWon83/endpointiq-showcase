# Product overview

EndpointIQ is a demonstration of a governance layer that sits above endpoint management platforms. It is written for leaders who need to understand fleet risk, and for the teams who act on it.

## Enterprise use cases

These are the situations EndpointIQ is designed for. They are illustrated with simulated data and do not describe customer deployments.

| Who | Question | What the demonstration shows |
|---|---|---|
| Technology executive | How healthy is our fleet, and what comes first? | Headline metrics and recommendations ranked by severity |
| Security leader | Where are our biggest endpoint gaps? | Devices missing encryption, endpoint detection or current patches |
| Compliance lead | Which controls miss their target, and on which platforms? | Pass rates by control and platform, linked to failing devices |
| Endpoint engineering | Which devices need attention? | A searchable inventory with a detail page per device |
| Finance partner | What might better patching be worth? | A savings model with assumptions anyone can change |

## Business value

A platform like this is intended to:

- **Shorten the path from question to action,** because every headline number leads to the devices behind it.
- **Create one set of figures** that executives, security and engineering can all use.
- **Make priorities explainable,** because each recommendation shows its rule.
- **Keep financial claims honest,** because assumptions are visible and results are labeled as modeled.

These benefits are design goals. They have not been measured in a real organization.

## Demonstrated today

| Capability | What you can try |
|---|---|
| [Executive dashboard](https://endpointiq.vercel.app) | Filter by platform, set compliance targets, adjust savings assumptions |
| [Inventory](https://endpointiq.vercel.app/inventory) | Search, filter, sort and open any of the 8,500 simulated endpoints |
| [Compliance](https://endpointiq.vercel.app/compliance) | Compare controls and platforms, then open the failing devices |
| Recommendations | Read the rule behind each one and follow it to the affected devices |
| Shareable views | Copy the address to share the same filters and assumptions |
| Light and dark themes | Use it on desktop, tablet or mobile |

## Working software, simulated inputs

The screens, calculations and API work. Several inputs are not real, and the application labels them:

| Area | Status |
|---|---|
| Devices, users and 12-month trends | **Simulated.** Generated for the demonstration |
| Jamf Pro, Microsoft Intune, Kaseya and Google Workspace | **Simulated.** Shown as source labels; nothing connects to them |
| Recommendations | **Rules-based.** Fixed thresholds, not AI |
| Savings | **Modeled.** No realized savings are measured |
| Compliance | **Illustrative.** Six device checks mapped to 3 of 153 CIS Controls v8 safeguards and 3 of 108 NIST CSF v1.1 subcategories. Not an assessment or certification |

## Potential future capabilities

None of these exist today, and there is no committed schedule.

- Live connections to endpoint management platforms
- A persistent database
- Update ring management
- Identity and automation features
- An AI advisor
- Realized savings based on service desk outcomes
- Executive reports

[Back to the README](../README.md)
