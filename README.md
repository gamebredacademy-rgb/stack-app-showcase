# Stack: a cost-of-living helper for everyday Australians

Public showcase. Written 6 December 2026, Australia/Brisbane. Stack is in active build. It has not been released to the public, and it has no users yet.

Status words used below:

- **Built**: the code exists on the main branch and has its own tests.
- **In progress**: the work is in an open pull request. It is not merged.
- **Planned**: it is in the written plan only. There is no code for it.

## Why I am building this

> "It is to serve people and help them with their cost of living crisis issues." (Jason, 6 December 2026)

Stack is an integrated cost-of-living helper. It exists to serve everyday Australians who are struggling, not to be another finance app.

The in-depth why was written in June 2026, in my product notes. From that brief: most people live paycheck to paycheck not because they are bad with money, but because no one ever showed them a simple system. Other apps demand discipline first. Stack is meant to do the work first, show the result, and let the result change behaviour.

From those same notes: "It doesn't matter if it's $25 a week. When you see that money start to accumulate, you start to see the magic of the compounding effect." The app should not lecture anyone about spending. It should show a number growing, week after week. Every feature that saves a person money is meant to stay free.

Every feature below is in the plan for one reason: it should save a person money or take stress off them.

## Who it is for, and the problem

Stack is for Australians living pay to pay. It is also for people who feel put off by spreadsheets and budgeting apps, and for anyone who knows they should save but does not know where to start.

The problems it goes after, from the plan:

- Pay arrives all at once and is gone before the bills are covered.
- Some bills change every quarter, and annual costs like rego and insurance land as a lump sum.
- Price rises on bills and subscriptions go unnoticed.
- Comparison sites only help if you remember to go and use them.

## The scope in one table

| What hurts | What Stack does about it | Status |
|---|---|---|
| Pay does not stretch | A weekly payday sweep that splits each pay across Bills, Car, Holiday and an offline War Chest, with a $25 a week floor | Built |
| Bills and annual costs hit hard | Detects recurring bills from statements, sets a weekly amount aside, shows a 30-day bill calendar and warns of a shortfall | Built |
| Money leaks out unseen | Spending insights by category, a subscription-creep check, a Money Health Score | Built |
| A bad week | Tight Week mode protects Bills first | Built |
| Paying too much for power, gas, internet, phone, insurance | Bill and provider comparison | Planned. No code yet. |
| Fuel | Cheapest fuel near you, with price-drop alerts | Planned. No code yet. |
| Groceries | Spend tracked as a category today. Price comparison is not in any spec. | Category built. Comparison is an idea. |
| Live bank data | Bank feeds through Australian Open Banking (CDR) | In progress. Scaffold only. |
| Tax time | A financial-year export for an accountant | In progress |
| Safe data | Encrypted backup, sync conflict handling, row-level security | Security audit built. Encrypted backup in progress. |

## Fuel prices, bill comparison and the rest: the honest answer

- **Fuel price API: not built.** The plan is the NSW FuelCheck and Queensland fuel data, a map of nearby stations with price comparison, and push alerts when the price drops below your target. Today the app only recognises fuel merchants in a bank statement, so it can label fuel spending.
- **Bill comparison (energy, internet, phone, insurance): not built.** The plan is the Energy Made Easy API for power and gas, and scraped data for telco, internet and insurance. Because Stack already knows your bills from your statements, it can tell you "you could save" without you going to a comparison site. The planned money model is that a provider pays a referral fee only when you switch and save. You pay nothing. Legal review against the ACCC comparator guidelines comes first.
- **Budgeting dashboard: built.** Home shows the sweep, safe to spend, the next payday and the Health Score. Buckets, bills, insights and household planning each have their own screen.
- **Bank feeds (Basiq, CDR): in progress.** A Basiq adapter and a server-side proxy are on main as a scaffold. A consent screen and proxy routes are in an open pull request. No live bank is connected.
- **AU tax and accountant export: in progress.** An offline financial-year export (1 July to 30 June) as CSV, Markdown or HTML, with a plain-English note that it is not tax advice. Open pull request.
- **Subscriptions: built.** The app finds recurring subscriptions, annualises them, and shows how many weeks sooner you would reach a $1,000 buffer if you cut them. A 30-day "did you use all of these" check and price-change alerts are planned.
- **Groceries:** only a spending category today (Woolworths, Coles, Aldi and IGA are recognised). A price comparison is not planned in writing. This is an idea for Jason to decide on.
- **Encrypted backup and sync:** versioned backup and restore is built. Passphrase encryption, a restore preview and sync conflict handling are in an open pull request. Optional Supabase sync is built. Row-level security covers every user table.

## The full feature list

| Feature | What it does for the person | Status |
|---|---|---|
| Weekly sweep engine | Cent-accurate split of each pay, $25 a week floor, overflow to the War Chest, "safe to spend" | Built |
| Pay cadence | Weekly, fortnightly or monthly pay, with next-payday countdown and optional local reminders | Built |
| Payday sweep checklist | Tick off each transfer, copy amounts, keep a history and a streak | Built |
| Buckets and War Chest | Progress, 12, 26 and 52 week projections, editable rules | Built |
| War Chest simulator | Shows how many weeks sooner you reach $1,000, $5,000 and $10,000 if you add a little extra | Built |
| Statement import | CSV from Westpac, CommBank, ANZ, NAB, Up and Wise, plus OFX and QIF. Re-uploading overlapping files never double counts. | Built |
| Recurring bill detection | Finds weekly, fortnightly, monthly and quarterly bills, predicts the next due date, sets a weekly amount aside | Built |
| Bill calendar and shortfall guard | 30-day projection, and a warning before a bill you cannot cover | Built |
| Merchant categoriser | Labels utilities, telco, fuel, rego, groceries, dining, subscriptions and transfers. Classification only. | Built |
| Spending insights | 30-day category breakdown and top merchants | Built |
| Subscription creep | Annualised subscriptions and the weeks saved if you cut them | Built |
| Money Health Score | 0 to 100 across four pillars: bills coverage, War Chest momentum, sweep consistency, subscription discipline | Built |
| Tight Week mode | When pay is lower than usual, protects Bills first with a small War Chest sweep | Built |
| Shared household | Solo or two earners, split by income or 50/50 | Built |
| Debt versus War Chest planner | Snowball, avalanche or balanced, with the $25 floor protected | Built |
| Onboarding | Guided first-run setup | Built |
| Backup and restore | Versioned local backup | Built |
| Optional cloud sync | Optional Supabase sync. The app works fully offline without it. | Built |
| Payday reminder, streak and export layer | See the note below | Built, naming to confirm |
| Open Banking scaffold | Basiq adapter, a server-side proxy with signature checks. The app never holds the Basiq key. | Built as scaffold |
| Marketing site | Landing page, War Chest calculator and a waitlist form | Built |
| Security audit | Secrets only in server environment, input size limits, row-level security on every table, signature checks on webhooks | Built |
| Open Banking consent screen | CDR consent summary, data retention note, disconnect and delete | In progress |
| AU financial-year accountant export | CSV, Markdown or HTML on the device | In progress |
| Encrypted backup, restore preview, sync conflict handling | Passphrase-encrypted backup, a dry run before restore, no lost offline sweeps | In progress |
| Bill and provider comparison | Energy, internet, phone and insurance | Planned |
| Fuel price alerts | NSW and Queensland fuel data | Planned |
| Live bank feeds and auto-sweep | CDR accreditation or an accredited aggregator, then moving money without a manual transfer | Planned |
| Latte audit | Small-spend audit, showing what redirecting a daily coffee would do to your sweep. No guilt. | Planned |
| Live monitoring tier | Live transaction feed, a monthly subscription check, price-change alerts, spending-change alerts. Optional. | Planned |
| Business section | A GST, tax, profit and owner's pay waterfall for sole traders and small business | Planned |
| PayID rules | Automatic pay-yourself-first through partner bank APIs | Idea only |

### The reminder, streak and "stock" layer, explained

The code has features called dose reminders, adherence analytics, a data export and a "stack item inventory". Those are supplement-tracker words. They do not belong to a cost-of-living app, and they came in through AI-agent work on 3 December. Here is what they do inside Stack:

- **Reminders:** one reminder per sweep transfer. You can mark it done, snooze it or skip it. Quiet hours move a reminder to the morning. This is a useful payday nudge.
- **Streaks and adherence:** counts completed sweep transfers, with 7-day and 30-day rates and a best time of day. This is useful.
- **Data export:** your data as JSON or CSV. This is useful.
- **Inventory:** a "servings remaining" count with a low-stock banner and a restock button. This has no money meaning.

Suggested clean-up: keep the first three, rename them in plain money words, and drop the inventory unless a supplement tracker is wanted. This is a decision for Jason. Nothing has been changed yet.

## How it works

1. **Set up.** You enter your pay, how often it lands, and your bills. Onboarding walks you through it.
2. **Import.** You add bank statements as a file. Stack finds your recurring bills and what you spend by category.
3. **Plan.** Stack puts bills first, fills each bucket from the rules, and sends the overflow to the War Chest. It shows what is safe to spend this week.
4. **Payday.** You get a checklist of transfers to make. You tick them off, and your streak grows.
5. **Through the week.** The bill calendar warns you before a shortfall. Tight Week mode protects the bills when pay is short. Insights and the Health Score show where money leaks.
6. **Next, once built.** Live bank feeds, a nudge to compare a bill, and fuel alerts, so Stack can say "you could save" before you go looking.

## Tech stack and architecture

- **App:** Expo and React Native in TypeScript, for iOS, Android and web.
- **Engine:** a pure TypeScript package with no device dependencies. All money is held as whole cents, never floats.
- **Offline first:** the engine runs on the device. Local storage holds your data. Cloud sync is optional.
- **Backend (optional):** Supabase with Postgres, Auth and row-level security on every user table. Edge functions proxy Open Banking so bank keys stay on the server and never reach the app.
- **Tests and CI:** Jest unit tests, Playwright end-to-end checks, GitHub Actions. The open pull requests record 130, 133 and 128 passing tests. Those counts come from the pull requests and have not been re-run.
- **Security:** an OWASP-style audit of the engine, the proxy and the marketing site. Planned hosting is an Australian region for data residency.

```mermaid
flowchart LR
    U[Person] --> A[Mobile app<br/>Expo and React Native]
    A --> E[Money engine<br/>sweep, bills, insights]
    A --> L[(On-device storage)]
    A -. optional .-> S[(Supabase sync<br/>row-level security)]
    A -. in progress .-> P[Open Banking proxy<br/>server side]
    P -.-> B[Bank via CDR aggregator]
    E -. planned .-> C[Provider and fuel data<br/>comparison and alerts]
```

## What makes it different

- It already knows your bills, so a comparison can come to you.
- It works weekly, because pay-to-pay life runs weekly.
- It starts at $25 a week, so nobody is told they are too poor to start.
- The War Chest idea is friction on purpose: savings that are hard to reach on your phone.
- It is offline first, and bank keys stay on a server.
- The planned money model: Stack only earns when you save. No feature that saves money is meant to sit behind a paywall.

## Roadmap

1. **Now:** review and merge the three open pull requests (bank consent, encrypted backup and sync, accountant export).
2. **Next:** one real bank connected end to end in a test setup, with a proper consent flow.
3. **Phase 2:** bill and provider comparison.
4. **Phase 3:** fuel prices and alerts.
5. **Phase 4:** live bank feeds through an accredited route, auto-sweep, and the optional live monitoring tier.
6. **Later:** latte audit, business section, PayID rules.

Dates are not committed. Nothing in phases 2 to 4 is built.

## Where Grok fits

- **Today:** I recently moved my building to Cursor cloud agents. Heavy production jobs still run as headless Grok Build on my always-on OmarchyDesktop machine. The app itself does not call any AI model.
- **The constraint:** I have to balance building against running the gym day to day, because of weekly usage limits. Builder credits would let me build faster without that trade-off.
- **Plan on paper:** statement reading is meant to be on-device first, with cloud AI only if the person opts in, and personal details stripped before any cloud call.
- **Proposal, not decided:** a plain-English "why did my power bill jump" explainer, built on top of the engine's numbers.

Profile: https://github.com/gamebredacademy-rgb
