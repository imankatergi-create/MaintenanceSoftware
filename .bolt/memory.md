# Project memory

## Product intent & audience

- Application with user management for clinical/medical domain users (e.g., Clinical Department User, Biomedical Supervisor).
- Users are managed via invitation flow with statuses such as "invited" and "active."
- System supports maintenance/asset workflows, including **Corrective Work Order** as a core workflow type.
- Workflows are configurable via a **Workflow Designer** with step-level checklist attachment (Step Checklists).
- Workflows can be in-progress; checklists link to specific workflow steps (e.g., Iman Workflow → Inprogress).

## Brand personality & voice

- Assistant tone: helpful, security-conscious, transparent about system limitations.
- Explains security constraints plainly and offers actionable next steps.

## Visual design & UX direction

- Work order testing/verification stage renders checklists.
- Built-in (non-database) checklists currently appear as fallbacks and are not editable from the UI.
- Workflow Designer is the intended UI for managing workflow step checklists.

## Decisions, constraints & rationale

- Authentication backed by **Supabase Auth**; passwords are one-way hashed and never retrievable.
- `temp_password` field exists but is empty for known users; not a plaintext source.
- Users may have multiple accounts under different emails/roles (e.g., iman@katergi.com / imankatergi@gmail.com).
- Password reset is the recovery path: admin sets temp password, user changes on first login.
- Corrective Work Order has a **built-in hardcoded checklist** ("Post-Repair Verification") used as a fallback when no database-linked checklist is attached. Items: repair action verified, functional test passes, electrical safety/earth leakage, performance within spec, equipment cleaned and ready.
- Database-managed checklists are separate (e.g., Iman Checklist linked to Iman Workflow). No database checklist is currently linked to Corrective Work Order.
- Built-in checklist is not editable via UI; migrating it into Workflow Designer as a database checklist is the recommended path to full configurability.

## Open questions & assumptions

- Exact product name and full feature scope not yet established.
- Full list of user roles and permission levels not yet documented.
- UI/UX design system, visual direction, and branding details not yet inferred.
- Whether password reset is self-service or admin-initiated only is unclear.
- Whether other workflow types (beyond corrective) also have built-in fallback checklists is unknown.
- Whether the built-in Post-Repair Verification checklist should be migrated to database-managed is a pending decision.