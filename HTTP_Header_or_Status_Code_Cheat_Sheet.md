# HTTP Header or Status Code - Security Meaning - What to Test

| # | Header / Status Code | Security Meaning | What to Test |
|---|---|---|---|
| 1 | 200 OK | Request accepted and processed. | Is this data/action allowed for this user? Replay with another user's session or none. |
| 2 | 201 Created | Resource was created. | Can low-privilege or anonymous users create objects? |
| 3 | 204 No Content | Action succeeded without a body. | Unauthorised DELETE/PUT silently working. |
| 4 | 301 / 302 Redirect | Browser is sent elsewhere. | Open redirect via `?next=`/`?url=`; does the redirect body still leak content? |
| 5 | 400 Bad Request | Input rejected by the parser. | Error verbosity, framework fingerprint, malformed input handling. |
| 6 | 401 Unauthorized | Authentication required or failed. | Username enumeration (different messages), brute-force, token reuse. |
| 7 | 403 Forbidden | Authenticated but denied. | Bypass with other methods, `X-Original-URL`, path tricks (`/admin/..;/`). |
| 8 | 404 Not Found | Resource absent. | Compare with 403 to find hidden paths; custom 404 leaking tech. |
| 9 | 405 Method Not Allowed | Method blocked. | Try other methods; read the `Allow` header. |
| 10 | 429 Too Many Requests | Rate limiting is active. | Bypass via `X-Forwarded-For`, rotating sessions; absence on login = brute force possible. |
| 11 | 500 Internal Server Error | Unhandled server error. | Injection (SQLi, command), stack trace and path disclosure. |
| 12 | 503 Service Unavailable | Overload or maintenance. | Did your scan cause it? Reduce rate; WAF behaviour. |
| 13 | Set-Cookie: HttpOnly | JS cannot read the cookie. | Missing flag + XSS = session theft. |
| 14 | Set-Cookie: Secure | Cookie only over HTTPS. | Missing flag: cookie sent over HTTP. |
| 15 | Set-Cookie: SameSite | Limits cross-site sending. | Missing/None: CSRF test with a forged form. |
| 16 | Content-Security-Policy | Restricts script/resource sources. | Missing or `unsafe-inline`/wildcards; XSS payload execution. |
| 17 | Strict-Transport-Security | Forces HTTPS in the browser. | Missing header, short max-age, no includeSubDomains. |
| 18 | X-Frame-Options / frame-ancestors | Clickjacking protection. | Frame the page from another origin. |
| 19 | X-Content-Type-Options: nosniff | Stops MIME sniffing. | Missing + user uploads served with wrong type. |
| 20 | Access-Control-Allow-Origin | CORS permission. | Reflect arbitrary `Origin`, `null`, with `Allow-Credentials: true`. |
| 21 | Server / X-Powered-By | Technology and version disclosure. | Look up known CVEs for the version; recommend removal. |
| 22 | Cache-Control / Pragma | Caching rules. | Sensitive pages missing `no-store`; check back-button/proxy caches. |
| 23 | Authorization | Carries credentials/tokens. | Weak/Base64-only tokens, JWT `alg:none`, tokens working after logout. |
| 24 | Host | Selects the virtual host. | Host header injection, password-reset poisoning. |
| 25 | Referer / Origin | Source of the request. | CSRF defences relying only on these; secrets leaking in URLs via Referer. |
| 26 | Content-Type | How the body is parsed. | Change JSON to XML (XXE), form to JSON, bypass upload filters. |
| 27 | Location | Redirect target. | Controllable value (open redirect, header injection). |
| 28 | Referrer-Policy | Controls Referer leakage. | Tokens in URLs leaked to third parties. |
