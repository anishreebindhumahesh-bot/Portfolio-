# Anishree T.M — Full-stack Portfolio

A responsive personal portfolio with:
- Professional single-page frontend
- Node.js + Express backend
- Private admin login using server-side sessions and bcrypt password hashing
- Public profile API and searchable profile-details API
- Keyword expansion using an editable synonym dictionary
- Responsive mobile navigation and interactive search

## 1. Run locally

Install Node.js 18+ from https://nodejs.org.

```bash
npm install
cp .env.example .env
```

Create a bcrypt password hash (replace `YOUR_PASSWORD` with a strong password):

```bash
node -e "require('bcryptjs').hash('YOUR_PASSWORD', 12).then(console.log)"
```

Copy the printed hash into `.env` as `ADMIN_PASSWORD_HASH`. Also set a long random `SESSION_SECRET`, and choose your `ADMIN_USERNAME`.

Start the app:

```bash
npm start
```

Open http://localhost:3000

## 2. Login

Click **Admin login** in the navigation. Use the username and password you configured in `.env`.
The private dashboard is at `/admin.html`; its data endpoint is protected by a server-side session.

There is no public registration route. Do not add public sign-up unless you have a real need for it.

## 3. API routes

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/health` | Health check |
| GET | `/api/profile` | Public structured portfolio profile |
| GET | `/api/profile/details` | Flattened individual profile fields |
| GET | `/api/search?q=python` | Search with synonym expansion |
| POST | `/api/auth/login` | Admin login |
| POST | `/api/auth/logout` | End admin session |
| GET | `/api/auth/status` | Check login status |
| GET | `/api/admin/profile` | Protected profile data (admin only) |

Example:
`/api/search?q=programmer` can match Python Developer details because the synonym map connects programmer and developer.

## 4. Editing your portfolio

Edit the `profile` object and `synonymMap` near the top of `server.js`.
Edit visual sections in `public/index.html` and styles in `public/styles.css`.
Only publish contact details you are comfortable making public. This template uses city-level location rather than the full residential address from the source CV.

## 5. Deploy and get a public website URL

You need to deploy this project to a Node.js host to receive a live URL. Common options:
- Render: https://render.com/
- Railway: https://railway.com/
- Replit: https://replit.com/

Create a new Node web service from this project/repository. Build command: `npm install`; start command: `npm start`.
Add the environment variables from `.env.example` in the host dashboard. Set `NODE_ENV=production`, a strong `SESSION_SECRET`, `ADMIN_USERNAME`, and `ADMIN_PASSWORD_HASH`. Use HTTPS. For production with multiple instances, replace Express's default in-memory session store with a persistent session store (for example, Redis or a compatible database-backed store).

This source bundle is not itself hosted, so it does not yet have a public live URL.

## Privacy and accuracy notes

- The source CV did not provide project repository URLs, project metrics, or detailed implementation stacks. Those have not been invented.
- The residential street address is not displayed; only Coimbatore, Tamil Nadu, India is shown.
- The synonym search is a curated keyword-expansion feature, not a general-purpose AI language model. Extend `synonymMap` as needed.
- The CV lists Google AI Professional Certificate. Confirm its completion/status before publishing if it is still in progress.
