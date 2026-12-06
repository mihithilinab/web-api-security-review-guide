# Cross-Site Scripting (XSS) Prevention Checklist

XSS occurs when untrusted user input is included in a web page without proper validation or escaping, allowing attackers to execute arbitrary JavaScript in a victim's browser.

## ✅ Code Review Checklist

- [ ] **Context-Aware Output Encoding:** Ensure all dynamic user data rendered in HTML, attributes, JavaScript, or URLs is properly escaped.
- [ ] **Avoid Dangerous DOM Sinks:** Flag usage of `innerHTML`, `outerHTML`, `document.write()`, `eval()`, and `setTimeout(string)`.
- [ ] **Framework Sanitization:**
  - **Angular:** Avoid `bypassSecurityTrustHtml()` unless the input is strictly sanitized with a library like `DOMPurify`.
  - **React:** Audit any use of `dangerouslySetInnerHTML`.
- [ ] **URL Validation:** Reject `javascript:` or `data:` schemes in user-supplied links (`<a href="...">`). Only allow `http://` and `https://`.
- [ ] **Content Security Policy (CSP):** Enforce a strong `Content-Security-Policy` header (avoid `unsafe-inline` and `unsafe-eval`).
- [ ] **HttpOnly Cookies:** Mark sensitive session cookies as `HttpOnly` so JavaScript cannot read `document.cookie`.

## 💡 Vulnerable vs. Secure Example

**❌ Vulnerable:**
```javascript
// Directly inserting user input into DOM
document.getElementById('welcome').innerHTML = `Hello, ${userInput}`;
