<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Youssef-codin/lustre-clinic/main/.github/assets/lustre-clinic-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/Youssef-codin/lustre-clinic/main/packages/app/assets/brand/lustre-clinic-logo.svg" alt="Lustre Clinic" width="300">
  </picture>
</p>

<p align="center"><em>The same workflow as the paper book, with fewer things missed.</em></p>

Lustre runs the front desk of one dental practice: appointments, patient records,
payments and reminders. The secretary and the doctor each use an Android phone.
The phones talk to a small server in the clinic over Tailscale, and nothing else
can reach it.

## Start here

| I want to… | Go to |
| --- | --- |
| Understand what it does and who it is for | [PRODUCT.md](https://github.com/Youssef-codin/lustre-clinic/blob/main/PRODUCT.md) |
| Run it on my machine | [README → Running it](https://github.com/Youssef-codin/lustre-clinic/blob/main/README.md#running-it) |
| Set up or change the clinic server | [infra/README.md](https://github.com/Youssef-codin/lustre-clinic/blob/main/infra/README.md) |
| Ship an APK or an over-the-air update | [infra/RELEASING.md](https://github.com/Youssef-codin/lustre-clinic/blob/main/infra/RELEASING.md) |
| Know what a `bun` script touches | [infra/README.md → Scripts](https://github.com/Youssef-codin/lustre-clinic/blob/main/infra/README.md#scripts) |
| Back up, restore, or connect Google Drive | [README → Backups](https://github.com/Youssef-codin/lustre-clinic/blob/main/README.md#backups) |
| See what changed for the clinic | [Changelog](Changelog) |
| Work on the app's screens | [packages/app/FRONTEND.md](https://github.com/Youssef-codin/lustre-clinic/blob/main/packages/app/FRONTEND.md) |

## How it fits together

```
  Secretary's phone ─┐
                     ├── Tailscale ──▶  Clinic PC
  Doctor's phone ────┘                  ├── prod stack  :3000  (Bun + tRPC, Postgres 17)
                                        ├── dev stack   :3001
                                        └── nightly backup ──▶ doctor's Google Drive (encrypted)
```

| Package | What it is |
| --- | --- |
| `packages/app` | React Native (Expo 57) client. Expo Router, no UI kit, mirrors under Arabic RTL |
| `packages/server` | Bun + tRPC server over Postgres 17 (Drizzle on postgres.js) |
| `packages/shared` | `ERROR_CODE`, domain enums and constants: the hand-written contract |

Request and response types are never written by hand. They come from the inferred
`AppRouter` type, which the app imports from the server.

## The rules that hold everything up

- **No cloud, no logins.** Being on the tailnet is the whole authorization model.
- **The app never sends messages.** It opens WhatsApp with the text filled in; a person sends it.
- **No double-booking.** Postgres refuses overlapping appointments with an `EXCLUDE USING gist` constraint.
- **Money is integer piastres** (100 = 1 EGP). Formatting happens only on screen.
- **Prices are recorded as of the visit.** Changing a price never rewrites history.
- **Nothing happens on a timer.** No automatic no-shows; the secretary resolves missed appointments.
- **Patient data stays on its screen.** Logs and alerts carry IDs and error codes only.
- **Offline is expected.** Today and tomorrow stay readable from cache, and a booking is never shown as saved when it wasn't.

## Day to day

```sh
bun dev          # server on :3000
bun app:go       # Expo bundler, then scan the QR code in Expo Go
bun lint && bun typecheck && bun test   # all must pass before a task is done
bun ship         # OTA update to prod, then publish it on the server
```

The test suite truncates every table between tests, so it only runs against a
database whose name ends in `_test`. See
[README → The test database](https://github.com/Youssef-codin/lustre-clinic/blob/main/README.md#the-test-database).

## Deliberately not built

Patient self-booking, automated messaging, printing, web or desktop access,
multiple practitioners, clinical records or imaging, insurance, and logins.
If a change needs one of these, check [PRODUCT.md](https://github.com/Youssef-codin/lustre-clinic/blob/main/PRODUCT.md) and the PRD first.

---

<sub>Planning lives on [Notion](https://app.notion.com/p/3b7541c6b44181d8a6aee73ec9b34dcc): the PRD (what and why) and the spec (how).</sub>
