<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Youssef-codin/lustre-clinic/main/.github/assets/lustre-clinic-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/Youssef-codin/lustre-clinic/main/packages/app/assets/brand/lustre-clinic-logo.svg" alt="Lustre Clinic" width="300">
  </picture>
</p>

<p align="center"><b>The front desk of a dental practice, on the clinic's own computer.</b></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Youssef-codin/lustre-clinic/main/.github/assets/screenshots/day.png" alt="The day view" width="180">
  <img src="https://raw.githubusercontent.com/Youssef-codin/lustre-clinic/main/.github/assets/screenshots/record.png" alt="A patient record" width="180">
  <img src="https://raw.githubusercontent.com/Youssef-codin/lustre-clinic/main/.github/assets/screenshots/money.png" alt="Finances" width="180">
  <img src="https://raw.githubusercontent.com/Youssef-codin/lustre-clinic/main/.github/assets/screenshots/patients.png" alt="Patients" width="180">
</p>

Lustre replaces the paper appointment book and the unwatched WhatsApp number.
It handles bookings, check-in, payments, patient history and reminders. The
secretary and the doctor use it on Android phones. Each clinic runs its own
server and database on a computer it owns, and the same build works for any
clinic: prices, procedures, branches and opening hours are data, not code.

## Start here

| I want to… | Go to |
| --- | --- |
| Understand what it does and who it is for | [PRODUCT.md](https://github.com/Youssef-codin/lustre-clinic/blob/main/PRODUCT.md) |
| Run it on my machine | [README → Running it](https://github.com/Youssef-codin/lustre-clinic/blob/main/README.md#running-it) |
| Set up or change a clinic server | [infra/README.md](https://github.com/Youssef-codin/lustre-clinic/blob/main/infra/README.md) |
| Add another clinic | [infra/README.md → Adding a clinic](https://github.com/Youssef-codin/lustre-clinic/blob/main/infra/README.md#adding-a-clinic) |
| Ship an APK or an over-the-air update | [infra/RELEASING.md](https://github.com/Youssef-codin/lustre-clinic/blob/main/infra/RELEASING.md) |
| Know what a `bun` script touches | [infra/README.md → Scripts](https://github.com/Youssef-codin/lustre-clinic/blob/main/infra/README.md#scripts) |
| Back up, restore, or connect Google Drive | [README → Backups](https://github.com/Youssef-codin/lustre-clinic/blob/main/README.md#backups) |
| See what changed for the clinic | [Changelog](Changelog) |
| Work on the app's screens | [packages/app/FRONTEND.md](https://github.com/Youssef-codin/lustre-clinic/blob/main/packages/app/FRONTEND.md) |

## How it fits together

```
  Secretary's phone ─┐
                     ├── Tailscale ──▶  Clinic computer   (one per clinic)
  Doctor's phone ────┘                  ├── prod stack  :3000  (Bun + tRPC, Postgres 17)
                                        ├── dev stack   :3001
                                        └── nightly backup ──▶ doctor's Google Drive (encrypted)
```

| Package | What it is |
| --- | --- |
| `packages/app` | React Native (Expo 57) client. Expo Router, no UI kit, mirrors under Arabic RTL |
| `packages/server` | Bun + tRPC server over Postgres 17 (Drizzle on postgres.js) |
| `packages/shared` | `ERROR_CODE`, domain enums and constants: the hand-written contract |

## A day at the desk

<table>
<tr>
<td width="200"><img src="https://raw.githubusercontent.com/Youssef-codin/lustre-clinic/main/.github/assets/screenshots/day.png" alt="The day view" width="200"></td>
<td>
<h3>The day</h3>
Who is at the desk to pay, who is in the chair, who is waiting and who is next,
in the order the secretary deals with them. One tap checks a patient in.
Double-booking can't happen: Postgres refuses an overlapping appointment before
the app ever sees it.
</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/Youssef-codin/lustre-clinic/main/.github/assets/screenshots/record.png" alt="A patient record" width="200"></td>
<td>
<h3>The patient</h3>
Every visit, what was done and what is still owed, carried from visit to visit.
WhatsApp and a call are one tap away. The app writes the message, and a person
sends it from their own WhatsApp. Lustre never sends anything by itself.
</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/Youssef-codin/lustre-clinic/main/.github/assets/screenshots/money.png" alt="Finances" width="200"></td>
<td>
<h3>The money</h3>
Charged against collected for today, the week, the month or the year, and who
owes what. The doctor can see the takings without reading the book. Paying part
of a bill is normal, so the app never shows a balance as an error.
</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/Youssef-codin/lustre-clinic/main/.github/assets/screenshots/connect.png" alt="Connecting to a clinic" width="200"></td>
<td>
<h3>Any clinic</h3>
Setting up a phone means giving it the clinic computer's address. There are no
accounts and no logins: being on the clinic's private network is the access
control. With no server to hand, demo mode runs a made-up clinic on the phone
alone.
</td>
</tr>
</table>

---

<sub>Planning lives on [Notion](https://app.notion.com/p/3b7541c6b44181d8a6aee73ec9b34dcc): the PRD (what and why) and the spec (how). Screenshots are from seeded demo data.</sub>
