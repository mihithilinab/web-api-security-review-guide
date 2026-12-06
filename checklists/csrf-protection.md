---

#### 3) `checklists/csrf-protection.md`
```markdown
# Cross-Site Request Forgery (CSRF) Protection Checklist

CSRF tricks an authenticated user's browser into submitting an unintended state-changing request (e.g., changing an email, transferring funds) to a trusted web application.

## ✅ Code Review Checklist

- [ ] **Cookie `SameSite` Attribute:** Set `SameSite=Lax` or `SameSite=Strict` on all session and authentication cookies.
- [ ] **Anti-CSRF Tokens:** For cookie-based sessions, require an unpredictable, per-session CSRF token in a custom header (e.g., `X-CSRF-Token`) or hidden form field on `POST`, `PUT`, `PATCH`, and `DELETE` requests.
- [ ] **Safe HTTP Methods:** Never perform state-changing actions (updates/deletes) via `GET` requests.
- [ ] **CORS Configuration:** Never use `Access-Control-Allow-Origin: *` together with `Access-Control-Allow-Credentials: true`. Whitelist explicit trusted origins.
- [ ] **Bearer Tokens in Headers:** If using `Authorization: Bearer <token>` stored in memory (not cookies), standard CSRF does not apply—ensure XSS is mitigated instead.

## 💡 Cookie Configuration Example

```http
Set-Cookie: session_id=xyz123; Secure; HttpOnly; SameSite=Strict; Path=/
