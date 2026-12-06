# Monarch feature catalog

What Monarch (monarch.com) offers, set against what never-broke has today. Written 2026-12-06.

## How to read this

**Sources.** I read the Monarch marketing pages (home, tracking, budgeting, planning, for couples, for professionals, pricing, security, download, calculators, YNAB comparison), the AI connector privacy notice, the connection status dashboard post, and 25 product and release posts from 2021 to November 2026. The "What's new" feed is the best record of what Monarch ships, so most detail comes from there. I only skimmed the help center index. I did not open the app itself, so behavior notes come from Monarch's own descriptions. I skipped the roughly 100 general money advice posts, the careers, press and legal pages.

**Status in never-broke.** Checked against the repo at `b532bb8` (nothing custom yet) and the notes from 2026-12-03.
- **Has**: works today.
- **Partial**: something close exists, the gap is named.
- **Missing**: nothing in the repo.

**Effort.** S is about a day or less. M is a few days. L is a week or more, or needs new outside services.

**Priority** is my guess against the goal of replacing Rocket Money. P1 is the daily-use core. P2 is strong value. P3 is nice to have. P4 is skip or later. The Rocket Money likes and dislikes are not yet captured here, so re-rank with those.

**Repo rules that shape the plan** (from `CLAUDE.md`): bank data stays private and goes through the AI gate, no AI API keys, every table has row-level security, advice depends on country, tests use throwaway `@broke.test` users. Several Monarch features (receipt scanning, assistant insights, credit score) need care to fit these.

## Summary: the biggest gaps

1. **Net worth history.** Monarch charts net worth over time. never-broke only shows a total. This needs a daily balance snapshot table. Small build, big payoff. (P1)
2. **Background sync and notifications.** Sync only runs while the app is open. Monarch syncs on its own and sends in-app, email and push alerts. (P1)
3. **Goals.** Monarch has save-up goals with on-track status and pay-down goals tied to the budget. never-broke has no goals UI. (P1)
4. **Reports.** Saved, filterable reports with Sankey, treemap and category charts. never-broke has a spending overview only. (P2)
5. **Transaction review and splits.** Needs-review queue, swipe review, manual and rule-based splits. (P1/P2)
6. **Bill calendar and bill amounts.** Recurring shown as a calendar, with statement balance and minimum due. (P2)
7. **Forecasting.** Monarch's paid tier. Net worth projection with life events and Monte Carlo. never-broke has a money plan and projection library to build on. (P3)

## 1. Accounts and connectivity

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Many data providers | Plaid, Finicity and MX together, 13,000+ institutions | Partial. Plaid plus Akahu, Enable Banking, Basiq, Belvo by country. No fallback provider per bank | L | P3 |
| Switch provider for a bank | Move an institution to a better provider and keep history | Missing | M | P3 |
| Connectivity dashboard | Public page rating connection success, longevity and update time per bank | Missing | M | P4 |
| Refresh progress | Pop-up with per-account status and counts, plus reasons for failures | Partial. `AutoSync` runs quietly, no per-account detail | S | P2 |
| Background sync | Server-side syncing with no app open | Missing. Syncs only on open, every 10 minutes at most | M | P1 |
| Reconnect guidance | Clear in-app and email message when a bank needs re-login | Missing | S | P2 |
| Inactive accounts | Stop syncing, keep history, balance set to zero | Partial. Accounts can be toggled in or out (`included`) | S | P3 |
| Delete connection only | Keep past transactions when removing a bank | Unverified | S | P3 |
| Account order and sort | Drag to order, sort by balance, saved across devices | Missing | S | P3 |
| Account groups | Custom groups such as retirement versus taxable (announced, shipping Dec 2026) | Missing | M | P3 |
| Account notes | Free text on an account | Missing | S | P3 |
| Invert balance | Flip the sign when a provider sends a mortgage as positive | Missing | S | P2 |
| Account filters | Filter Accounts and net worth by type, account or owner | Missing | S | P3 |
| Manual accounts | Add accounts and balances by hand | Has (migration 0012) | n/a | n/a |
| Manual holdings with own price | Enter a price for a stable value fund or private stock | Partial. Holdings table exists, manual price unverified | S | P3 |
| Transfer history between accounts | Move transactions and balances from an old account to a new one | Missing | M | P3 |
| Import CSV | Import with transaction ids so re-importing updates instead of duplicating | Partial. CSV, OFX, QIF, PDF import exist. Re-import dedupe unverified | S | P2 |
| Full export | CSV export of transactions, including hidden ones, with review fields | Missing | S | P2 |
| Apple Card and Apple Cash | Sync through the phone | Missing (needs a native app) | L | P4 |
| Coinbase | Direct crypto connection with near-live prices | Missing | M | P4 |
| Real estate values | Zillow Zestimate for homes | Missing. Zillow has no open API now, so use manual or another source | M | P4 |
| Company equity | RSU, ISO, NSO, RSA grants with a vesting schedule, import from a document | Missing | L | P4 |
| Vehicles | Value as an asset, depreciating | Missing | S | P4 |

## 2. Net worth and the dashboard

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Net worth over time | Line chart, assets and liabilities breakdown, any date range, range remembered | Partial. Total only, no history | M | P1 |
| Click a day for its balance | Balance chart per account | Missing | S | P2 |
| Percent change per group | Green or red change on asset and liability groups | Missing | S | P2 |
| Year to date view | YTD on Accounts and the dashboard widget | Missing | S | P3 |
| Customizable dashboard | Drag and drop widgets: net worth, spending, recent transactions, investments, credit score, goals | Partial. Fixed home page | M | P3 |
| Monthly review swipe | Swipe through a monthly summary | Partial. Weekly check-ins exist | M | P3 |
| Demo mode | Hide all amounts for screen sharing, names stay | Missing. Existing "demo bank" is test data, not this. Rule: never show test data to someone on real banks | S | P2 |
| Credit score | VantageScore 3.0 monthly via a credit data partner, trend and alerts | Missing. Needs a US-only partner, so skip unless a free source appears | L | P4 |
| Command palette | Cmd+K to jump to pages, settings, accounts, merchants, run actions, ask the assistant | Missing | M | P3 |
| Dark and light mode memory | Remembered per device | Unverified | S | P4 |

## 3. Transactions

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Search and filters | Search all accounts. Filters by category, merchant, account, tag, amount, owner, goal, reviewed, recurring, has notes, has splits, has attachments, untagged | Partial. Filters exist (`Filters.tsx`), fewer fields | M | P1 |
| Exclude filters | "is not" for category, merchant, account, tag, owner. Tags match any or all | Missing | S | P2 |
| Saved filter views | Save a filter as a named view (announced) | Missing | S | P3 |
| Needs review and reviewed | Mark reviewed, filter for unreviewed, reminder on the dashboard | Partial. "Is this right?" checks use `checked_at` (migration 0023). Not a full queue | M | P1 |
| Swipe review | Card stack, swipe right to approve, left to skip, edit inline | Missing | M | P2 |
| Assign for review | Tag a household member to review a transaction | Missing | M | P3 |
| Rules | Match on merchant, original statement text, amount, account, category, several of each. Actions: rename, recategorize, tag, hide, link goal, assign owner, split | Partial. Rules with filters and direction exist (0010, 0020, 0026) | M | P2 |
| Create a rule from a transaction | Pre-filled from the transaction | Partial. `RuleOffer` exists | S | P3 |
| Manual splits | Split one transaction across categories | Missing | M | P1 |
| Smart split rules | Auto split by fixed amount or percent, or a mix, for matching transactions | Missing | M | P2 |
| Pending to posted merge | Keep edits when pending becomes posted, even without a provider link | Unverified | M | P2 |
| Tags | Create, apply, filter, bulk apply from a right-click menu | Has (0011) | n/a | n/a |
| Notes | Per transaction | Has | n/a | n/a |
| Hide transactions | Hidden from lists and reports | Partial. "Ignore" exists | S | P3 |
| Duplicate a transaction | Quick manual entry from an existing one | Missing | S | P3 |
| Bulk edit | Edit multiple, shift-click range, right-click quick actions | Partial. Unverified | S | P2 |
| Columns and sort | Hide columns, sort oldest, smallest | Missing | S | P4 |
| Activity log | Full history of one transaction: arrival, pending flip, every edit | Missing | M | P3 |
| Recommended categories and merchants | Suggestions in the picker | Missing | S | P3 |
| Merchant and category pages | Spending history, average line, jump from a row | Partial. `Merchant.tsx` exists | S | P3 |
| Transfer detection | Pair transfers so they don't count as spending | Has (`transfers.ts`) | n/a | n/a |
| Attachments | Attach files or receipts to a transaction | Missing | M | P3 |

## 4. Receipts and retail

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Receipt scanning | Upload a photo, match to a transaction, add item notes, split by category, "waiting for match" state | Missing | L | P3 |
| Bulk and mobile receipt entry | Upload many, share sheet, widget | Missing | M | P4 |
| Email forwarding | Forward receipts to an address, or a Gmail auto-forward filter | Missing. Needs an inbound email service | L | P4 |
| Amazon and Target sync | Chrome extension reads orders, splits and categorizes | Missing | L | P3 |

Privacy note: receipts hold item-level data. Any AI reading of them must go through `src/lib/llm/gate.ts` and prefer a local model.

## 5. Budgeting

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Category budgets | Monthly amount per category, progress bars | Has (`budgets`, `BudgetEditor`) | n/a | n/a |
| Suggested budgets | Auto-filled from six months of spending | Has (`suggest`, `retune`) | n/a | n/a |
| Group-level budgets | One target for a group such as Food and Dining | Missing | M | P2 |
| Flex budgeting | Fixed, non-monthly and flexible buckets. One "flex number" = income minus fixed minus non-monthly minus goals. Weekly flex number is monthly divided by 4.3 | Missing. Rocket Money has no equal, so this may be a real upgrade | M | P1 |
| Rollovers | Carry leftover category amounts into the next month. Progress bars include rollover | Missing | M | P1 |
| Year view with progress | Plan versus actual per category for the year | Missing | M | P2 |
| Income planning | Budget starts from expected income, shows what is left to allocate | Partial. `MoneyPlan` covers part of this | M | P2 |
| Exclude a category from budget | Setting per category | Missing | S | P3 |
| Move money between buckets | Between fixed, non-monthly and flex | Missing | S | P3 |
| Budget CSV export | Download the budget | Missing | S | P3 |
| Budget alerts | Notify when off track | Missing (needs notifications) | S | P2 |
| Goals inside the budget | Goal contributions show as budget lines | Missing (needs goals) | M | P2 |
| Debt pay down in budget | Save a payoff plan to the budget | Missing | S | P3 |
| Custom groups, categories and emoji | Edit and reorder | Partial. Category palette exists (0017, 0025) | S | P3 |
| Apply to future months toggle | Default off | Missing | S | P4 |
| Budget widgets | iOS home screen widget | Missing | L | P4 |

## 6. Recurring, bills and subscriptions

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Detect recurring | Finds bills and subscriptions, asks you to approve new ones before listing | Has (`recurring-find.ts`) | n/a | n/a |
| Price hike and overlap alerts, cancel links | Not a Monarch feature. Rocket Money style | Has | n/a | n/a |
| Calendar and list views | Toggle between a bill calendar and a list | Partial. List only | M | P1 |
| Bill reminders | Reminder before a due date | Missing (needs notifications) | S | P1 |
| Statement balance and minimum due | "Bill sync" for cards and loans, auto-mark paid | Missing. Monarch uses a credit bureau partner, Plaid Liabilities is the closer fit here | L | P2 |
| Multiple charges per merchant | Separate Apple subscriptions, annual renewals, variable bills (rebuilding now, open beta) | Missing | M | P2 |
| New and overdue flags | Highlight anything new or late | Partial | S | P3 |
| Summary and grouping | Totals, group and filter | Partial | S | P3 |

## 7. Goals and debt

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Save-up goals | Target amount and date, planned monthly contribution, status On track, Ahead or At risk, projected finish date, image | Missing UI. `Contributions.tsx` and `GoalPicker.tsx` exist | M | P1 |
| Fund from any account | One goal from many accounts and the reverse, auto-update with balances | Missing | M | P1 |
| Spend from a goal | Spending reduces progress, or is excluded, per goal. Credit card spending counts | Missing | M | P2 |
| Link transactions to goals | By hand, bulk, or by rule | Missing | M | P2 |
| Investment growth in goals | Use a growth rate for brokerage and savings | Missing | S | P3 |
| Goal detail page | Contributions over time, spending, forecast | Missing | M | P2 |
| Reconciliation history with undo | Log of goal reconciliations | Missing | S | P4 |
| Pay-down goals | Projected payoff date per debt, interest over time, extra payment what-if | Partial. `/debt` and `debt.ts` exist | M | P2 |
| Avalanche versus snowball compare | Built into pay down | Partial. Confirm in `debt.ts` | S | P2 |
| Debt payoff calculator | Public page | Partial | S | P4 |
| Other calculators | Mortgage, financial health | Missing | S | P4 |

## 8. Reports

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Spending and income reports | Bar, donut, treemap. Group by category, merchant, tag, owner | Partial. `/spending` overview | L | P2 |
| Cash flow Sankey | Where money comes from and goes. Shareable with amounts hidden | Missing | M | P2 |
| Treemap | Click through group, category, merchant, transactions | Missing | M | P3 |
| Saved reports | Bookmark a report. Relative dates such as "last 2 quarters" | Missing | M | P2 |
| Exclude filters in reports | Same as transactions | Missing | S | P3 |
| Average line | On bar charts and merchant pages | Missing | S | P3 |
| Reports on mobile | Same as web | Not applicable until there is a phone app | S | P4 |
| Savings rate | On cash flow | Unverified | S | P3 |
| Group by owner | In spending and income | Missing | S | P3 |
| Tax-friendly report | Spending filtered to deductible items | Missing. Tags can drive it | S | P3 |

## 9. Investments

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Holdings and performance | Holdings, top movers, allocation, return versus S&P 500 | Partial. `holdings` and `investment_transactions` tables exist, depth of UI unverified | M | P3 |
| Allocation treemap | By asset class and sector, override classification | Missing | M | P4 |
| Fund analysis | Morningstar breakdown (paid, Plus) | Missing. Needs paid data | L | P4 |
| Gains and losses, tax lots | Cost basis and unrealized gain per lot | Missing | M | P4 |
| Live prices | Refresh every 5 minutes in market hours | Missing | M | P4 |
| Stock splits and security fixes | Reflect splits, fix a misclassified security | Missing | M | P4 |
| Crypto | Coinbase and manual coins | Missing | M | P4 |
| Retirement account types | Pretax versus Roth in one account | Missing | M | P4 |

## 10. Forecasting and planning (Monarch Plus)

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Net worth projection | Projects out decades from real accounts, income and expenses, updates live | Partial. `projection.ts` and the money plan exist | L | P3 |
| Life events | Retire, buy a home, have a kid, career break, one-time or recurring income or expense, windfall, custom intervals and icons | Missing | L | P3 |
| Scenarios and comparison | Save many scenarios, compare two on one chart | Missing | M | P3 |
| Editable assumptions | Inflation 3%, savings 3%, investments 7%, real estate 3%, vehicles -15%, life expectancy 90, Social Security at 65 for $2,000 a month, mortgage 6.5% and more | Missing. Defaults must follow `countryOf`, not the US | M | P3 |
| Real versus future dollars | Toggle | Missing | S | P3 |
| Early withdrawal penalties and taxes | On IRAs and 401(k)s | Missing. Use `tax.ts` modules per country | M | P4 |
| Monte Carlo "Chance of success" | Thousands of simulated paths, one score | Missing. Pure maths, runs fine locally | M | P3 |
| Business tracking | Business entities, P&L, Schedule C export | Missing | L | P4 |

## 11. AI

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Assistant chat | Ask about spending, net worth, debt strategy. Remembers the whole conversation | Has (`/api/assistant`, `Assistant.tsx`, threads in 0003) | n/a | n/a |
| Inline insights | Sparkle icon on widgets, Accounts and Transactions shows unusual spending, net worth drivers, savings chances | Partial. `insights.ts` has idle cash and similar | M | P2 |
| Weekly recap | Dashboard card and email each week | Partial. Weekly check-ins exist, no email | S | P2 |
| Savings found for you | Assistant watches for double charges, idle cash, better mortgage rate, shows dollars saved | Partial. Idle cash and bonus matching exist | M | P2 |
| Assistant can act | Edit a rule, create a transaction | Partial. `/api/agent/tools` exists. Rule: each answer runs with no way to change data, so write actions would need an explicit confirm step | M | P3 |
| Household facts | ZIP, dependents, employment feed advice | Partial. `ProfileForm` exists | S | P3 |
| MCP connector | Let Claude, ChatGPT, Gemini CLI, Cursor read or write Monarch with scoped permissions, audit log | Partial. `supabase-mcp.ts` and `/api/agent/tools` exist. A read-only MCP server for the person's own data would fit the no API keys rule | M | P2 |
| Connected AI privacy notice | Lists what is logged and for how long | n/a | S | P4 |

## 12. Households, sharing and professionals

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Partner access | Unlimited members, own logins, one subscription | Partial. Invite by link, partner reads shared accounts only, never writes (0009) | M | P2 |
| Yours, mine, ours | Owner label on accounts and transactions, owner filter everywhere | Partial. `owner_label` shows the sharer, no per-transaction owner | M | P2 |
| Shared goals and budget | Both edit | Missing (partner is read only) | L | P3 |
| Temporary access | Give an accountant 7-day access, revoke any time | Partial. Share invites expire in 7 days (invite only) | S | P3 |
| Professionals portal | Advisors switch between sponsored clients, $14.99 a client | Missing | L | P4 |
| Money check-ins | Monthly summary to review with a partner | Partial. Weekly check-ins | S | P3 |

## 13. Notifications and settings

| Feature | What Monarch does | In never-broke | Effort | Priority |
|---|---|---|---|---|
| Notification center | In-app, email and push by channel, per alert type | Missing | M | P1 |
| Alert types | Budget off track, bill due, big credit score change, reconnect needed, receipt failed, review needed | Missing | M | P1 |
| Security | 2FA, one-time codes on new devices, breach warnings | Supabase Auth supports MFA. Not wired up | S | P2 |
| Privacy and security stance | Read-only access, no ad data, SOC 2 | Has the stance (`CLAUDE.md`). Self-hosted, so SOC 2 doesn't apply | n/a | n/a |
| Multi-device apps | iOS, Android, iPad, web | Web only. A PWA install would cover phones | M | P2 |
| Referral and promo codes | Growth features | n/a | n/a | P4 |

## Suggested build order

This is a proposal, not decided. It mostly follows "daily use first, then planning".

**Wave 1: foundations that other features need**
1. Net worth history. Daily balance snapshots, line chart on Accounts. (M)
2. Background sync. Plaid webhook or a scheduled job on Vercel or a local cron, so data is fresh without opening the app. (M)
3. Notifications. Table plus email first, push later. Gives bills, budgets and reconnect alerts a place to land. (M)

**Wave 2: replace the daily Rocket Money loop**
4. Needs-review queue with swipe review. (M)
5. Transaction splits, then split rules. (M)
6. Bill calendar with reminders. (M)
7. Savings goals with on-track status. (M)
8. Rollovers and flex budgeting. (M each)

**Wave 3: insight**
9. Reports page: category chart, Sankey, saved reports. (L)
10. Plaid Liabilities sync for statement balance and minimum due. (L)
11. Weekly recap email, inline insights, savings found. (M)

**Wave 4: planning and polish**
12. Forecasting with life events, then Monte Carlo. (L)
13. Owner labels per transaction, shared goals. (M)
14. Demo mode, Cmd+K, account groups. (S each)

## Things Monarch does that I would not copy

- **Paid data add-ons** (Morningstar fund analysis, Zillow, a credit bureau for score and bills). They cost money and tie the app to US-only vendors. never-broke is meant to be free and country-aware.
- **Cloud-first AI.** Monarch sends data to its own enterprise LLM contracts. never-broke should keep the gate and use local models for full detail.
- **Professionals program and referrals.** Not useful for one person's fork.

## Open questions

1. Which Rocket Money features are worth keeping, and which should go? That would reorder the priorities above.
2. Is this on real banks yet, and is Plaid production approved? Several items (webhooks, liabilities, background sync) depend on it.
3. Phone or web only? A PWA is cheap. A native app is not.
4. Is a partner involved? That decides how much of section 12 matters.

## Source pages

Marketing: monarch.com home, /features/tracking, /features/budgeting, /features/planning, /for-couples, /for-professionals, /pricing, /security, /download, /calculators, /compare/ynab-alternative, /AI-connector-privacy, /whats-new.

Posts: Nov, Oct, Sep, Aug, Jul and Jun 2026 product updates, Monarch Plus (Apr 2026), Goals (Jun 2026), Forecasting (Apr 2026), Monarch MCP (Oct 2026), Winter release (Dec 2025), Shared Views (Oct 2025), Connectivity dashboard (Jul 2025), Credit score tracking (Jul 2025), Monarch extension (May 2025), Saved reports (Feb 2025), Bill sync (Nov 2024), Swipe review and Smart Split (Aug 2024), Net worth improvements (Apr 2024), Group budgets (Aug 2023), Cash flow Sankey (Sep 2023), Coinbase and account organization (Nov 2021), Flex budgeting, Money check-ins.

Prices for reference: Core $99.99 a year or $14.99 a month. Plus $199.99 a year. 7-day trial.
