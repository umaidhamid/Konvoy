# Konvoy

**Konvoy is a workspace for the config files your projects depend on but git leaves out:** `.env` files, Docker configs, editor settings, CI files, and the like. Store them encrypted, keep a short version history, share them with teammates file by file, and sync them from a web dashboard or from the terminal with the `konvoy` CLI.

> **Why "Konvoy"?** A convoy is a group of vehicles that travels together and arrives together, with nothing left behind. Your project's config files work the same way: they move as one synced unit across machines and teammates instead of scattering. The K is just the brand spelling.

---

## What's in this repo

| Folder | What it is |
|---|---|
| [`backend/`](backend/) | REST API: Express 5, TypeScript, MongoDB (Mongoose) |
| [`frontend/`](frontend/) | Web app: Next.js 16 (App Router), React 19, Tailwind CSS 4. Includes the marketing site, user dashboard, and admin panel |
| [`cli/`](cli/) | `konvoy` command-line tool (published to npm as `konvoy-cli`). Full docs in [`cli/README.md`](cli/README.md) |
| [`CHANGELOG.md`](CHANGELOG.md) | Release notes for the platform |

---

## Features

### Projects & files
- **Projects** group the config files for an app. Create them from scratch or from a **template** (Environment Variables, Docker, ESLint + Prettier, GitHub Actions CI, TypeScript, Next.js).
- **Web IDE**: a Monaco-based editor with syntax highlighting, used to create, edit, rename, and delete files in the browser.
- **Encryption at rest**: every file is encrypted with AES-256-GCM before it reaches the database.
- **Version history**: the two most recent previous versions of each file are kept. You can compare any of them with the current version in a side-by-side or inline diff and restore it with one click.
- **Activity feed** per project: created, updated, members added/removed/left, files created/renamed/deleted/restored. Entries expire after 90 days.
- **Pin** favourite projects, and **search** across projects and files.

### Team sharing
- Each project has one **owner** and any number of **members**. Owners invite people by email, and access takes effect immediately.
- **File-scoped access** (through the CLI): limit a member to specific files. Files outside their scope behave as if they don't exist.
- Members can leave a project. Owners can remove members or delete the project.

### One-time secrets
- Share a password or API key through a link that **expires**, optionally has a **view limit**, a **passphrase** (locked after 5 wrong attempts), or a **sign-in requirement**.
- Peek at a link without using up a view, burn it manually, revoke it, extend it, or recreate it. A view log shows when it was opened. You can export your secrets list as CSV.

### DevOps tools
- **Diff Share**: paste two blocks of text and get a read-only, shareable diff link. Viewers don't need an account.
- **Env Drift Check**: compare two files in a project (e.g. `.env.staging` vs `.env.production`) to see keys missing from either side and keys whose values differ. Values stay hidden until you reveal them.
- **AWS Parameter Store push**: push a `KEY=VALUE` file into AWS SSM Parameter Store as `SecureString` or `String` parameters. Credentials are used for that one request and are never stored.

### Account & security
- Email verification, password reset, and a **recovery code** for account recovery.
- Change email (confirmed by email), change password, and upload an avatar (Cloudinary).
- **Session management**: see every device you're signed in on, revoke one, or revoke all of them.
- Short-lived JWT access tokens and refresh tokens in httpOnly cookies. Login is rate-limited (10 attempts per 15 minutes per IP).
- **Data export**: download everything Konvoy stores about you.
- Unverified accounts are deleted automatically after 7 days by a daily background job.

### Plans, referrals & community
- **Plans** limit file size, project count, total storage, and members per project. Without an assigned plan, the defaults are 2 MB per file, 20 projects, 500 MB of storage, and 5 members per project.
- **Referrals**: each user gets a referral code and earns bonus storage for every signup (500 MB by default, adjustable by an admin).
- **Notifications**: an in-app bell for invites, storage grants, broadcasts, and similar events.
- **Feature requests**: users submit ideas and vote on them, and admins set their status.
- Contact form, pricing page, in-app guide, and documentation page.

### Admin panel (`/dashboard/admin`)
- Overview stats.
- **Users**: search, CSV export, deactivate (single or bulk), change role (`user` / `moderator` / `admin`), assign plans, grant bonus storage.
- **Projects**: search, CSV export, delete (single or bulk).
- **Plans**: create, edit, and delete pricing plans and their limits.
- **Broadcast**: send a notification to all users, verified users only, or users on a specific plan.
- **Contact inbox**, **audit logs** of admin actions, and **app settings** (e.g. referral reward size).

---

## Tech stack

| Layer | Tools |
|---|---|
| Backend | Node.js, Express 5, TypeScript, Mongoose 9 / MongoDB, Zod, JSON Web Tokens, bcrypt, node-cron, Multer, Morgan |
| Integrations | Resend (email), Cloudinary (avatars), AWS SDK v3 (SSM Parameter Store) |
| Frontend | Next.js 16, React 19, Tailwind CSS 4, shadcn/Radix UI, TanStack Query, Axios, Monaco Editor, Framer Motion, Sonner, Lucide icons |
| CLI | Node.js, TypeScript, Commander, Inquirer, Axios, Chalk, Ora, Conf |

---

## Getting started

### Prerequisites
- Node.js 20 or newer
- A MongoDB database (local or MongoDB Atlas)
- A [Resend](https://resend.com) API key (for verification and notification emails)
- A [Cloudinary](https://cloudinary.com) account (for avatars)

### 1. Install dependencies

```bash
npm install                 # root: installs `concurrently`, used by `npm run dev`
cd backend  && npm install
cd ../frontend && npm install
cd ../cli && npm install    # only if you're working on the CLI
```

### 2. Configure the backend

Copy [`backend/.env.example`](backend/.env.example) to `backend/.env` and fill it in. The server refuses to start if any of these variables are missing.

| Variable | Purpose |
|---|---|
| `PORT` | API port (default `5000`) |
| `MONGO_URI` | MongoDB connection string |
| `ACCESS_TOKEN_SECRET`, `REFRESH_TOKEN_SECRET` | Secrets used to sign JWTs. Use long random strings |
| `ACCESS_TOKEN_EXPIRES_IN`, `REFRESH_TOKEN_EXPIRES_IN` | JWT lifetimes, e.g. `1d`, `7d` |
| `ACCESS_TOKEN_MAX_AGE`, `REFRESH_TOKEN_MAX_AGE` | Cookie lifetimes, e.g. `24h`, `7d` |
| `SESSION_EXPIRES_MS` | Server-side session lifetime, e.g. `7d` |
| `FRONTEND_URL` | Web app origin, used for CORS and links in emails (`http://localhost:3000`) |
| `FILE_ENCRYPTION_KEY` | **64 hex characters (32 bytes)** used to encrypt files. Keep it safe: if you lose it, stored files can't be decrypted |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Avatar uploads |
| `RESEND_API_KEY`, `RESEND_FROM_EMAIL` | Sending email |
| `REPLY_TO_EMAIL`, `CONTACT_EMAIL` | Reply-to address, and the inbox that receives contact-form messages |

Generate an encryption key:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 3. Configure the frontend

Create `frontend/.env.local`:

```bash
NEXT_PUBLIC_BACKEND_URL=http://localhost:5000/api/v1
```

### 4. Run it

From the repo root, start both apps together:

```bash
npm run dev
```

- Web app: http://localhost:3000
- API: http://localhost:5000/api/v1 (health check: `GET /api/v1/health`)

Or run them separately with `npm run backend` and `npm run frontend`.

To get admin access, set `role: "admin"` on your user document in MongoDB. After that, the admin panel appears at `/dashboard/admin`.

### Production builds

```bash
cd backend  && npm run build && npm start      # compiles to backend/dist
cd frontend && npm run build && npm start
```

---

## The CLI

```bash
npm install -g konvoy-cli
konvoy login
```

| Command | What it does |
|---|---|
| `konvoy login` | Sign in and save your session locally |
| `konvoy status` | Check whether you're online and your token is valid |
| `konvoy init` | Create a new project |
| `konvoy add` | Pick specific files from the current folder and upload them |
| `konvoy push` | Upload every file in the current folder |
| `konvoy pull` | Download a whole project or a single file |
| `konvoy share` | Invite a teammate by email, to the whole project or to specific files |
| `konvoy leave` | Leave a project you're a member of |
| `konvoy delete-project` | Permanently delete a project you own |
| `konvoy delete-file` | Permanently delete files from a project |

Scans skip `node_modules`, `.git`, build folders, binary files, files over 2 MB, and files named exactly `.env`.

> The CLI currently talks to `http://localhost:5000/api/v1`, which is hardcoded in [`cli/src/prompts/login.ts`](cli/src/prompts/login.ts). Change it there before pointing the CLI at a deployed API.

To develop the CLI: `cd cli && npm run dev -- <command>`, or `npm run build` and then `npm link` to use your local build as `konvoy`.

---

## API overview

Every route is under `/api/v1`. Routes that need authentication read the JWT from cookies.

| Prefix | Covers |
|---|---|
| `/auth` | Register, login, logout, refresh, verify, password reset, recovery, profile, avatar, email change, sessions |
| `/projects` | Create/list/update/delete projects, members, leave, pin, team, activity |
| `/projectfile` | File CRUD, version history, restore |
| `/secrets` | One-time secret links: create, peek, reveal, burn, extend, recreate, CSV export |
| `/diff-shares` | Shareable diffs |
| `/env-drift` | Compare two env files |
| `/aws-push` | Push a file to AWS SSM Parameter Store |
| `/search` | Search projects and files |
| `/notifications` | List, mark read, delete |
| `/plans` | Public plans and the current user's plan |
| `/referrals` | Current user's referral code and stats |
| `/feature-requests` | Submit, vote, set status (admin) |
| `/data-export` | Download all of your data |
| `/contact` | Contact form |
| `/admin` | Stats, users, projects, plans, broadcast, contact inbox, logs, settings (admin only) |

---

## Project layout

```
backend/src/
  app.ts, server.ts      Express app and startup (connects to the DB, schedules jobs)
  config.ts              Validates and exposes environment variables
  models/                Mongoose schemas (users, projects, files, secrets, plans, ...)
  services/<feature>/    One folder per feature: *.routes.ts, *.controller.ts, *.service.ts
  middlewares/           Auth, admin, rate limiting, validation, uploads
  validations/           Zod schemas for request bodies
  jobs/                  Cron jobs (cleanup of unverified users)
  scripts/               One-off maintenance scripts (e.g. backfillFileSizes.ts)
  utils/                 Encryption, JWT, email, password hashing, errors, ...

frontend/
  app/                   Next.js routes: marketing pages, auth, /dashboard, /dashboard/admin, public share pages
  components/            UI, grouped by area (admin, auth, client, ui)
  services/, types/      API clients and TypeScript types, one per backend feature
  lib/, hooks/, context/, providers/   Shared helpers, auth context, React Query provider

cli/src/
  index.ts               Command definitions
  commands/              One file per command
  services/              API client, auth/token storage, file walking
```

---

## Known limitations

- The CLI's API URL is hardcoded to localhost (see above).
- File-scoped member access can only be set from the CLI. The web Share modal grants access to the whole project.
- A file-scoped member can still create new files outside their scope.
- The CLI's `.env` exclusion only matches a file named exactly `.env`, so a file such as `prod.env` *will* be uploaded.
- There is no `konvoy logout` yet.
