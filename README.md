# OpportunityX 2.0 — local development

## Quickest start (Windows)
1. Start Docker Desktop and wait for "Engine running".
2. Double-click **START-HERE.bat** (it handles the PowerShell "not digitally signed" error itself, builds the backend, loads the 7 real listings and opens the app).
3. Register and verify a student account in the app, then double-click **MAKE-ADMIN.bat**, enter that email, sign out and sign in. Admin review appears in the sidebar.
Your database lives in a Docker volume, so it is kept when you unzip a newer version into another folder.

OpportunityX is a Next.js frontend with a Java 17 / Spring Boot API and MySQL database.

## Requirements
- Windows 10/11
- Node.js 20.9+ (Node 22 is suitable)
- npm or pnpm for the frontend
- Docker Desktop with Docker Compose for the API and MySQL
- An AI Gateway API key for AI-assisted analysis (`AI_GATEWAY_API_KEY`)

## Which folder runs what?
- **Project root (`v0-project`)**: Next.js frontend. Run `npm run dev` or `pnpm dev` here.
- **`backend` folder**: Java Spring Boot API. Do not run `npm run dev` here. Run `.\start-backend.ps1` from the project root.

## 1. Install frontend dependencies
Open PowerShell in the project root:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
npm install
```

Or use `pnpm install`. The included `start-frontend.ps1` supports either pnpm or npm and installs dependencies if `node_modules` is missing.

## 2. Configure the frontend

```powershell
Copy-Item .env.local.example .env.local
notepad .env.local
```

Add your AI Gateway key to `AI_GATEWAY_API_KEY`. Keep `.env.local` private. AI analysis requires this key; ordinary login, profile, opportunity, and application features do not.

## 3. Install and start Docker Desktop
Install Docker Desktop from [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/), start it, and wait until its engine is running.

**Low-disk warning:** earlier logs showed only about 1.49 GB free on C:. Before building Docker images, move Docker Desktop's disk image location to D: in **Settings → Resources → Advanced → Disk image location**, or free at least 5 GB on C:. Do not delete application folders or WSL distributions to make room without checking what they contain.

## 4. Start the backend and database
Run from the project root in a separate PowerShell terminal:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
Copy-Item backend\.env.example backend\.env -Force
.\start-backend.ps1
```

The script checks Docker, starts MySQL and Spring Boot in the background, and waits for `http://localhost:8080/actuator/health`. It prints container logs if startup fails.

To view logs or stop services without deleting the database volume:

```powershell
.\backend-logs.ps1
.\stop-backend.ps1
```

## 5. Start the frontend
In another PowerShell terminal, from the project root:

```powershell
.\start-frontend.ps1
```

Or run `npm run dev` from the project root. Open `http://localhost:3000`.

To open two terminals automatically, run `.\start-all.ps1` from the project root after Docker Desktop is running.

## 6. Automated checks
Run the frontend guardrail tests from the project root:
```powershell
npm test
```
The backend Docker build runs the JUnit tests in `backend/src/test` before packaging the API. After both servers are running, use `.	est-opportunityx-regression.ps1` for read-only health, public-feed, proxy, and frontend-test checks. These checks do not replace a full browser-to-database acceptance test.

## 7. Local test flow
1. Register a student account.
2. The local Docker profile returns a verification-token preview in the signup response; paste it into the email verification form.
3. Sign in and complete the student profile.
4. Submit an opportunity. It is saved as `UNREVIEWED` until an admin reviews its evidence.
5. Public sign-up always creates a `STUDENT` account. Admin privileges are never granted by registering a particular email. To provision an administrator locally, first register and verify the intended account, then open the MySQL shell:
   ```powershell
   docker exec -it opportunityx-mysql mysql -uopportunityx -p opportunityx
   ```
   Enter the `MYSQL_PASSWORD` from `backend/.env`, then run:
   ```sql
   UPDATE users SET role='ADMIN' WHERE email='your-admin-email@example.com' AND email_verified=TRUE;
   ```
   Confirm exactly one row was updated. Keep admin credentials private.
6. Admin review requires an HTTPS source, a checked-source confirmation, and a specific evidence note. If automatic phrase checks flag payment/guarantee/credential language, the admin must review those signals and document the decision. Only admin-reviewed listings with a recorded source check and a future/no deadline appear in the public feed. This is an evidence review—not employer verification or a guarantee.
7. Add `AI_GATEWAY_API_KEY` to `.env.local` and restart the frontend to run AI-assisted analysis. The server-side decision gate can downgrade model recommendations; AI cannot override an unreviewed/stale listing.

For a precise change log and validation limitations, see `OPPORTUNITYX-AUDIT-CHANGES.md`.

## Current implementation status
Implemented:
- Student registration, password hashing, local email-verification token flow, login session, logout, and CSRF protection.
- Student profile editing for education, skills, interests, and career goal.
- Opportunity listing, authenticated opportunity submission, saving/unsaving.
- Admin workspace (sidebar: Admin review): review queue, add a listing from an official source (draft or publish with an evidence note), CSV / spreadsheet bulk import as drafts, and a guide to official sources. See `DATA-SOURCES.md`.
- Apply workspace (pre-apply checks, category checklist, official-site hand-off, confirm as applied) and application tracker with notes, reference number, follow-up date and reminders. See `APPLY-FLOW.md`.
- Rule-based decision support with a fail-closed recommendation gate. Skill matching is exact text overlap, not semantic assessment or proof of proficiency; value scoring is heuristic.
- Public opportunity feed excludes unreviewed, rejected, and expired listings. Submissions are de-duplicated and limited to five per user per day. Intake phrase checks flag explicit upfront-payment, guaranteed-selection, credential-request, and payment-pressure language for human review; they are not automated fraud verdicts.
- Admin review requires a manually checked HTTPS source and a specific evidence note; the status means admin evidence review only, not verified employer identity.
- AI decision-support endpoint and persisted AI reports (requires AI Gateway credentials).
- Admin opportunity review queue and audit-event write.
- Side-by-side opportunity comparison for up to three listings, showing stored source, freshness, eligibility fields, fees, skills, and risk flags without inventing missing values.
- Windows startup, log, and stop scripts for the local Docker Compose stack.

Not implemented yet:
- Resume upload, PDF parsing, extracted-profile preview and student approval.
- Full seven-step onboarding, including structured skill levels, project evidence and persisted preferences.
- Automated opportunity crawling, duplicate ingestion and source-change monitoring.
- Scheduled deadline notifications and notification preferences/delivery history.
- Advanced comparison scoring (profile-aware eligibility, normalized benefit/value scoring, and saved comparison sets). The current comparison workspace is a factual field-by-field view only.
- Password recovery, resend-verification workflow and production rate limiting.
- Production-grade email delivery unless SMTP is configured.
- Full automated browser-to-database end-to-end tests, automated employer-domain verification, crawling, source monitoring, and external fraud intelligence. Current automated tests cover decision guardrails and intake phrase flags, not the complete deployed stack.

The dashboard does not fabricate sample employers or opportunities. If the API is unavailable, the live feed stays empty and shows an error. Actual public opportunities appear only after the admin evidence-review gate. An HTTPS URL, admin review, freshness timestamp, or AI score is not proof of employer legitimacy; users must independently confirm the role, terms, and application channel with the organization.

## Documentation
- `docs/OpportunityX-Project-Report.docx` (and `.pdf`): full mini-project report.
- `PROJECT-EXPLANATION-HINGLISH.md`: one-page why / source / unique summary.
- `docs/PRESENTATION-SCRIPT-HINGLISH.md`: speaking script, demo order and viva answers.
- `VERIFIED-LISTINGS.md`: proof for the 7 real listings and the candidates rejected.
- Load real data with `.\seed-real-data.ps1`.

## Troubleshooting
- `ECONNREFUSED localhost:8080`: the frontend is running but the Spring Boot API is not. Start Docker Desktop and run `.\start-backend.ps1` from the project root.
- `docker is not recognized`: install Docker Desktop, reopen PowerShell, and check `docker --version`.
- Docker CLI exists but engine is stopped: open Docker Desktop and wait for its engine to start.
- API startup failure: run `.\backend-logs.ps1` from the project root.
- AI analysis says it is not configured: add `AI_GATEWAY_API_KEY` to `.env.local`, then restart the frontend.
- `EPERM` under `C:\Program Files\nodejs`: use `.\install-pnpm-on-d.ps1` rather than `corepack enable`.
#   o p p o r t u n i t y x  
 