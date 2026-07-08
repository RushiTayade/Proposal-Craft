# ProposalCraft — Phase 1 + 2 + 3 + 4

An AI proposal-writing assistant: paste a client brief (or upload a PDF),
get a streamed, structured business proposal (exec summary, scope,
timeline, INR pricing table, terms), saved and versioned per proposal.

**Phase 1** (core loop): auth, proposal CRUD, streaming generation with one
hardcoded prompt template, DB storage, and a dashboard.

**Phase 2**: thumbs up/down feedback on each generated version, one-click
PDF export (with proper ₹ rupee glyph support via a bundled Unicode font),
and proper Next.js error/loading boundaries.

**Phase 3**: upload a PDF/txt brief instead of pasting text, per-user usage
quotas (free plan capped, enforced server-side before any LLM call is
made), and Razorpay subscriptions to upgrade to an unlimited Pro plan.

**Phase 4** (this build adds): team workspaces with owner/editor/viewer
roles so proposals can be shared, an admin stats dashboard, a prompt
versioning UI (create/activate template versions without touching code),
per-hour rate limiting on generation independent of the monthly quota, and
monitoring (Sentry + structured logging + a health-check endpoint).

## Stack

- **Backend**: Django + Django REST Framework + SimpleJWT, with one plain
  async Django view (outside DRF) handling the SSE streaming endpoint.
- **Frontend**: Next.js 14 (App Router) + TypeScript + Tailwind.
- **DB**: SQLite for local dev (zero setup), Postgres in production via
  `DATABASE_URL`.
- **AI**: OpenAI (`gpt-4o-mini`) or Anthropic (`claude-haiku-4-5`) —
  switch with one env var.

## Running locally

### 1. Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # venv\Scripts\activate on Windows
pip install -r requirements.txt
cp .env.example .env            # then edit .env: add OPENAI_API_KEY or ANTHROPIC_API_KEY
python manage.py migrate        # also seeds the one active PromptTemplate
python manage.py createsuperuser  # optional, for /admin/
python manage.py runserver 8000
```

The API is now at `http://localhost:8000`. Key endpoints:

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/auth/register/` | Create a user, returns JWTs |
| POST | `/api/auth/login/` | Get JWTs |
| POST | `/api/auth/refresh/` | Refresh access token |
| GET/POST | `/api/proposals/` | List / create proposals |
| GET | `/api/proposals/<id>/` | Proposal detail + versions |
| POST | `/api/proposals/<id>/generate/` | SSE stream: generates and saves a new version |
| PATCH | `/api/proposals/<id>/versions/<version_id>/feedback/` | Set feedback to `"up"`, `"down"`, or `""` |
| GET | `/api/proposals/<id>/versions/<version_id>/pdf/` | Download that version as a PDF |
| GET | `/api/billing/usage/` | Current plan, generations used, remaining |
| POST | `/api/billing/subscribe/` | Starts a Razorpay Pro subscription, returns checkout details |
| POST | `/api/billing/verify/` | Verifies a completed Razorpay payment, activates Pro |
| POST | `/api/billing/cancel/` | Cancels the Pro subscription, reverts to free |
| POST | `/api/billing/webhook/` | Razorpay server-to-server webhook (source of truth) |
| GET/POST | `/api/teams/organizations/` | List / create workspaces |
| GET | `/api/teams/organizations/<id>/` | Workspace detail + members |
| GET/POST | `/api/teams/organizations/<id>/members/` | List / add members |
| PATCH/DELETE | `/api/teams/organizations/<id>/members/<user_id>/` | Change role / remove member |
| GET | `/api/ops/health/` | Health check (unauthenticated, for uptime monitors) |
| GET | `/api/ops/admin-stats/` | Aggregate usage stats (staff only) |
| GET/POST | `/api/prompt-templates/` | List / create prompt versions (staff only) |
| POST | `/api/prompt-templates/<id>/activate/` | Make this version live (staff only) |

### 2. Frontend

```bash
cd frontend
npm install
cp .env.local.example .env.local   # NEXT_PUBLIC_API_URL=http://localhost:8000
npm run dev
```

Visit `http://localhost:3000` → register → create a proposal → watch it
stream in on the proposal page.

## Notes on the streaming endpoint

Django REST Framework's `APIView` doesn't play well with async generators
and Server-Sent Events, so `proposals/streaming.py` is a plain **async
Django view** that:

1. Validates the same JWT SimpleJWT issues elsewhere (manually, since it's
   outside DRF).
2. Loads the proposal and the currently active `PromptTemplate`.
3. Streams tokens from OpenAI or Anthropic as SSE `data: {...}` lines.
4. On completion, saves a new `ProposalVersion` row and emits a final
   `{"done": true, "version_id": ...}` event.

The frontend (`lib/api.ts`) consumes this with a manual `fetch` +
`ReadableStream` reader rather than `EventSource`, because `EventSource`
can't send the `Authorization` header this endpoint needs.

## Deploying

- **Backend** → Railway or Render. Both run Django fine via
  `gunicorn proposalcraft.wsgi` for the regular API, but the streaming
  view needs an **ASGI** server — use
  `uvicorn proposalcraft.asgi:application --host 0.0.0.0 --port $PORT`
  as the start command instead. Add a Postgres addon; it injects
  `DATABASE_URL` automatically. Note: uploaded brief files
  (`Proposal.brief_file`) are saved to local disk by default, which is
  **ephemeral** on Railway/Render — fine for demoing, but swap
  `STORAGES["default"]` for `django-storages` + S3 before relying on
  uploaded files surviving a redeploy (you've already done this pattern
  for VCS).
- **Frontend** → Vercel. Set `NEXT_PUBLIC_API_URL` to your deployed
  backend URL, and add that same frontend domain to `CORS_ALLOWED_ORIGINS`
  and `DJANGO_ALLOWED_HOSTS` in the backend's environment.

## Setting up Razorpay (for Pro subscriptions)

1. Create a [Razorpay](https://razorpay.com) test account.
2. In the dashboard, create a **Plan** (Subscriptions → Plans) — e.g.
   "ProposalCraft Pro", ₹999/month. Copy its `plan_id`.
3. Get your test **Key ID** and **Key Secret** from Settings → API Keys.
4. Set up a **webhook** (Settings → Webhooks) pointing at
   `https://<your-backend-domain>/api/billing/webhook/`, subscribed to at
   least `subscription.activated`, `subscription.charged`,
   `subscription.cancelled`, `subscription.completed`. Copy the webhook
   secret.
5. Put all four values in `backend/.env` (`RAZORPAY_KEY_ID`,
   `RAZORPAY_KEY_SECRET`, `RAZORPAY_PLAN_ID_PRO`, `RAZORPAY_WEBHOOK_SECRET`).

The webhook is the real source of truth for subscription state — the
`/verify/` endpoint the frontend calls right after checkout is just a UX
shortcut so the UI updates instantly instead of waiting on the webhook.

## Usage quotas

Free-plan users get 5 generations per rolling 30-day window
(`billing/models.py::PLAN_LIMITS`). The check happens in the streaming
view *before* any request goes to the LLM provider, so an exhausted quota
costs nothing. Every new user gets a free `Subscription` row automatically
via a `post_save` signal (`billing/signals.py`).

## PDF export notes

`proposals/pdf.py` renders a version's markdown content to PDF with a
hand-rolled (small, deliberately simple) markdown parser: `##`/`#`
headings, `- `/`* ` bullets, `**bold**`/`*italic*` inline markup, and
pipe (`|`) tables become real ReportLab tables. It uses a bundled
DejaVuSans TTF (`proposals/fonts/`) rather than relying on the system
having it installed, since ReportLab's built-in fonts don't include the ₹
glyph — ProposalCraft's Indian pricing tables would otherwise render a
blank box or `?` for the rupee symbol. If you deploy in a very stripped
container image, no extra `apt install` is needed — the fonts ship in the
repo.

## File upload notes

`proposals/utils.py` extracts text from an uploaded PDF or `.txt` brief
using `pypdf`. Password-protected PDFs and scanned PDFs with no text
layer are rejected with a clear message rather than silently producing an
empty brief. The original file is also kept (`Proposal.brief_file`) so
you can go back and check it against what the AI generated.

## Team workspaces

`teams/` holds `Organization` and `Membership` (role: owner/editor/viewer).
A `Proposal` optionally belongs to an organization (`Proposal.organization`,
null = personal). Role enforcement happens in two places that need to stay
in sync if you extend this:

- `proposals/views.py::IsOwnerOrOrgEditor` — a DRF object-permission class.
  It deliberately runs via `has_object_permission` (called during
  `get_object()`, before serializer validation) so a viewer gets a clean
  403 instead of a confusing 400 about unrelated fields.
- `proposals/streaming.py` — the generation endpoint sits outside DRF, so
  it repeats the same `can_edit()` check manually before starting a
  generation.

Viewers can read everything (including PDF export) but can't create, edit,
delete, generate, or leave feedback. Only owners can manage membership.

## Admin dashboard & prompt versioning

`/api/ops/admin-stats/` and `/api/prompt-templates/` are both gated by
`IsAdminUser` (Django's `is_staff` flag) — promote a user via
`python manage.py shell` (`user.is_staff = True; user.save()`) or the
Django admin. The frontend's `/admin` and `/admin/prompts` pages check
`is_staff` from `/api/auth/me/` and redirect non-staff users away.

Creating a new prompt template version never makes it live — `is_active`
stays `False` until you explicitly call `/activate/`, so a bad prompt
can't reach production proposals by accident.

## Rate limiting

Two independent limits now apply to generation:

1. **Usage quota** (`billing/models.py`) — monthly, plan-based, this is
   what "upgrade to Pro" removes.
2. **Rate limit** (`RATE_LIMIT_GENERATIONS_PER_HOUR`, default 20/hour) —
   applies regardless of plan, using Django's cache framework. This exists
   purely to stop a runaway script from hammering the LLM provider; it's
   not something a legitimate user should ever hit.

The rate limiter uses `LocMemCache` by default, which is **per-process** —
fine for local dev or a single instance, but won't share state across
multiple Railway/Render dynos. Swap in `django-redis` before scaling
horizontally, or the limit effectively multiplies by instance count.

## Monitoring

- `SENTRY_DSN` env var (unset by default) turns on Sentry error tracking
  via `sentry-sdk`'s Django integration. Leave it blank locally.
- `LOGGING` in `settings.py` sends structured logs to stdout — quota
  rejections, rate-limit rejections, and generation failures are logged at
  INFO/WARNING/ERROR respectively, so they're visible in Railway/Render
  logs even without Sentry configured.
- `/api/ops/health/` checks actual DB connectivity (not just process
  liveness) — point Railway/Render's health check at this.

## What's next (Phase 5+)

- API keys for programmatic access
- Email notifications (proposal ready, quota warnings) via
  `django-apscheduler`, matching the pattern already used in VCS/SMS
- Evaluation dashboard comparing prompt versions' feedback scores head-to-head
