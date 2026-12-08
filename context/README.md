# RiVal: saved context (as of 2026-12-08)

Everything from the first planning session (24 Nov – 8 Dec 2026), saved so that any later session, by Claude or a person, can pick up without the chat history.

## Files in this folder

| File | What |
|---|---|
| `README.md` | This summary: where things stand, open to-dos, account status, links |
| `rival-watch-idea-brief.html` | One-page brief (idea, buyers, differentiation, decisions, assumptions, numbers, sources). Published privately at https://claude.ai/artifact/2F2Mj4rPQBZ3tzAZTLehpi |
| `2019-thesis-Kaekella-erilahenduse-arendus.pdf` | The original TalTech BSc thesis (Celestial concept, Geneva mechanism, CAD, 2:1 SLS prototype) |

The rest of the project lives in the repo root: `README.md` (map), `ROADMAP.md`, `DECISIONS.md`, `CLAUDE.md` (rules for AI agents), `designs/`, `engineering/`, `suppliers/`, `content/`, `insights/`, `ops/`.

## The project in brief

- **Idea:** RiVal, an Estonian father-and-son watch brand. Avant-garde displays (e.g. "Celestial": 12 hour-planets with a jumping hour and an orbiting rocket minute hand) built on cheap, proven movements, styled after Urwerk, MB&F and Jacob & Co.
- **Operating model:** design and engineer in-house; outsource parts to 1-piece / low-MOQ suppliers; cast, finish and engrave by hand (goldsmith workshop in Kuressaare, CNC and engraving partner in Latvia); build a community on Instagram; launch on Kickstarter; bootstrap before any investors.
- **Track A** (a bronze-cased watch on an ETA movement) is already built by the goldsmith. **Track B** (the novel complications) is the focus.

## Key findings so far

- **Engineering** (`engineering/celestial_v2/report.md`): the 2019 thesis design loads the movement's centre arbor about 5× over budget (≈0.39 vs ≈0.07 N·mm allowed). Its once-an-hour Geneva drive takes ≈25 min to change the hour. A lightweight snail-cam jump-hour version on a Seagull ST3600 passes with margin. All inputs tagged `VERIFY` need bench measurements first.
- **Sourcing** (`suppliers/suppliers.csv`, 23 rows): ST3600 costs US$38–50 single, about US$25 at 100+. A brass CNC case is about US$45 for 1 pc (JLC3DP); a 316L printed case about US$16 (PCBWay). Micro-SLA (IPFL, BANTLE 3D) suits gear proofs of concept; UV-LIGA (Mimotec) gives watch-grade gears.
- **Instagram** (`content/strategy.md`): since April 2026, Instagram stops recommending accounts that mostly repost others' content. Every post must be transformed (own carousel layout and analysis), always credited. Scheduling through the official API carries no penalty; bots and unofficial tools do.
- **Precedent:** Karel Bachand's 3D-printed Urwerk UR-202 homage led to an invitation from Urwerk to SIHH 2014 and later to his own brand, Barrelhand (`insights/cases/2017-barrelhand.md`).

## Status at save time

| Area | Status |
|---|---|
| GitHub PR #1 (all project files) | Open draft, clean, **not merged yet**. Merge it so the scheduled tasks start from these files. |
| Scheduled task: weekly IG research & plan (Sun 13:23 Tallinn) | On. Runs without connectors, so it researches and plans but can't host slides or post |
| Scheduled task: IG publish (Mon/Wed/Fri 19:47) | **Paused** until Instagram + Zapier are connected |
| Scheduled task: monthly supplier scan (1st, 11:17) | On |
| Instagram @rival_watches | Not connected. See account status below |
| Zapier Instagram connection | None on the Claude-linked Zapier account (one attempt landed on a different Zapier account) |

## Account status (no passwords or codes are stored here)

- **@rival_watches** was registered with a separate brand Gmail, not the founder's main address. That Gmail had been dormant about 2 years.
- **24 Nov:** that brand Gmail was recovered, then **disabled by Google** after a burst of sign-ins ("multiple accounts / possibly a bot"). The appeal was **rejected on 25 Nov**. The rejection email mentions extra EU (Digital Services Act) redress options. That route is still open.
- **24 Nov:** Meta **locked the founder's Meta account** (and its profiles) as a precaution after many resets and logins. The unlock link came by email ("Ava oma Meta konto"). A **Facebook Page "RiVal Horology"** (Jewellery and watches company) was created before the lock.
- **Next steps:**
  1. Wait for things to calm down, then do one Meta unlock from the usual phone and network.
  2. If rival_watches is reachable, immediately change its email to the founder's main address, add a phone number and turn on app-based two-factor authentication.
  3. Make it a Business account, link it to the RiVal Horology Page, and connect Zapier once (logged in to the Claude-linked Zapier account).
  4. **Fallback:** a new handle (e.g. `rival.watches`) inside the main Meta Account.

## Open to-dos (owner)

1. Merge PR #1.
2. Meta unlock → secure rival_watches (or the fallback handle) → Business + Page link → Zapier connection. Then ask Claude to switch the publish task on.
3. Add the **Zapier** and **Google Drive** connectors to the two Instagram scheduled tasks (claude.ai → Code → scheduled tasks).
4. Inventory the movements on hand (calibre numbers) → `suppliers/inventory.md`.
5. Photograph the drawer designs → one file each in `designs/` (set the `ip:` field).
6. Run the "RiVal" trademark check (EUIPO/TMview, class 14).
7. Buy 2–3 ST3600s and a timegrapher; run bench tests B1–B5 (`engineering/README.md`).
8. Decide the price band and target buyer (€500 / €2–5k / €20k+).

## Links

- Repo: https://github.com/RiVal-Enterprises/RiVal (branch `claude/rival-watch-brand-strategy-27074a`, PR #1)
- Brief (private): https://claude.ai/artifact/2F2Mj4rPQBZ3tzAZTLehpi
- Original thesis and CAD files: the founder's Google Drive folder "Lõputöö" (thesis PDF/DOCX, 15 part drawings, SolidWorks and STEP files)
