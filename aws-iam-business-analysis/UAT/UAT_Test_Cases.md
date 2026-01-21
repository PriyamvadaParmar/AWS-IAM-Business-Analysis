# UAT Test Cases
## Cloud-Based User Access & Security Management (AWS IAM)

---

## UAT Objective

The objective of UAT is to validate that the implemented access management solution meets defined business and functional requirements related to security, role-based access, auditability, and compliance.

---

## UAT Scope

### In Scope
- Role-based access assignment
- Access approval workflow
- Environment-based access control
- Audit logging
- Vendor access management

### Out of Scope
- Infrastructure performance testing
- Load or stress testing
- Network or deployment validation

---

## UAT Test Cases

### UAT-01: Role-Based Access Assignment

**Scenario:** Verify that users are assigned correct permissions based on role.

| Field | Details |
|-----|--------|
| Precondition | User exists in system |
| Test Steps | Assign Analyst role to user |
| Expected Result | User can view data but cannot perform admin actions |
| Status | Pending |

---

### UAT-02: Unauthorized Access Restriction

**Scenario:** Verify users cannot access restricted resources.

| Field | Details |
|-----|--------|
| Precondition | User has Analyst role |
| Test Steps | Attempt to access Admin dashboard |
| Expected Result | Access denied message displayed |
| Status | Pending |

---

### UAT-03: Access Approval Workflow

**Scenario:** Validate access request approval flow.

| Field | Details |
|-----|--------|
| Precondition | User submits access request |
| Test Steps | Manager approves request |
| Expected Result | Role assigned only after approval |
| Status | Pending |

---

### UAT-04: Vendor Access Expiry

**Scenario:** Verify vendor access expires automatically.

| Field | Details |
|-----|--------|
| Precondition | Vendor access expiry date set |
| Test Steps | Reach expiry date |
| Expected Result | Vendor access revoked automatically |
| Status | Pending |

---

### UAT-05: Audit Log Validation

**Scenario:** Validate audit logs capture access changes.

| Field | Details |
|-----|--------|
| Precondition | Role change performed |
| Test Steps | Review audit logs |
| Expected Result | Logs show user, role, timestamp, action |
| Status | Pending |

---

### UAT-06: Environment-Based Access Control

**Scenario:** Validate production access restrictions.

| Field | Details |
|-----|--------|
| Precondition | Analyst user |
| Test Steps | Attempt production access |
| Expected Result | Access restricted as per role |
| Status | Pending |

---

### UAT-07: Access Review & Recertification

**Scenario:** Validate periodic access review process.

| Field | Details |
|-----|--------|
| Precondition | Quarterly review initiated |
| Test Steps | Manager reviews user access |
| Expected Result | Unapproved access revoked |
| Status | Pending |

---

## UAT Exit Criteria

- All critical test cases passed
- No unresolved high-severity defects
- Business stakeholders provide sign-off
- Solution ready for production use

---

## BA Responsibilities During UAT

- Prepare UAT scenarios and test cases
- Coordinate testing with business users
- Log and track defects
- Validate fixes against acceptance criteria
- Obtain final business sign-off

---
