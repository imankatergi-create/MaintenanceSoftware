# Project memory

## Product intent & audience

- Application with user management for clinical/medical domain users (e.g., Clinical Department User, Biomedical Supervisor).
- Users are managed via invitation flow with statuses such as "invited" and "active."

## Brand personality & voice

- Assistant tone: helpful, security-conscious, transparent about system limitations.
- Explains security constraints plainly and offers actionable next steps.

## Visual design & UX direction

- Not yet inferred from current context.

## Decisions, constraints & rationale

- Authentication backed by **Supabase Auth**; passwords are one-way hashed and never retrievable by anyone, including admins.
- A `temp_password` field exists in the users table but is empty for known users; it is not a source of plaintext passwords.
- Users may have multiple accounts under different emails with different roles/statuses (e.g., iman@katergi.com / imankatergi@gmail.com).
- Password reset is the supported recovery path: admin sets a new temporary password, user changes it on first login.

## Open questions & assumptions

- Exact product name and full feature scope not yet established.
- Full list of user roles and permission levels not yet documented.
- UI/UX design system, visual direction, and branding details not yet inferred.
- Whether password reset is self-service or admin-initiated only is unclear.