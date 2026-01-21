# As-Is and To-Be Process Flow
## Cloud-Based User Access & Security Management (AWS IAM)

---

## AS-IS PROCESS (Current State)

### Overview
User access is currently managed through manual and inconsistent processes, leading to security risks, operational delays, and limited audit visibility.

### AS-IS Flow
1. User sends access request via email or chat.
2. Manager reviews request informally.
3. Access is granted manually by IT or Ops.
4. No standardized role definitions exist.
5. Access changes are not consistently logged.
6. Periodic access reviews are not performed.
7. Vendor access often remains active beyond requirement.

### AS-IS Challenges
- High risk of unauthorized access  
- No audit trail for access changes  
- Manual effort and delays  
- Role misuse and privilege creep  
- Compliance gaps  

---

## TO-BE PROCESS (Future State)

### Overview
User access is managed through a standardized, role-based access control framework using AWS IAM concepts, ensuring security, auditability, and scalability.

### TO-BE Flow
1. User submits access request via standardized form.
2. System validates requested role.
3. Manager reviews and approves request.
4. Approved request triggers role-based access assignment.
5. Access permissions follow least-privilege principles.
6. All access changes are logged automatically.
7. Vendor access is time-bound and auto-expires.
8. Quarterly access reviews are conducted.

### TO-BE Benefits
- Improved security and governance  
- Clear role accountability  
- Complete audit trail  
- Reduced manual effort  
- Compliance-ready access management  

---

## KEY DIFFERENCES (AS-IS vs TO-BE)

| Area | AS-IS | TO-BE |
|-----|------|------|
| Access Requests | Informal | Standardized workflow |
| Role Definition | Inconsistent | Predefined roles |
| Audit Logs | Limited | Centralized logging |
| Vendor Access | Uncontrolled | Time-bound & restricted |
| Reviews | Ad-hoc | Periodic & auditable |

---

## BUSINESS IMPACT

- Reduced security incidents  
- Faster onboarding and access provisioning  
- Improved audit readiness  
- Better collaboration between Business, IT, and Security teams  

---

## BA VALUE ADD

- Identified process gaps and risks  
- Designed a scalable future-state workflow  
- Aligned security requirements with business operations  
- Provided clarity for engineering and compliance teams  

---
