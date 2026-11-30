# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 0.19.x | Yes |
| Older | No |

Only the latest minor release receives security fixes. Upgrade before reporting.

## Reporting a vulnerability

Do not open a public issue for a security problem.

Report it privately through [GitHub security advisories](https://github.com/thzero/library_server_service_rest_axios/security/advisories/new). Include:

- the version of `@thzero/library_server_service_rest_axios` affected
- a description of the problem and its impact
- steps or code to reproduce it

You should get an acknowledgment within 7 days. Once a fix is released the advisory is published with credit to the reporter, unless you ask otherwise.

## Deployment notes

- The service API key is sent on every request. Only point the client at trusted backends.
- Discovered backends use https unless `secure` is explicitly `false`. Configured `baseUrl` values should also be `https://`.
- Redirects are not followed, so credentials are never forwarded to another host. Do not override `maxRedirects` for calls that carry credentials.
