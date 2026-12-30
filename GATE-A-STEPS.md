# IGT Services — Gate A: GitHub Launch Kit
**Prepared 2026-12-30. Dion's hands on every upload, one step at a time.
Same path as Orca File — with one difference: IGT is a public service,
so once live, this one we promote.**

## What's in this kit
- `index.html` — the whole IGT Services page in ONE self-contained
  file (24 KB, light and fast). All 5 packages, prices, FAQ, and the
  email intake are inside it. No Optimism AI / HearSafe / LumaPen
  named anywhere — checked.
- `README.md` — the repo front door.
- This sheet — steps + decisions + the road after Gate A.

## Why Gate A already works as a real service
Unlike Orca File, IGT needs no backend to take its first client.
Every "Start" button leads to the email section, and the address on
the page (fatalkarmarecords@gmail.com) is live intake today.
Accounts, dashboards, and payments come later, gate by gate.

## Decision 1 — Repo name (Dion picks)
Recommended: **`igt-services`** → live at
`https://iamdionset.github.io/igt-services/`

## Decision 2 — Public repo
GitHub Pages needs a **public** repo on the free plan. Public is
right here — this page exists to be seen and shared. No secrets in
this kit. Backend code later lives in a separate private repo.

## Upload steps (Dion, ~10 minutes — same as Orca)
1. GitHub → **New repository** → name `igt-services`, Public,
   do NOT add a README (we bring our own) → Create.
2. In the empty repo: **uploading an existing file** link →
   drag in `index.html` and `README.md` (the files, not the folder).
3. Commit title, exact line:
   `IGT Services Gate A — public page + email intake`
   Description box stays empty → green **Commit changes**.
4. Repo **Settings → Pages** → Source: **Deploy from a branch** →
   Branch: `main`, folder `/ (root)` → Save.
5. Wait ~1 minute, open `https://iamdionset.github.io/igt-services/`
   on your phone. Screenshot = proof. Send it to Sir Muse Alot and
   we verify together, signed-out, like Orca File.

## Two honest flags before we promote it
1. **Test-results PDF does not exist yet.** The page promises it by
   email. Before the announcement push, we build it together from
   real IGT loop work — honest numbers only, nothing invented.
   (Page can go live first; promotion waits for the PDF.)
2. **Email name check.** The page email is fatalkarmarecords@gmail.com,
   your call from Dec 6. It works, but a client may wonder why IGT
   answers from a records label address. Keep it, or we set up an
   IGT-named address before promoting — your decision, one line in
   the page either way.

## The road after Gate A (Orca path, IGT version)
- **Gate A (now):** GitHub page live + email intake. Promote once
  the test-results PDF is ready — LinkedIn/X posts drafted together,
  Dion posts.
- **Gate B:** Intake form on the page (Formspree free tier, or our
  own backend) so starting a package is one form, not an email
  thread. Test-results PDF becomes an automatic reply attachment.
- **Gate C:** Client account setup — login, package status, and the
  approval queue where drafts wait for the client's yes. This is
  the "nothing publishes without your yes" rule as software.
- **Gate D:** Payments — Stripe or Square links per package,
  invoices, rolling monthly billing for the Sprint/Authority/
  First Customers packages.
- **Gate E:** Full backend on Cloudflare (Workers + D1), custom
  domain, weekly Measure/Learn reports generated for each client.

Each gate ships only when the one before it is proven by real use.
First client can be served at Gate A, by email, the day it goes live.
