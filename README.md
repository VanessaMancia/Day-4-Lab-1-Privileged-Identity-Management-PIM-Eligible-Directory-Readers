# Day 4 · Lab 1 — Privileged Identity Management (PIM): Eligible Directory Readers

> **Status:** In progress · **Date:** <YYYY-MM-DD> · **Course:** CyberAndChill SC-300 Hands-On Bootcamp

## Objective

Create a time-bound **eligible** Directory Readers assignment for one P2-licensed user, have that user
activate it for one hour with a justification, verify the activation in the PIM audit history, then
deactivate it and verify the removal.

## Why this matters

Standing admin access is a common attack path. PIM enforces **just-in-time** access: a user who is
*eligible* holds permission to request a role, not the role itself. Activation is time-boxed, requires
a justification (and MFA when the role settings require it), and every step is audited.

## Environment (sanitized)

- **Tenant:** Nonproduction lab tenant (tenant ID redacted)
- **Security Defaults:** On
- **Licensing:** Microsoft Entra ID P2 (trial), one seat assigned, to the participant only
- **Configuring account:** SC300-Lab-Admin (Privileged Role Administrator)
- **Participant:** SC300-Lab-Helpdesk (P2-licensed, Microsoft Authenticator registered)
- **Role:** Directory Readers (built-in), Directory scope
- **Browser setup:** Separate Chrome profiles for the admin and the participant

## Walkthrough

### Step 1 — Inspect the Directory Readers role

As SC300-Lab-Admin, opened **Entra ID → Roles & admins → All roles → Directory Readers**.
Eligible assignments was empty. Active assignments contained one pre-existing service principal
(Direct, Assigned, Permanent), which was left untouched. The classic assignments view was used.

<p align="center">
<img width="711" height="221" alt="image" src="https://github.com/user-attachments/assets/8a4c83d5-37df-4d05-aae9-a1f35aed07f6" />
 <br><em>Figure 1.1 — Directory Readers assignments before changes; one pre-existing service principal.</em>
</p>

### Step 2 — Select the licensed participant

**Add assignments → Select member(s)**. Searched the participant's exact UPN and confirmed the object
type was **User** (not the similarly named "Helpdesk" group). One member selected.
Membership showed Role = Directory Readers and Scope type = Directory.

<p align="center">
  <<img width="718" height="226" alt="image" src="https://github.com/user-attachments/assets/c596f4f9-1e11-4adf-a4e5-709f6acc8d53" />
  <br><em>Figure 1.2 — Exactly one user selected.</em>
</p>

<p align="center">
  <img width="397" height="365" alt="image" src="https://github.com/user-attachments/assets/0ba128eb-ecb9-45f3-be51-7373c181b529" />
  <br><em>Figure 1.3 — Role = Directory Readers, Scope type = Directory.</em>
</p>

### Step 3 — Make the eligibility expire

Assignment type **Eligible**, **Permanently eligible** cleared, start = now, end = next day.

<p align="center">
  <img width="359" height="302" alt="image" src="https://github.com/user-attachments/assets/bedb733c-9c7e-484e-a379-389796a82202" />
  <br><em>Figure 1.4 — Eligible, not permanent, ends <YYYY-MM-DD HH:MM>.</em>
</p>

### Step 4 — Verify the eligibility

**Eligible assignments → Refresh** showed exactly one row for the participant with a start and end time.
The pre-existing service principal remained unchanged.

<p align="center">
  <img width="716" height="219" alt="image" src="https://github.com/user-attachments/assets/eb8b1fef-94c7-48e5-a809-967255cb428a" />
  <br><em>Figure 1.5 — One eligible assignment with start and end time.</em>
</p>

### Step 5 — Activate as the participant

In the participant's own browser profile: **ID Governance → Privileged Identity Management → My roles →
Microsoft Entra roles → Eligible assignments → Activate**. Duration = 1 hour.
Reason = *SC300 Lab Directory Readers activation and audit verification*. MFA completed privately.

<p align="center">
  <img width="731" height="203" alt="image" src="https://github.com/user-attachments/assets/3a5a66d6-7e7d-4dc3-86db-56e18b61b22e" />
  <br><em>Figure 1.6 — Participant's eligible Directory Readers role with the Activate link.</em>
</p>

<p align="center">
  <img width="719" height="205" alt="image" src="https://github.com/user-attachments/assets/62d92195-2fe0-4fb9-94c7-b9387aaf4aa4" />
  <br><em>Figure 1.7 — One-hour activation with justification.</em>
</p>

<p align="center">
  <img width="722" height="215" alt="image" src="https://github.com/user-attachments/assets/e871bebf-8b5d-4ae6-9f89-a1699e94dab5" />
  <br><em>Figure 1.8 — Directory Readers Activated; AU-scoped Helpdesk Administrator still assigned separately.</em>
</p>

### Step 6 — Verify the activation audit event

**PIM → My audit history → Microsoft Entra roles**: *Add member to role completed (PIM activation)*,
status Success, matching user, role and time.

<p align="center">
  <img width="718" height="138" alt="image" src="https://github.com/user-attachments/assets/466f3cc9-c3e9-4c40-92a3-791e1bb81ed3" />
  <br><em>Figure 1.9 — Completed PIM activation audit event.</em>
</p>

### Step 7 — Deactivate and verify

**My roles → Active assignments → Directory Readers → Deactivate**. Confirmed the pane named
Directory Readers and the participant before deactivating. After refresh, only the AU-scoped
Helpdesk Administrator remained active.

<p align="center">
  <img width="294" height="625" alt="image" src="https://github.com/user-attachments/assets/23b0dd5b-ff87-4cbc-8c94-c47b616d6522" />
  <br><em>Figure 1.10 — Deactivate – Directory Readers confirmation.</em>
</p>

<p align="center">
  <img width="718" height="193" alt="image" src="https://github.com/user-attachments/assets/e99b882d-cbd6-476d-9fcb-5796a381f314" />
  <br><em>Figure 1.11 — Directory Readers removed from Active; AU-scoped role preserved.</em>
</p>

<p align="center">
  <img width="722" height="242" alt="image" src="https://github.com/user-attachments/assets/718db5ac-7594-43b4-b21b-5eeb2d7ce3c6" />
  <br><em>Figure 1.12 — Completed PIM deactivate audit event.</em>
</p>

## Verification

- [ ] Only the P2-licensed participant received the expiring eligibility
- [ ] Participant activated Directory Readers for one hour with a reason
- [ ] Active state matched a completed, successful audit event
- [ ] Deactivation completed and its audit event was observed
- [ ] AU-scoped role, pre-existing service principal, and P2 allocation were preserved

## Cleanup

- **Activation:** Deactivated and verified on 2026-12-15 at 5:02 PM.
- **Eligibility:** Kept for Day 4 Lab 2 (access review); removed on <YYYY-MM-DD> after Lab 2
- **Role settings:** Unchanged (no activation policy edits made to avoid MFA)

## Lessons learned

- <What surprised you, e.g., eligible vs. active, audit timing, MFA on activation>
- <How this maps to real-world IAM/least-privilege work>

## Privacy note

Tenant IDs, object IDs, request/correlation IDs, IP addresses, and full UPNs are blurred in all
screenshots. No credentials, MFA codes, or tokens appear in this repository.
