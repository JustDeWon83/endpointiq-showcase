# Security

EndpointIQ is public, so its first protection is having little to attack: no real data, no accounts and no way to write. Further controls protect visitors' browsers and the service.

## Security architecture

```mermaid
flowchart LR
    R["Request"] --> H["HTTPS"]
    H --> F["Firewall<br/>API rate limit"]
    F --> I["Input validation"]
    I --> O["Read-only access"]
    O --> S[("Simulated data")]
    S --> C["Response with<br/>security headers"]
```

| Layer | Protection |
|---|---|
| **Connection** | HTTP redirects to HTTPS, and browsers are told to use only HTTPS on later visits |
| **Scripts** | Each page approves its own scripts with a single-use code. Other inline scripts are blocked |
| **Framing** | Other sites can't embed the application, which helps prevent clickjacking |
| **Browser features** | Camera, microphone, location, payment and USB access are turned off |
| **Dependencies** | The build fails if a production dependency has a known vulnerability |

## Read-only API design

- The API only returns data. Attempts to create, change or delete are refused with HTTP 405.
- Filters, sort fields and page sizes must match allowed values. Invalid requests get HTTP 400.
- Page size and search length are capped, which limits the cost of any one request.
- Responses are marked as simulated and are not cached.

## Synthetic data protections

- Every device, user and trend is generated. No employer, client or real-environment data is used.
- User addresses use `example.test`, a reserved domain that can't belong to a real person.
- The application needs no credentials to run and connects to no management platform.
- A banner on every page says the environment is simulated.

## Rate limiting and deployment protection

- **Rate limiting:** the hosting firewall limits API requests and returns HTTP 429 above the limit. A bounded test confirmed enforcement, recovery, and that the dashboard stayed available while the API was limited.
- **Deployment protection:** only the production site is public. The preview deployments tested at launch required a login.

## How it was verified

| Method | What was confirmed |
|---|---|
| Automated browser tests | Injected scripts, event handlers, script links and dynamic code execution are blocked in all three browser engines |
| Automated API tests | Write attempts and invalid input are refused |
| Checks on the live site | HTTPS, security headers and read-only enforcement work in production |
| Exposure checks | No credentials, private contact details or source maps were found in the pages and scripts checked |

## Known limits

- Inline styles are allowed because the charting library needs them. Inline scripts are not.
- There are no user accounts, so access control and audit logging are not demonstrated.
- Testing was done within the project. There has been no independent penetration test or security certification.

[Back to the README](../README.md)
