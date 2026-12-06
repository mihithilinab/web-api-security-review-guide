---

#### 4) `checklists/idor-bola-access-control.md`
```markdown
# IDOR / BOLA & Access Control Checklist

**Broken Object Level Authorization (BOLA)**—commonly known as **IDOR (Insecure Direct Object Reference)**—happens when an API exposes an internal identifier (like `/api/invoices/1042`) and fails to verify whether the requesting user has permission to access that specific record.

## ✅ Code Review Checklist

- [ ] **Server-Side Ownership Check:** Every endpoint accepting an object ID (`id`, `uuid`, `slug`) must verify that the authenticated user owns or is authorized to access that resource.
- [ ] **Never Trust Client-Side IDs for Identity:** Derive `userId` or `tenantId` from the verified server session or JWT claims—never from request bodies, query params, or custom headers.
- [ ] **Scope Database Queries:** Include the user/tenant filter directly in the database query (e.g., `WHERE id = :invoiceId AND user_id = :currentUserId`).
- [ ] **Function-Level Authorization (BFLA):** Verify role permissions (e.g., `admin` vs `user`) on every administrative or privileged endpoint.
- [ ] **Non-Sequential Identifiers:** Prefer UUIDv4/ULIDs over predictable auto-increment integers (`1, 2, 3`) as defense-in-depth (note: UUIDs alone do NOT fix IDOR without authorization checks).

## 💡 Vulnerable vs. Secure Example

**❌ Vulnerable (Node/Express/TypeORM style):**
```typescript
// Fetches invoice solely by URL parameter without checking owner
const invoice = await invoiceRepo.findOneBy({ id: req.params.id });
return res.json(invoice);
