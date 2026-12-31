# CORS Misconfiguration — Technical Notes

## Finding pattern: arbitrary origin reflection
The lab application reflected an arbitrary `Origin` value into `Access-Control-Allow-Origin` and permitted credentials. The demonstrated browser-side request used `XMLHttpRequest` with credentials and read the authenticated `/accountDetails` response.

## Finding pattern: trusted null origin
The report records `Origin: null` and the response headers `Access-Control-Allow-Origin: null` plus `Access-Control-Allow-Credentials: true`. A sandboxed iframe was used in the lab to produce a null origin and request the account endpoint.

## Why the combination matters
CORS governs whether browser scripts from one origin may read responses from another origin. When a server trusts an attacker-controlled origin and permits credentials, a malicious site may read sensitive responses available to the victim's browser session. CORS is not a substitute for authentication or authorization.

## Defensive checklist
- Exact allowlist; normalize and compare origins safely.
- Never blindly reflect the request Origin.
- Avoid `null` origin trust unless a narrowly scoped design requires it.
- Restrict credentialed CORS to approved origins.
- Keep sensitive endpoints independently authorized.
- Test preflight and actual responses, including cache behavior and `Vary: Origin` where dynamic origin handling is used.
