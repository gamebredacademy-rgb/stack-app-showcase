# Stack App

Public showcase. The product source stays private. Written 6 December 2026, Australia/Brisbane.

## What it does
Stack is a personal finance app for Australians living paycheque to paycheque. The promise: control your money, even at $25 a week. Each pay is swept into purpose buckets (Bills, Car, Holiday) and an offline War Chest, with a $25 a week floor, and the app shows what is safe to spend.

On the main branch today: cent-accurate weekly sweep and War Chest; import of Australian bank statements (CSV from Westpac, CommBank, ANZ, NAB, Up and Wise, plus OFX and QIF) with recurring-bill detection; a 30-day bill calendar and shortfall guard; Tight Week mode; payday reminders; Australian spending insights, subscription-creep detection and a 0 to 100 money health score; shared household splits and a debt versus War Chest planner; versioned backup and restore; optional sync; and a marketing site with a waitlist stub.

## Who uses it
Nobody yet. It is not in production. It is built for Australians who run close to the edge each pay cycle. I am building it as my own product, separate from the gym.

## Current stage
- **Built and merged:** everything in the list above, on the main branch of a private repo.
- **In review, not merged** (three open pull requests, opened 4 December 2026 between 8:25am and 8:29am Australia/Brisbane):
  - An Australian financial year accountant export (1 July to 30 June), offline, as CSV, Markdown or HTML, with a "not tax advice" disclaimer.
  - Optional encrypted local backup and restore (AES-GCM with a passphrase), sync conflict handling, and an automated check that every user table has row-level security.
  - An open banking consent screen for Australia's Consumer Data Right, plus server-side proxy contracts. Scaffolds only, with no live bank keys.
- **Next:** review and merge those, then one major Australian bank connected end to end in staging. A real bank feed also needs an accredited route (participant or accredited aggregator). That is not in place.
- **Not claimed:** live bank connections, real users, or any production use.

## Stack
TypeScript monorepo. Expo and React Native for iOS, Android and web. A pure TypeScript engine package with money held as integer cents and tested with Jest. A Vite marketing site. Optional sync (Postgres, Auth, row-level security) with a server-side proxy for the open-banking aggregator. Playwright for end-to-end tests and screenshots, GitHub Actions for CI, Expo EAS for builds. Offline-first: it runs without any server keys.

## Why Grok
- Money logic has to be exact and security comes first. That is a standing requirement for the build, and it needs strong coding agents working to tight rules.
- I plan in Grok Bot and run heavy builds on my own machines. More access would let me move more of Stack's build and review loop onto Grok.
