---

#### 5) `checklists/auth-session-checks.md`
```markdown
# Authentication & Session Management Checklist

Weaknesses in authentication and token validation allow attackers to hijack accounts, forge tokens, or brute-force credentials.

## ✅ Code Review Checklist

- [ ] **Strong Password Hashing:** Hash passwords using **Argon2id** or **bcrypt** (cost factor >= 12). Never use MD5, SHA-1, or plain SHA-256.
- [ ] **JWT Validation:**
  - Verify the signature using a strong secret or asymmetric key (`RS256` / `ES256`).
  - Explicitly enforce allowed signing algorithms (prevent `alg: "none"` attacks).
  - Validate `exp` (expiration), `iss` (issuer), and `aud` (audience) claims.
  - Keep access token lifetimes short (e.g., 15 minutes) and rotate refresh tokens.
- [ ] **Brute-Force Protection:** Apply rate limiting and account lockout/backoff on `/login`, `/register`, `/forgot-password`, and OTP verification endpoints.
- [ ] **Generic Error Messages:** Return identical error messages (e.g., `"Invalid email or password"`) to prevent user enumeration.
- [ ] **Session Invalidation:** Invalidate active sessions and refresh tokens upon password change, logout, or privilege revocation.
