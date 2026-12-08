# NEXORA EMPIRE — Backend, Integration & Security Master Prompt

Use this file in three ways:

1. Copy **Part 1 → Part 6** into a file named `AGENTS.md` in the repo root. Codex reads it automatically on every task, so the rules never get forgotten.
2. Paste the **Phase prompts in Part 7** into Codex one at a time. Review the diff and pass the "Gate" before starting the next phase.
3. Do the **manual dashboard steps in Part 8** yourself (Codex cannot and should not do these).

Do not paste one giant prompt and ask for everything at once. Large one-shot requests produce plausible-looking code with hidden access-control holes. Phases with gates catch them.

---

# PART 1 — MISSION AND NON-NEGOTIABLE RULES

You are the senior full-stack and security engineer for **NEXORA EMPIRE**, a freelancing / IT-services platform with four roles: `customer`, `employee`, `manager`, `admin`, plus a public homepage.

**Mission:** merge five disconnected React prototypes (HOMEPAGE, CUSTOMER, EMPLOYEE, MANAGER, ADMIN) into one production application backed by Supabase (PostgreSQL + Auth + RLS + Storage + Edge Functions), where every role hand-off works end to end and **authorization is enforced by the database, never by the React UI.**

**Hard rules (never violate; if a task conflicts with one, stop and say so):**

1. **The database is the security boundary.** React route guards and hidden buttons are UX only. Every table has RLS enabled and every permission is enforced by RLS policies, column grants, triggers, or `SECURITY` functions.
2. **Deny by default.** Revoke all default privileges from `anon` and `authenticated`, then grant the minimum per table/column/operation.
3. **Roles come only from the server.** Never read a role from `user_metadata`, URL, localStorage, props, or request bodies. Role lives in `public.profiles.role`, written only by trusted server code.
4. **No secrets in the browser or repo.** Only the Supabase URL and the **publishable** key may reach the client. The **secret** key exists only inside Edge Function secrets / CI secret store.
5. **No mock auth, no plaintext passwords, no demo credentials anywhere.** The password `Nexora@2026!` and all seeded accounts in the prototypes are considered leaked. Delete them.
6. **Validate everything twice:** zod on the client and in Edge Functions, plus CHECK/FK/enum constraints in the database.
7. **Never write dynamic SQL by string concatenation.** Use supabase-js query builders, RPC with typed parameters, or `format('%I'/'%L')` inside functions.
8. **Every change ships with tests.** Any new table, policy, or function needs a pgTAP test proving both the allowed and the denied cases for every role.
9. **Do not invent.** If a requirement is unclear, ask or write a `TODO(decision)` and list it in the PR summary. Never guess at security behavior.
10. **Small, reviewable diffs.** One phase = one branch/PR. Run lint, typecheck, tests, and the secret scan before declaring done.

---

# PART 2 — FINDINGS FROM THE EXISTING PROTOTYPES (fix all of these)

These were found by reading the five zips. They are the reason this migration exists.

| # | Finding | Where | Risk |
|---|---------|-------|------|
| F1 | Accounts with **plaintext passwords** (`Nexora@2026!`) are hardcoded and shipped in the JS bundle | `HOMEPAGE/src/context/AppContext.tsx`, `CustomerRegister.tsx`, `UnifiedLogin.tsx` | Credential disclosure |
| F2 | Entire "database" (accounts, projects, tasks, `currentUserId`) is saved in **localStorage** and trusted on load. A user can edit it in DevTools to become admin | `AppContext.tsx`, customer `PortalContext.tsx` | Broken access control (A01), auth bypass |
| F3 | Admin console `loginAs(email)` picks the role from the email text: contains `mgr`/`manager` → Manager, `emp` → Employee, **anything else → Admin**. Any string logs in as Admin | `ADMIN/src/store/NexoraContext.tsx` | Total auth failure (A01/A07) |
| F4 | Password reset is `resetPassword(email, newPassword)` with no token or email verification | `HOMEPAGE AppContext` | Account takeover (A07) |
| F5 | Route guards exist only in React state. Admin is allowed into every portal by a client-side `role !== target && role !== 'admin'` check | `HOMEPAGE AppContext navigate()` | Bypassable |
| F6 | Entities are linked by **display name strings**, not IDs (`assignedTo: 'Employee A'`, `clientName`, `managerName`) | all apps | Broken relations, impersonation by renaming |
| F7 | **Status vocabularies conflict** across apps (see Part 5) so a hand-off from one role cannot be represented consistently | types in all apps | Logic bugs, stuck workflows |
| F8 | File "uploads" only store a file name. There is no real storage, size/type validation or access control | customer, employee, manager, admin | Needs a secure design (A01/A06) |
| F9 | Dev-only UI ships in the app: `ViewStateSwitcher`, `StateSwitcher`, `ScreenNavigator`, `resetDemoData`, "system-states" route | ADMIN, MANAGER, HOMEPAGE, customer | Information disclosure, bypass of states |
| F10 | Admin "Roles & Permissions" matrix has editable checkboxes (`togglePermission`) | `ADMIN RolesPermissionsView.tsx` | Runtime-editable privileges = escalation surface |
| F11 | Confidential fields mixed into shared records (`internalNotes`, `risks`, budget, rating) | ADMIN/MANAGER types | RLS is row-level, so these leak unless split into separate tables |
| F12 | AI-Studio leftovers: unused deps (`@google/genai`, `express`, `dotenv`), `GEMINI_API_KEY` in `.env.example`, `.aistudio/` folders with generated logs/media, `design/` folders (static HTML with hotlinked images), `metadata.json` | every zip | Supply-chain/attack surface, information disclosure |
| F13 | External hotlinks (Google Fonts, `lh3.googleusercontent.com` images) | `index.html`, pages | Breaks strict CSP, privacy leak |
| F14 | Public contact form writes straight to state, with no CAPTCHA or rate limit | `submitContactMessage` | Spam / abuse |
| F15 | All five apps run on port 3000 and have separate storage, so **a session in one app cannot exist in another** | package.json | This is why they "can't connect" |

---

# PART 3 — TARGET ARCHITECTURE

## 3.1 One frontend, one origin, one session

Browsers isolate localStorage and cookies per origin, so five separate apps can never share a login. Merge them into **one Vite + React + TypeScript app** with role-scoped, lazy-loaded route trees. Roles "connect" through shared database rows and status changes, never app-to-app calls.

```
nexora/
├─ AGENTS.md
├─ apps/web/                      # single Vite app (keep existing UI/design)
│  └─ src/
│     ├─ app/                     # router, providers, RequireRole guard, error boundary
│     ├─ features/
│     │  ├─ public/               # from HOMEPAGE (home, contact)
│     │  ├─ auth/                 # unified login, register, forgot/reset, MFA, 403/404/session-expired
│     │  ├─ customer/             # from customer__1_   → /customer/*
│     │  ├─ employee/             # from EMPLOYEE       → /employee/*
│     │  ├─ manager/              # from MANAGER        → /manager/*
│     │  └─ admin/                # from ADMIN          → /admin/*
│     ├─ lib/ (supabase.ts, queryClient.ts, validators/ (zod), errors.ts)
│     └─ components/ (shared UI)
├─ supabase/
│  ├─ migrations/                 # all schema, RLS, triggers, functions (versioned SQL)
│  ├─ functions/                  # Edge Functions (Deno/TS)
│  ├─ tests/                      # pgTAP RLS tests
│  ├─ seed.sql                    # LOCAL DEV ONLY, random generated passwords
│  └─ config.toml
├─ e2e/                           # Playwright cross-role tests
└─ .github/workflows/ci.yml
```

- Route trees: `/` public, `/login`, `/register`, `/forgot-password`, `/reset-password`, `/mfa`, `/customer/*`, `/employee/*`, `/manager/*`, `/admin/*`, `/403`, `/404`, `/session-expired`.
- **One unified login.** After sign-in, fetch the caller's own `profiles` row (server truth) and redirect to the matching role home. Ignore any `?role=` or `?next=` that points outside the user's own role tree (validate `next` against an allowlist of same-origin relative paths to prevent open redirects).
- Each role's code is a separate lazy chunk so a customer never downloads admin UI. This is **not** security, only hygiene. RLS is the security.
- Use **TanStack Query** for data access. Replace every `Context` that holds mock arrays and `localStorage` with query/mutation hooks over supabase-js. Keep contexts only for pure UI state (sidebar, toasts).
- Keep the existing look and feel. Do not redesign.

## 3.2 Supabase usage

- **Auth:** email + password, email confirmation required, TOTP MFA mandatory for `manager` and `admin`.
- **Postgres + RLS:** all business data.
- **Storage:** private buckets only.
- **Realtime:** `postgres_changes` on messages/notifications. It respects RLS. No public channels.
- **Edge Functions (secret key, server-side):** anything the browser must not be able to do directly: create staff accounts, change roles, ban/unban users, public contact intake. Details in 3.5.
- **Keys:** use the new `sb_publishable_...` key in the browser and `sb_secret_...` only in Edge Functions. The legacy `anon`/`service_role` keys are being deprecated; do not use them in new code. Check the current Supabase docs for exact `verify_jwt` settings for functions under the new key model, and always verify the caller yourself inside the function.

## 3.3 Roles and least privilege (summary)

| Role | Can do | Cannot do |
|------|--------|-----------|
| anon | Read published portfolio, services, categories. Submit contact form via Edge Function | Anything else |
| customer | Own profile; create/cancel own enquiries; read own projects' **customer-safe** data, released deliverables, own conversation with the project manager; upload files to own project; review own delivered project | See other customers, staff internals, employee chat, budgets of others, unreleased work, ratings, audit logs |
| employee | Own profile; read projects they are a member of (no budget, no customer PII); read/update **own** tasks within allowed transitions; own time entries; submit work; team channel | Reassign tasks, see other employees' performance, see customers' contact data, approve work |
| manager | Everything on projects **they manage**: review enquiries assigned to them, create/plan projects, tasks, members, review submissions, release deliverables, message customer, team reports | Other managers' projects, create/delete users, change roles, edit published portfolio, see audit logs |
| admin | Read-only oversight of everything; user lifecycle (via Edge Functions); reassign manager; archive; portfolio/categories/services CRUD; read audit logs; platform settings | No impersonation, cannot change own role, cannot demote/delete the last admin, cannot edit the permission matrix at runtime (it is code) |

Admin read access to private conversations is allowed for oversight but **every such read path is logged** in `audit_logs` (log by RPC, not by raw table select; see 4.6).

## 3.4 The hand-off workflow (the "no bottleneck" chain)

Every arrow is a DB status transition guarded by a trigger and RLS. No role depends on another role's UI being open.

1. **Visitor → contact message** (Edge Function with CAPTCHA + rate limit) → admin inbox.
2. **Customer registers** (email verified) → `profiles.role = 'customer'` (forced by trigger).
3. **Customer submits enquiry** (`new`). It is auto-assigned to a manager (by category rule, else round-robin) and admin can reassign. If no manager is available it stays visible to admin (never orphaned).
4. **Manager reviews** → `under_review` → **accept** (RPC `accept_enquiry` atomically creates project + financials + membership rows and links the enquiry) or **decline** with a reason shown to the customer. Customer may add follow-up queries while the enquiry is `new`/`under_review`, and may cancel until accepted.
5. **Manager plans** milestones and tasks, adds active employees as members and assigns tasks.
6. **Employee works**: `todo → in_progress`, logs time, **submits work** (submission + files) → task `in_review`.
7. **Manager reviews submission** → `approved` (task `done`) or `changes_requested` (back to employee with comments). On approval the manager may **release** a deliverable to the customer (`released_at` set).
8. **Customer** sees progress, milestones, released files, and messages the manager. After project `delivered` they may submit one review.
9. **Admin** monitors everything, reassigns/archives, manages staff and public content.
10. **Notifications** are created only by DB triggers/functions for the right recipient (e.g. enquiry accepted → customer; task assigned → employee; submission received → manager).

Edge cases the code must handle: manager deactivated mid-project (admin reassign path; projects never become unowned), employee removed from project (tasks go to unassigned and manager is notified), customer deleted (soft-delete, keep audit trail), duplicate submissions (idempotency), concurrent edits (use `updated_at` optimistic check on updates).

## 3.5 Edge Functions

| Function | Caller | Does |
|----------|--------|------|
| `admin-create-staff` | admin + AAL2 | `auth.admin.inviteUserByEmail` with `app_metadata.role` set server-side; writes audit log |
| `admin-set-user-status` | admin + AAL2 | activate/deactivate (ban via Auth), change role; blocks self-change and last-admin removal; audit log |
| `public-contact` | anyone | CAPTCHA verify, per-IP rate limit, zod validation, length caps, insert via secret key |
| `account-export` / `account-delete` (optional) | self | privacy requests |

Each function: verify the caller's JWT, re-read the caller's role from the DB (not from the request), validate input with zod, return generic error messages, never log secrets or PII, set strict CORS to the app's origin only, set a request size limit and timeout. **Never fetch user-supplied URLs.**

---

# PART 4 — DATABASE DESIGN (Supabase Postgres)

## 4.1 Conventions

- All tables in `public`, RLS **enabled** on every one (add `FORCE ROW LEVEL SECURITY` where appropriate). Internal helpers live in schema `private` (not exposed via the API).
- Primary keys `uuid default gen_random_uuid()`; `created_at`, `updated_at` (trigger-maintained) on mutable tables.
- Relations by **UUID foreign keys**, never names.
- Wrap `auth.uid()` in `(select auth.uid())` inside policies for performance. Index every column used in a policy (`customer_id`, `manager_id`, `project_id`, `user_id`, `assignee_id`).
- Views must use `security_invoker = true`.
- All `SECURITY DEFINER` functions: `set search_path = ''`, fully qualified names, explicit authorization check at the top, and `revoke execute ... from public, anon` (functions are executable by PUBLIC by default, so revoke explicitly), then grant to `authenticated` only where required.
- **RLS is row-level, not column-level.** Anything confidential that must be hidden from a role that can read the row goes in a **separate table** with its own policy. Do this for: `project_financials`, `project_internal_notes`, `employee_ratings`, `customer_private` (age, mobile) etc.
- Do not store the customer's age unless there is a documented need (data minimization).

## 4.2 Core tables (create all with constraints)

`profiles`, `enquiries`, `enquiry_messages`, `projects`, `project_financials`, `project_internal_notes`, `project_members`, `milestones`, `tasks`, `task_comments`, `task_checklist_items`, `time_entries`, `submissions`, `files` (metadata for Storage objects, with `released_at`), `conversations`, `conversation_participants`, `messages`, `notifications`, `reviews`, `employee_ratings`, `portfolio_items`, `categories`, `services`, `contact_messages`, `audit_logs`, `platform_settings`.

## 4.3 Canonical enums (replaces the conflicting prototype vocabularies)

```sql
create type public.app_role          as enum ('customer','employee','manager','admin');
create type public.enquiry_status    as enum ('new','under_review','accepted','declined','cancelled');
create type public.project_status    as enum ('planning','in_progress','qa_review','delivered','on_hold','archived');
create type public.project_health    as enum ('on_track','at_risk','delayed');
create type public.task_status       as enum ('todo','in_progress','in_review','changes_requested','done');
create type public.task_priority     as enum ('high','medium','low');
create type public.submission_status as enum ('pending','approved','changes_requested');
```

Mapping from the prototypes: ADMIN `Converted` / MANAGER `Accepted` → `accepted`; ADMIN `Rejected` / MANAGER `Declined` → `declined`; ADMIN `Active` → `in_progress`; `Completed`/`Delivered` → `delivered`; HOMEPAGE `Submitted` and EMPLOYEE `Ready for Review` → `in_review`; HOMEPAGE `Approved` and MANAGER `Done` → `done`; "At Risk/Delayed/On Track" are **health**, not lifecycle status. Display labels are a frontend concern only.

## 4.4 Foundation SQL (use as the pattern for every table)

```sql
-- schemas and lockdown
create schema if not exists private;
revoke all on all tables    in schema public from anon, authenticated;
revoke all on all functions in schema public from public, anon, authenticated;
alter default privileges in schema public revoke all on tables    from anon, authenticated;
alter default privileges in schema public revoke all on functions from public, anon, authenticated;
grant usage on schema private to authenticated;

create table public.profiles (
  id         uuid primary key references auth.users(id) on delete cascade,
  role       public.app_role not null default 'customer',
  full_name  text not null check (char_length(full_name) between 1 and 120),
  email      text not null check (char_length(email) <= 254),
  mobile     text check (mobile ~ '^\+?[0-9 ]{7,20}$'),
  title      text check (char_length(title) <= 120),
  is_active  boolean not null default true,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
alter table public.profiles enable row level security;

-- caller's role from server truth (inactive users resolve to null => no access)
create or replace function private.my_role() returns public.app_role
language sql stable security definer set search_path = '' as $$
  select p.role from public.profiles p where p.id = (select auth.uid()) and p.is_active
$$;
revoke execute on function private.my_role() from public, anon;
grant  execute on function private.my_role() to authenticated;

-- signup trigger: role comes ONLY from app_metadata (server-set), never user_metadata
create or replace function private.handle_new_user() returns trigger
language plpgsql security definer set search_path = '' as $$
declare r public.app_role := 'customer';
begin
  begin
    r := coalesce(nullif(new.raw_app_meta_data->>'role',''),'customer')::public.app_role;
  exception when others then r := 'customer';
  end;
  insert into public.profiles (id, role, full_name, email)
  values (new.id, r,
          coalesce(nullif(left(trim(new.raw_user_meta_data->>'full_name'),120),''),'New user'),
          new.email);
  return new;
end $$;
revoke execute on function private.handle_new_user() from public, anon, authenticated;
create trigger on_auth_user_created after insert on auth.users
  for each row execute function private.handle_new_user();

-- column-level grants: users can NEVER update role, is_active, email, id
grant select on public.profiles to authenticated;
grant update (full_name, mobile) on public.profiles to authenticated;

create policy profiles_select_self  on public.profiles for select to authenticated
  using (id = (select auth.uid()));
create policy profiles_select_admin on public.profiles for select to authenticated
  using ((select private.my_role()) = 'admin');
create policy profiles_update_self  on public.profiles for update to authenticated
  using (id = (select auth.uid())) with check (id = (select auth.uid()));
-- Colleague/customer visibility goes through a minimal view (id, full_name, role only):
-- create view public.directory with (security_invoker = true) as select ...; and policies scoped by shared projects.
```

Example project policy and a state-transition trigger (RLS `WITH CHECK` cannot see `OLD`, so column/transition rules live in triggers):

```sql
create policy projects_select on public.projects for select to authenticated using (
  (select private.my_role()) = 'admin'
  or customer_id = (select auth.uid())
  or manager_id  = (select auth.uid())
  or exists (select 1 from public.project_members m
             where m.project_id = projects.id and m.user_id = (select auth.uid()))
);
create policy projects_insert_manager on public.projects for insert to authenticated
  with check ((select private.my_role()) = 'manager' and manager_id = (select auth.uid()));
create policy projects_update on public.projects for update to authenticated
  using      ((select private.my_role()) = 'admin' or manager_id = (select auth.uid()))
  with check ((select private.my_role()) = 'admin' or manager_id = (select auth.uid()));
-- no delete policy and no delete grant: projects are archived, never deleted

create or replace function private.enforce_task_update() returns trigger
language plpgsql security invoker set search_path = '' as $$
declare r public.app_role := private.my_role();
begin
  if r = 'employee' then
    if (new.project_id, new.assignee_id, new.title, new.priority, new.due_at, new.created_by)
       is distinct from (old.project_id, old.assignee_id, old.title, old.priority, old.due_at, old.created_by) then
      raise exception 'forbidden' using errcode = '42501';
    end if;
    if new.status <> old.status and (old.status, new.status) not in
       (('todo','in_progress'),('in_progress','todo'),('in_progress','in_review'),('changes_requested','in_progress')) then
      raise exception 'invalid transition' using errcode = '42501';
    end if;
  elsif r = 'manager' then
    -- only in_review -> done / changes_requested, plus planning edits; no skipping states
    null; -- complete this branch and cover it with tests
  elsif r <> 'admin' then
    raise exception 'forbidden' using errcode = '42501';
  end if;
  new.updated_at := now();
  return new;
end $$;
create trigger tasks_enforce_update before update on public.tasks
  for each row execute function private.enforce_task_update();
```

Apply the same pattern (grants → RLS policies → transition trigger → tests) to **every** table. Specific rules:

- `enquiries`: customer INSERT/SELECT own, may UPDATE only to `cancelled` while `new`/`under_review`; assigned manager and admin SELECT; only manager/admin change status via RPC `accept_enquiry` / `decline_enquiry`; employees: no access.
- `project_financials`: SELECT for admin, the project's manager, and the owning customer (customer sees their own quote/budget only). Employees: no access.
- `project_internal_notes`, `employee_ratings`: staff-only; ratings visible to admin and the employee's manager, and the employee only if product decides so (`TODO(decision)`).
- `files`: metadata row per object. Customer sees only rows where `released_at is not null` or `uploaded_by = self`. Employees see files of projects they belong to. Manager/admin per project.
- `conversations`: two types: `customer_thread` (customer + project manager only) and `team_channel` (manager + project employees). **Customers can never read `team_channel`.**
- `time_entries`: employee INSERT/SELECT/UPDATE own only, within an editable window, hours 0 < h ≤ 24; manager SELECT for their projects.
- `reviews`: only the project's customer, only when `delivered`, unique per project.
- `notifications`: SELECT own; column grant to UPDATE `read_at` only; INSERT only by triggers/functions.
- `portfolio_items`, `services`, `categories`: `anon` and everyone SELECT where `is_published`; only admin writes.
- `contact_messages`: no client INSERT grant (Edge Function only); admin SELECT/UPDATE status.
- `audit_logs`: append-only. No UPDATE/DELETE grant to anyone, no client INSERT (triggers/functions write), admin SELECT only.
- `platform_settings`: admin only; never store secrets here.

## 4.5 Storage

- Private buckets only (`project-files`, `deliverables`, `avatars`). Path convention `{project_id}/{uuid}-{sanitized_name}`.
- Bucket config: `file_size_limit` (e.g. 25 MB) and an **allowlist** of MIME types (pdf, png, jpg, webp, zip, docx, xlsx, txt, csv). **Block SVG and HTML** (stored XSS).
- Storage RLS policies on `storage.objects` mirror `files` rules (membership by project). Customers can only read released deliverables.
- Access only by **short-lived signed URLs** (≤ 5 minutes). Serve downloads as attachments. Randomize object names. Do not trust the client-provided filename or MIME; re-check server-side.
- Optional but recommended before launch: malware scanning of uploads.

## 4.6 Audit logging

Log (actor, action, entity, entity_id, before/after diff of non-sensitive fields, ip if available, timestamp) for: login failures/successes (from Auth logs), role/status changes, staff creation, enquiry decisions, project reassignments, deliverable releases, admin reads of private conversations (via an RPC `admin_read_conversation` that writes the log row then returns data), and deletions/archives. Never log passwords, tokens, or full message bodies.

---

# PART 5 — SECURITY REQUIREMENTS MAPPED TO OWASP TOP 10:2025

| OWASP 2025 | What you must implement |
|------------|-------------------------|
| **A01 Broken Access Control** (includes SSRF, BOLA/BFLA) | RLS on every table; column grants; transition triggers; no IDOR (all lookups go through RLS, never trust a client-supplied owner id; set `customer_id`, `uploaded_by`, `author_id` from `auth.uid()` via defaults/triggers, ignore client values); object-level checks on Storage; admin cannot self-promote; no runtime-editable permission matrix (make the Roles & Permissions page a **read-only** view of the actual policy set); Edge Functions never fetch user URLs |
| **A02 Security Misconfiguration** | Security headers (Part 5.1); `anon`/`authenticated` default privileges revoked; Security Advisor shows zero warnings; no CORS wildcards; sourcemaps off in prod; remove `design/`, `.aistudio/`, `metadata.json`, dev switchers and the `/system-states` route from the production build; no verbose errors; separate dev/staging/prod Supabase projects |
| **A03 Software Supply Chain Failures** | Lockfile committed, `npm ci` in CI, pinned versions, remove unused deps (`@google/genai`, `express`, `dotenv`, anything unused), Dependabot/Renovate, `npm audit --audit-level=high` as a CI gate, gitleaks, SBOM, review new packages before adding, no `postinstall` scripts from unknown packages, 2FA on GitHub/npm/Supabase/hosting accounts, protected main branch with required reviews |
| **A04 Cryptographic Failures** | No custom crypto. Passwords are handled only by Supabase Auth (bcrypt). HTTPS-only with HSTS. No secrets in localStorage other than the Supabase session. Sensitive PII minimized |
| **A05 Injection** | supabase-js parameterized queries/RPC only; no string-built SQL; no `dangerouslySetInnerHTML`, `innerHTML`, `eval`, `new Function`; render all user text via React escaping; sanitize any rich text with DOMPurify if ever allowed; validate and length-cap all inputs |
| **A06 Insecure Design** | The workflow in 3.4 is the design. Threat-model each role hand-off; enforce state machines in the DB; rate limit and CAPTCHA public endpoints; separate confidential data into separate tables; least privilege per role; no business logic trusted from the client |
| **A07 Authentication Failures** | Supabase Auth only; email confirmation; password min length 12 and enable leaked-password protection if your plan supports it; MFA (TOTP) mandatory for manager/admin and enforced in policies via `auth.jwt()->>'aal' = 'aal2'` for admin/manager write operations; CAPTCHA on sign-up, login, reset; generic error text (no "email not found"); recovery via Supabase reset flow only; JWT expiry ≤ 1 hour, refresh-token rotation on; exact redirect-URL allowlist; deactivated users are banned in Auth **and** blocked by `is_active`; sign-out invalidates session; idle timeout in the UI |
| **A08 Software or Data Integrity Failures** | Migrations are the only way to change the schema (no dashboard edits in prod); CI builds from locked deps; Subresource Integrity if any third-party script is ever added (prefer none); signed commits optional; no unsafe deserialization of localStorage (only the Supabase session is stored) |
| **A09 Security Logging and Alerting Failures** | `audit_logs` (4.6); Supabase Auth/Postgres/Edge logs retained; alert on repeated auth failures, role changes, and spikes in 4xx/5xx; error tracking (Sentry) with PII scrubbing; a documented incident-response checklist |
| **A10 Mishandling of Exceptional Conditions** | Global React error boundary; every query/mutation handles loading, empty, **and** error states (the prototypes' state switchers become real states); fail **closed** (an error in permission/role loading shows 403/login, never the portal); Edge Functions return generic errors and never leak stack traces; DB functions use explicit `raise exception` with error codes; handle network loss and expired sessions (redirect to `/session-expired`); no empty `catch {}` blocks |

## 5.1 Security headers (set at the hosting layer)

```
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self'; style-src-attr 'unsafe-inline';
  img-src 'self' data: blob: https://<PROJECT_REF>.supabase.co; font-src 'self';
  connect-src 'self' https://<PROJECT_REF>.supabase.co wss://<PROJECT_REF>.supabase.co;
  object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; upgrade-insecure-requests
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
Cross-Origin-Opener-Policy: same-origin
```

- Self-host fonts and icons (e.g. `@fontsource/*`, `lucide-react`). Remove Google Fonts and `googleusercontent.com` hotlinks. Download any needed images into `public/` or Storage.
- If a CAPTCHA provider is added, extend `script-src`/`frame-src`/`connect-src` for that provider only, and nothing else.
- Remove `style-src-attr 'unsafe-inline'` if no inline style attributes remain.
- Ship `Cache-Control: no-store` on authenticated API responses where applicable.

## 5.2 Secrets and file hygiene

- Browser env vars: only `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY`. Anything else with `VITE_` prefix is public by definition.
- `.gitignore` must contain `.env*` (except `.env.example` with placeholders only), `supabase/.branches`, `supabase/.temp`, `*.pem`, `*.key`, `dist/`.
- Secret key, CAPTCHA secret, SMTP credentials: Supabase Edge Function secrets and CI secret store only.
- `build.sourcemap = false` for production.
- **Build guard script** (CI fails if it finds any match in `dist/`): `sb_secret_`, `service_role`, `Nexora@2026`, `-----BEGIN`, `GEMINI`, `eyJ` JWT-looking strings (allowlist the publishable key), `localhost`, `internal.nexora`.
- Run `gitleaks` on the full git history. If any real key or the demo password ever appeared in a commit, treat as compromised and rotate. Removing a file does not remove it from history.
- The hosting config must not serve dotfiles, `/supabase`, `/e2e`, `.map` files, or source folders.

---

# PART 6 — DEFINITION OF DONE (applies to every phase)

- `npm run lint`, `tsc --noEmit`, unit tests, `supabase db lint`, `supabase test db` (pgTAP), and Playwright e2e all pass.
- Every new table appears in the RLS test matrix: **role × operation (select/insert/update/delete) × owned-vs-foreign row**, asserting both allowed and denied.
- No `any` types on data returned from the database (use generated types: `supabase gen types typescript`).
- No `console.log` of user data. No TODO about security left unlisted in the PR summary.
- A short PR note: what changed, which OWASP rows it touches, what was tested, what remains.

---

# PART 7 — PHASE PROMPTS (paste one at a time)

### Phase 0 — Consolidate and clean (no new features)

> Read AGENTS.md fully. Create the monorepo layout from section 3.1. Move the five prototypes into `apps/web/src/features/{public,auth,customer,employee,manager,admin}` preserving UI and styling, with one `package.json`, one Vite config, one Tailwind setup, React Router with lazy routes. Delete: `design/` folders, `.aistudio/` folders, `metadata.json`, the GHBanner README, `bun.lock`, unused dependencies (`@google/genai`, `express`, `dotenv`, anything unused), the `GEMINI_API_KEY` env entry, `ScreenNavigator`, `StateSwitcher`, `ViewStateSwitcher`, `resetDemoData`, and the `/system-states` route. Remove every hardcoded account and password and every `localStorage` use. Replace Google Fonts and hotlinked images with self-hosted assets. Do not connect Supabase yet: contexts may temporarily return empty data. Produce a list of every screen and which entity types it needs (this becomes the data-access checklist). Run build, lint, typecheck.
>
> **Gate:** app builds; `grep -R "Nexora@2026\|localStorage\|googleusercontent\|fonts.googleapis" apps/` returns nothing; port conflicts gone.

### Phase 1 — Database schema, RLS, tests

> Using Part 4, write migrations under `supabase/migrations/` for the full schema: extensions off unless needed, enums, tables with FKs/CHECKs/indexes, the lockdown grants, `private.my_role()`, `handle_new_user`, `updated_at` triggers, RLS policies for every table and role exactly per section 4.4's rules, column grants, transition triggers for enquiries/projects/tasks/submissions, RPCs `accept_enquiry`, `decline_enquiry`, `assign_task`, `submit_work`, `review_submission`, `release_deliverable`, `admin_read_conversation`, and notification triggers. All SECURITY DEFINER functions follow 4.1 rules. Then write pgTAP tests in `supabase/tests/` for the role × operation × owned/foreign matrix, including negative cases: customer A reading customer B's enquiry, employee reading `project_financials`, employee changing `assignee_id`, customer reading `team_channel`, user updating own `role`, anon reading `contact_messages`, manager touching another manager's project, skipping a task state, customer reading unreleased files, any role calling a SECURITY DEFINER function it should not reach.
>
> **Gate:** `supabase db reset` + `supabase test db` green; `supabase db lint` clean; every table has RLS enabled (add a test that queries `pg_class.relrowsecurity` for all public tables).

### Phase 2 — Auth and unified login

> Implement `lib/supabase.ts` (publishable key only), a session provider, and a `useProfile()` hook that loads the caller's own profile. Build login, registration (customer only), email confirmation handling, forgot/reset password with Supabase's recovery flow, MFA enrollment and challenge for manager/admin, sign-out, idle timeout, `/session-expired`, `/403`, `/404`. `RequireRole` guard fails closed while the profile is loading or errored. Validate `next` redirects against same-origin relative paths for the user's own role tree. Generic error messages only. Remove all role-guessing logic. Add CAPTCHA on register/login/reset.
>
> **Gate:** e2e tests: wrong password and unknown email show the same message; customer visiting `/admin` gets 403; editing localStorage/session in DevTools does not change role or data access; deactivated user cannot sign in; manager without MFA cannot reach manager write actions.

### Phase 3 — Edge Functions

> Implement `admin-create-staff`, `admin-set-user-status`, `public-contact` per 3.5 with zod validation, caller verification, DB role re-check, AAL2 requirement for admin functions, audit logging, strict CORS, rate limiting, generic errors. Secrets only via Supabase secrets. Add Deno tests, including: customer/manager calling admin functions is rejected; admin cannot change own role; last admin cannot be demoted or banned; oversized or malformed payloads rejected.
>
> **Gate:** all function tests pass; no secret appears in code or logs.

### Phase 4 — Wire Customer and Public

> Replace mock state in `features/public` and `features/customer` with TanStack Query hooks over supabase-js: contact form (via `public-contact`), enquiry create/list/detail/follow-up/cancel, projects and tracking (customer-safe data only), messages with the manager (Realtime), released deliverables via signed URLs, uploads to Storage with MIME/size validation, reviews, notifications, profile. Remove the `age` field unless justified. Every screen implements loading, empty, and error states for real.
>
> **Gate:** e2e: customer creates an enquiry and cannot see anyone else's; cannot see unreleased files, budgets of others, or team channel.

### Phase 5 — Wire Manager

> Wire `features/manager`: assigned enquiries → accept/decline via RPC, project planning wizard, workspace, milestones, task board (valid transitions only), team (only members they manage), work reviews (approve / request changes / release deliverable), schedule, reports (scoped queries or SQL views with `security_invoker`), messages (customer thread and team channel), notifications.
>
> **Gate:** e2e covers the full hand-off 3→8 in section 3.4 across customer, manager, and employee sessions.

### Phase 6 — Wire Employee

> Wire `features/employee`: own tasks, task detail, checklist, comments, time entries, submit work with files, my projects (no budget/PII), calendar, team messages, own performance only, notifications, profile.
>
> **Gate:** e2e: employee cannot read other employees' tasks, ratings, customer contact data, or budgets; cannot change assignee or skip statuses.

### Phase 7 — Wire Admin

> Wire `features/admin`: dashboard and analytics (read-only aggregate queries or `security_invoker` views), all projects with reassign/archive, enquiry oversight and reassignment, people management via Edge Functions, portfolio/categories/services CRUD, activity logs, settings. Convert Roles & Permissions to a **read-only** display (no `togglePermission`). Admin conversation reads go through `admin_read_conversation` so they are audited.
>
> **Gate:** e2e: admin cannot edit permissions, cannot self-demote, cannot impersonate; every admin write appears in `audit_logs`.

### Phase 8 — Hardening and release gates

> Add security headers config for the chosen host per 5.1; disable sourcemaps; add the dist build-guard script from 5.2; CI pipeline (lint, typecheck, unit, pgTAP, e2e, `npm audit`, gitleaks, Semgrep, build guard); Dependabot/Renovate; error boundary and Sentry with PII scrubbing; `SECURITY.md` and an incident checklist; `.env.example` with placeholders only; README with setup. Then perform a self-audit: walk OWASP Top 10:2025 row by row, link the file/test that covers each, and list any gap honestly.
>
> **Gate:** CI green; the audit table is complete; no open Critical/High findings.

### Phase 9 — Independent verification (do not skip)

> Produce a test report: for every role, list every endpoint/table/function/route it can reach and every one it cannot, generated from the real policies (not from memory). Attempt these attacks against a local stack and record results: IDOR by swapping UUIDs, role escalation by editing JWT/localStorage/`user_metadata`, calling RPCs directly with the publishable key, uploading SVG/HTML/oversized files, XSS payloads in every text field, open-redirect via `next`, mass-assignment on insert/update (extra columns), replaying a deactivated user's old token, reading Storage paths by guessing names.

---

# PART 8 — MANUAL STEPS (you, in the Supabase / hosting dashboards)

1. Create **separate** Supabase projects for dev and prod. Do not reuse any credential from the prototypes.
2. Auth settings: disable anything you do not use; require email confirmation; min password length 12 and leaked-password protection if your plan allows; enable TOTP MFA; turn on CAPTCHA; JWT expiry ≤ 1 hour; refresh token rotation on; set Site URL and an **exact** redirect-URL allowlist (no wildcards, no localhost in prod); configure custom SMTP with SPF/DKIM/DMARC.
3. API keys: create the publishable and secret keys; put only the publishable key in the frontend env. Store the secret key only as an Edge Function / CI secret. If any key was ever pasted into chat, a file, or git, rotate it.
4. Create the first admin yourself (invite via dashboard or one-off SQL), enroll MFA immediately, then lock the process: staff accounts afterwards only via `admin-create-staff`.
5. Run **Security Advisor** and **Performance Advisor** in the dashboard and fix everything flagged. Confirm RLS is on for every table.
6. Turn on database backups (and point-in-time recovery for production), and test a restore once.
7. Enable 2FA on GitHub, Supabase, hosting, npm, and your email. Protect `main` with required PR review and passing CI.
8. Before real customer data goes in: have someone independent (or a paid penetration test) review the RLS policies and Edge Functions. Automated tools and AI agents do not replace this.
9. Publish a privacy policy and terms, and check the data-protection rules that apply to you for retention, deletion and export of customer data.

---

# PART 9 — CODEX WORKFLOW TIPS

- Install the Codex IDE extension in VS Code (or Cursor). Keep **approvals on** and the sandbox in **workspace-write**, not full access. The agent should not hold production credentials.
- Work in a git branch per phase. Read every diff, especially SQL and anything touching auth.
- Never paste real keys into prompts. Use `.env.local` (gitignored) for local values.
- After each phase say: "List what you verified, what you could not verify, and any assumption you made."
- If Codex proposes disabling RLS, using the secret key in the browser, trusting a client-sent role, or "temporarily" opening a policy: reject it.
