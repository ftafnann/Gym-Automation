# D-LAB FIT GYM

Membership management website for one gym owner and read-only member accounts.

## Current implementation

- Google sign-in for owner and members.
- Owner-only backend routes use AppDeploy's `owner` role guard.
- Member lookup uses the verified Google email and returns only that member's record.
- Owner member directory, filters, add/edit/deactivate, renewals, plans, gym contact settings, live dashboard, and audit viewer.
- Members can view their membership and open phone or WhatsApp contact links.
- No check-in or payment processing.

## Data model

| Table | Purpose |
| --- | --- |
| `gym_members` | Member details, plan snapshot, dates, active state, reminder timestamp |
| `gym_member_emails` | Verified email to member ID lookup; prevents cross-member data access |
| `gym_plans` | Plan name, duration in days, fee, and active state |
| `gym_settings` | Expiring window and owner contact phone numbers |
| `gym_audit` | Owner, action, entity, timestamp, and old/new values for changes |

## Development

The app is built for the AppDeploy React/Vite runtime. Use its deployment workflow so the managed authentication, role checks, database, and backend SDK are available. No credentials or environment values are committed here.

## Security notes

- **PASS:** Owner mutations and owner data routes are guarded in the backend with `requireAuth()` and `requireRole('owner')`.
- **PASS:** Member data lookup is scoped by the verified sign-in email on the backend; UI route state is not an authorization control.
- **PASS:** Member inputs are validated on the backend, including normalized email, E.164 phone, plan selection, date, and bounded fee/duration.
- **PASS:** Member email changes, member changes, renewals, plan changes, and settings changes write audit records.
- **PASS:** No payment details, passwords, API keys, or webhook secrets are stored in the app data model.
- **LIMITATION:** Per-endpoint rate limits, external monitoring, backup/restore configuration, and custom security headers require deployment-level configuration and are not verified by this source tree.
- **LIMITATION:** Editing plan fees currently requires owner authorization but does not force a fresh authentication challenge.
- **LIMITATION:** The initial AppDeploy app owner receives the platform owner role; confirm that the account used to deploy belongs to Darshan before using real member data.

## Known V1b work

- Report date selection and saved daily snapshots; counts are capped at the first 500 members and 500 audit events.
- Daily report scheduled at 6:00 PM Asia/Kolkata and sent to the AppDeploy app owner. AppDeploy uses its shared sender; it does not send as Gmail.
- Owner-triggered WhatsApp reminders open a prefilled WhatsApp chat and enforce one initiation per member per day. The owner must press Send; delivery cannot be confirmed without a WhatsApp Business API provider.
- Pagination beyond the first 500 member records and 100 audit records.

## Manual release checks

1. Sign in as the AppDeploy app owner and confirm owner dashboard access.
2. Sign in with a non-owner Google account that has a member record; verify only its own membership appears.
3. Sign in with an unlinked Google account; verify no membership data is returned.
4. Create a plan and member; confirm the fee snapshot and end date derive from the selected plan.
5. Edit member details, correct the Gmail, renew, and deactivate; confirm each operation appears in the audit log.
6. Verify a member cannot edit plan, dates, or owner settings.
7. Set owner contact numbers and verify phone and WhatsApp links on a mobile device.
