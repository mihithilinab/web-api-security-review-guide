# 🛡️ Web & REST API Security Review Guide

A practical, developer-focused security checklist and code review reference for modern web applications and REST APIs. Designed for quick pull-request (PR) reviews, security audits, and interview preparation.

## 📂 Repository Contents

* **[XSS Prevention](./checklists/xss-prevention.md)** – Output encoding, DOM sinks, and Content Security Policy (CSP).
* **[CSRF Protection](./checklists/csrf-protection.md)** – Cookie attributes, anti-CSRF tokens, and origin validation.
* **[IDOR / BOLA & Access Control](./checklists/idor-bola-access-control.md)** – Object-level authorization and tenant isolation.
* **[Authentication & Session Checks](./checklists/auth-session-checks.md)** – Password storage, JWT validation, and rate limiting.

## 🔍 Quick PR Review Workflow

1. **Identify Entry Points:** Locate all new endpoints, query parameters, headers, and request bodies.
2. **Verify AuthN & AuthZ:** Confirm the endpoint requires authentication and validates ownership/permissions (`IDOR/BOLA`).
3. **Inspect Data Handling:** Check how user input is validated, stored, and rendered (`XSS`, `SQLi`).
4. **Review State-Changing Requests:** Ensure cookie-authenticated endpoints enforce `CSRF` protections.
