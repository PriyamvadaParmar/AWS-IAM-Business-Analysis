# Access Control Matrix
## Cloud-Based User Access & Security Management (AWS IAM)

---

## Role-Based Access Permissions

| Role      | View Data | Create / Edit Data | Approve Requests | Admin Actions | View Audit Logs |
|-----------|-----------|--------------------|------------------|---------------|-----------------|
| Admin     | Yes       | Yes                | Yes              | Yes           | Yes             |
| Manager   | Yes       | Limited            | Yes              | No            | Yes             |
| Analyst   | Yes       | Limited            | No               | No            | No              |
| Vendor    | Limited   | No                 | No               | No            | No              |

---

## Environment-Level Access

| Role    | Development | Test | Production |
|---------|-------------|------|------------|
| Admin   | Yes         | Yes  | Yes        |
| Manager | Yes         | Yes  | Limited    |
| Analyst | Yes         | Yes  | No         |
| Vendor  | Limited     | No   | No         |

---

## Access Governance Rules

- All access must be role-based; no direct permissions assigned to individuals.
- Production access requires additional approval beyond standard role assignment.
- Vendor access must be time-bound and auto-expire.
- Role changes must be logged and auditable.
- Periodic access reviews must be conducted quarterly.

---

## Audit & Compliance Notes

- All access assignments, removals, and modifications are logged.
- Audit logs include user ID, role, timestamp, and action taken.
- Logs are retained according to compliance and regulatory policies.
- Separate reporting is maintained for vendor access.

---

