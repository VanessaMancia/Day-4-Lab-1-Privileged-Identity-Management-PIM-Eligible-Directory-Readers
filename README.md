# Day 4 · Lab 1 — Privileged Identity Management (PIM): Eligible Directory Readers

## Objective
Create a time-bound **eligible** Directory Readers assignment for one P2-licensed user, activate it
for 1 hour with a justification, verify activation in PIM audit, then deactivate it and verify removal.

## Environment (sanitized)
| Item | Value |
|---|---|
| Tenant | Lab tenant (nonproduction) — IDs redacted |
| Security Defaults | On |
| License | Microsoft Entra ID P2 (trial) — 1 seat assigned (participant only) |
| Configuring account | `<SC300-Lab-Admin or personal GA>` — Privileged Role Administrator |
| Participant | SC300-Lab-Helpdesk (P2, Authenticator registered) |
| Role | Directory Readers (built-in, Directory scope) |

## Why this matters (IAM)
Eligible ≠ active. PIM enforces just-in-time access: the user holds *permission to activate*,
activation is time-boxed, requires justification/MFA, and every step is audited.

## Steps performed
1. Inspected Directory Readers and existing assignments (left the pre-existing service principal untouched).
2. Added **eligible**, time-bound assignment (start: now, end: +1 day) for the participant only.
3. Verified the Eligible assignments tab.
4. As the participant: PIM → My roles → Activate (1 hour, reason recorded, MFA completed).
5. Verified Active assignments and the audit event *Add member to role completed (PIM activation)*.
6. Deactivated the role and verified *Remove member from role completed (PIM deactivate)*.

## Evidence
| Figure | File | Caption |
|---|---|---|
| 1.1 | <img width="714" height="206" alt="image" src="https://github.com/user-attachments/assets/a0e893a7-89a2-4875-919c-bb107aa6ab43" />| Built-in Directory Readers role and description |
| 1.2 | screenshots/day-04/lab-01/02-select-helpdesk-member.png | Exactly one user selected (object type: User) |
| 1.3 | screenshots/day-04/lab-01/03-membership-scope.png | Role = Directory Readers, Scope = Directory |
| 1.4 | screenshots/day-04/lab-01/04-eligible-expiring.png | Eligible, not permanent, ends next day |
| 1.5 | screenshots/day-04/lab-01/05-eligible-verified.png | One eligible row with start/end time |
| 1.6 | screenshots/day-04/lab-01/06-helpdesk-eligible-activate.png | Participant's My roles → Eligible → Activate |
| 1.7 | screenshots/day-04/lab-01/07-activation-1hr-reason.png | 1-hour duration with justification |
| 1.8 | screenshots/day-04/lab-01/08-activated-state.png | Directory Readers Activated; AU role preserved |
| 1.9 | screenshots/day-04/lab-01/09-audit-activation-success.png | Completed PIM activation audit event |
| 1.10 | screenshots/day-04/lab-01/10-deactivate-pane.png | Deactivate – Directory Readers confirmation |
| 1.11 | screenshots/day-04/lab-01/11-au-role-preserved.png | Only the AU-scoped Helpdesk Administrator remains active |
| 1.12 | screenshots/day-04/lab-01/12-audit-deactivation.png | Completed PIM deactivate audit event |

> Redacted in all screenshots: tenant ID, object IDs, request/correlation IDs, IP addresses, full UPNs.

## Verification
- [ ] Only the P2-licensed participant received the expiring eligibility
- [ ] Activated for 1 hour with a reason
- [ ] Active state matches a completed, successful audit event
- [ ] Deactivation completed and audited
- [ ] AU-scoped role, unrelated service principal, and P2 allocation preserved

## Cleanup
- Activation: deactivated (verified)
- Eligibility: `<kept for Lab 2 until DATE / removed on DATE>`

## Lessons learned
-
