# Features and behaviour

This is the functional reference for the current build. It describes what each screen does, which numbers it derives, what happens on save, and where the edge cases are. Features merged but not released yet are marked in [UNRELEASED.md](UNRELEASED.md); this file describes the behaviour the code has, not only what the last installer contains.

Related references: [DATA-MODEL.md](DATA-MODEL.md) for formulas and storage, [IMPORT-EXPORT.md](IMPORT-EXPORT.md) for file behaviour, [ARCHITECTURE.md](ARCHITECTURE.md) for the mutation loop.

---

## Contents

- [Navigation](#navigation)
- [Overview](#overview)
- [Priority Wall](#priority-wall)
- [Sinking funds](#sinking-funds)
- [Emergency fund](#emergency-fund)
- [Accounts](#accounts)
- [Paycheck allocator](#paycheck-allocator)
- [Spreadsheet](#spreadsheet)
- [Settings](#settings)
- [Pocket (phone)](#pocket-phone)
- [Cross-cutting behaviour](#cross-cutting-behaviour)
- [Status matrix](#status-matrix)
- [Edge cases](#edge-cases)

---

## Navigation

The sidebar is an icon rail floating inside the app's pane. It has six destinations and one global action; each icon's name shows as a small pill on hover or keyboard focus and is the button's accessible name:

| Item | Screen id | Purpose |
| --- | --- | --- |
| Home | `dashboard` | Summary and prompts |
| Bills | `wall` | Recurring bills (the Priority Wall) |
| Goals | `goals` | Goals (sinking funds) and the emergency calculator |
| Accounts | `accounts` | Banks and credit |
| Transfers | `transfers` | Move money between accounts in one step |
| Spreadsheet | `ledger` | Ledger and projections |
| Settings | `settings` | Pay cycle and payday label, default paycheck account, theme, round-up, data, encryption at rest |
| **Route a paycheck** | — | Opens the allocator wizard over any screen |

The rail's labels are the interface; the rest of this document, and the code, keep the original names. The mapping is: **Bills** = Priority Wall and its reserve, **Goals** = sinking funds, **Fun money** = guilt-free money (`leisure`), **Left to split** = true surplus, **Left to spend** = Safe to Spend, and **set aside** = reserved. Screen ids and stored bucket keys never changed, so a database or backup written before the rename reads identically.

The rail shows nothing else: the theme lives in Settings → Appearance, cash on hand and total wealth on Home and Accounts, and the version and database path in Settings. Navigation is local state; there is no URL routing — with one exception, the unlock prompt, which is the same bundle loaded at `?mode=unlock` so a locked ledger can show a passphrase field and nothing else. The selected screen is not persisted across launches.

---

## Overview

The Overview is assembled from the snapshot and a few derived helpers.

### Greeting and header

`greeting()` uses the local hour: before 12 is “Good morning”, before 18 is “Good afternoon”, otherwise “Good evening”. The date is `formatDateLong(todayISO())`. The display name comes from the single local user.

### Safe to Spend

```text
Safe to Spend = spendable pool − monthly Priority Wall − funded goals whose money is in the pool
                − this month's debt and investment routing that has not moved yet
```

- **Spendable pool** is the sum of the balances of the accounts the user treats as spendable (see [Accounts](#accounts)). It is *not* cash on hand: an investment account can be opted in and a savings account opted out. With no per-account choice recorded, the pool is the non-archived checking, savings and cash balances, so pre-v4 data behaves exactly as before. An account with a [floor](#account-floor) adds only its usable cash, `max(0, cash − floor)`.
- **Monthly Priority Wall** is the smoothed monthly obligation of all **active** bills.
- **Funded goals whose money is in the pool** is every goal's funded amount *except* goals fed by a dedicated account (`poolEarmarkedGoalsCents`).
- **Routing not moved yet** is this month's `debt` and `investment` allocation lines, less the transfers a routing plan itself posted to a credit or investment account since the earliest of those paycheques (`unsettledRoutingCents`). Only entries carrying one of this month's `paycheck_id` values count — an unrelated deposit, card payment or market gain must not make a plan look settled when the money is still in checking. Routing records a plan and moves nothing ([ADR 0013](decisions/0013-a-route-is-a-plan-not-a-movement.md)), so the dollars are still in checking until the card is paid or the brokerage transfer lands; deducting them only while they are still there avoids charging the same dollar twice once it has moved. Savings is not deducted: a savings account in the pool is still spendable, and one outside it is already excluded from the pool.

An account dedicated to a goal is left out of the pool by default, and its goal's progress is therefore not deducted either. The money has already been set aside — it is neither spendable nor inside the pool, so deducting it a second time would subtract the same amount twice and could push the hero number far below zero for no reason. Ordinary (allocation-funded) goals keep their deduction because that money really is still sitting in the pool.

The hero also shows:

```text
committed      = max(0, spendable pool − Safe to Spend)
committed share = committed / spendable pool        (0 when the pool is empty)
```

The meter bar caps at 100%, but the note above it keeps the real figure: above 100% it reads “N% of spendable cash is committed — more than you have”, and an empty pool reads “No spendable cash is tracked yet”. It is measured against the pool because that is the money Safe to Spend was computed from; measuring against cash on hand counted investment and excluded savings inconsistently with the number beside it.

### Total wealth

Directly under the hero:

```text
Total wealth = sum of every non-archived account balance
```

Credit balances are stored negative, so they subtract. The strip splits the same number into Cash, Saved for goals, Invested and Credit owed; the split is tested to add back to the total exactly. The figure also appears as the first tile on Accounts.

When at least two days of history exist, a **sparkline** sits under the total: one point per day, sum of every live account's recorded balance, coloured green when the last point is at or above the first and red when it is below. The line's accessible name reads the exact figures and dates (`Net worth from $17,200.00 on Oct 2 to $17,900.00 today`), and the caption reads **Since Oct 2**. The series is sampled to at most 90 points, always keeping the last. With one day of history, or none, nothing is drawn rather than a flat line that implies measurement.

### Due in the next two weeks

A queue of bills and credit-card payments falling in the next fourteen days, soonest first:

- a bill contributes its amount;
- a card contributes `last_statement_balance_cents` minus payments recorded since the statement closed — only when the statement balance and the cycle days are known, so the app never invents a card due date;
- each row shows name, `Today` or `in Nd`, the date and the amount; rows due within two days are highlighted;
- an empty state reads **Nothing due** with *"No bill or card payment lands in the next fourteen days."*

### Spending this month

The month's expenses and bill payments (`expense` and `bill_payment` dated in the current calendar month) grouped by category:

- up to six category rows, each with the category colour, a share bar and its total, largest first;
- a footnote with the month total and the category count, plus *", top six shown"* when more exist;
- an entry with no linked category falls under its stored text; an empty month shows **No spending recorded**.

### Stat cards

| Card | Value | Hint |
| --- | --- | --- |
| Cash on hand | Cash across accounts, compact currency | “Across N tracked accounts” (active only; archived accounts are excluded) |
| Priority Wall / month | Smoothed monthly wall | Per-paycheck reserve |
| Sinking funds | Funded ÷ total targets, rounded percent | Funded of target |
| Guilt-free last check | `leisureCents` of the newest paycheck | Pay date or “No paycheck routed yet” |

### This month's routing

The donut covers paychecks whose `receivedOn` starts with the current `YYYY-MM`. Allocations are folded into four slices:

| Slice | Buckets |
| --- | --- |
| Priority Wall | `priority` |
| Growth & sinking funds | `savings`, `investment`, `goal` |
| Debt payoff | `debt` |
| Guilt-free | `leisure` |

The centre shows total routed for the month. Each legend row shows amount and share of the month total. If nothing is routed this month, an empty state offers the allocator.

### Last routing

The newest paycheck (within the 24-paycheck snapshot window) is rendered as:

- the paycheck amount;
- a stacked bar whose segment widths are `segment.cents / paycheck.amount_cents`;
- a six-row legend: Priority Wall, Savings, Investments, Debt, Goals, Guilt-free (zero segments omitted);
- a health chip (`covered`, `tight`, `shortfall`) and the locked wall amount.

### Goals at a glance

Each goal shows funded vs target and a progress bar coloured by the goal's stored colour. Goals are not filtered by archive flag here; the snapshot excludes soft-deleted goals only.

### Recent activity

The six newest transactions show date, description, account, category chip and signed amount. The “Open spreadsheet” action switches to the ledger tab.

### Bill prompts

See [Bill prompts](#bill-prompts) below. The prompt card appears above the stat grid only when at least one active bill is past due and unconfirmed.

### One-time income

A full-width card lists this month's income entries that are not paychecks — `kind = 'income'` with `paycheck_id IS NULL`. It shows the month total, up to five entries with the account and date, and an **Add income** action. The dialog asks for an amount, a date, the account that received it (live checking, savings or cash) and a short description, then writes one `income` transaction under the **Income** category. The money raises the ledger and account balance but is deliberately left out of routing: it creates no paycheck, allocation or goal funding.

---

## Priority Wall

### Summary strip

| Figure | Formula |
| --- | --- |
| Locked every month | `Σ round(bill.amount × billPeriodsPerYear / 12)` over active bills |
| Reserved on the next check | `Σ billFundingReserveCents(bill, payCadence, nextCheckDate, anchor, paidThisMonth, claimedThisMonth)` over active bills — the spread for `all_checks` bills plus the full month on the one funding check for the four single-check strategies; a bill fully claimed this month reserves 0, and a bill partly paid or partly claimed reserves only what remains |
| Active bills | Count of active bills; hint shows paused count and, when a paycheck exists, `perCheck / lastPaycheck.amount` as a percentage |

The two figures answer different questions and are deliberately not the same arithmetic: *locked every month* is the obligation, *reserved on the next check* is what the next real cheque carries. Averaging is what makes a $600 yearly premium look like $50 a month instead of a shock. The reserve figure is labelled **Next check** with the date when Settings → Paycheck has a **Pay schedule anchor**; without one the card reads **Average per check** and the table column is labelled **Per check**. The hint names the cycle, the date and, when one is set, the free-text payday label ("Biweekly pay cycle · 15th and last day"); the label is display only.

Cadence constants:

| Frequency | Occurrences per year |
| --- | --- |
| Weekly | 52 |
| Biweekly | 26 |
| Semimonthly | 24 |
| Monthly | 12 |
| Quarterly | 4 |
| Annual | 1 |

Pay cadence periods: weekly 52, biweekly 26, semimonthly 24, monthly 12.

Example: a $600 annual premium is $50/month. A $1,200 monthly bill reserves $553.85 per biweekly paycheck (`1200 × 12 / 26 = 553.846…`, rounded to 55385 cents).

### The wall table

Columns: bill name and category (plus “autopay”), amount, cadence, due day as an ordinal, the per-check figure — labelled **Next paycheck** when an anchor is set and **Per paycheck** otherwise, with a tooltip saying single-check bills carry the whole month there — monthly equivalent and actions.

A bill funded by a single paycheck shows its monthly amount in the per-check column with a **“Reserved on the 2nd check of the month”** sub-label (“each month” when no payday is set), so the row cannot be read as a recurring deduction. Paused bills sort below the active ones and are marked **Bill inactive** — that label belongs to bills; a paused emergency fund says **Saving paused**.

The name cell carries the month's receipt when there is one: **Reserved this month** while a fully funded route has claimed the bill, **Paid this month** once every claim for the month is closed — or once autopay settled the bill before any cheque claimed it. A payment can close one instalment while another stays open, so a partly paid month still reads **Reserved**; the summary above the table reports the reserved and paid sums separately, and **paid** counts every payment, including one that never had a claim. Without a payday the per-cheque figure is an average, but it still subtracts what the month already paid: a fully settled bill shows $0.00 and **Nothing more due** instead of repeating its share. The claim is a record, not a movement: the money is still in the account until the bill is actually paid ([ADR 0012](decisions/0012-the-wall-remembers-its-claims.md)).

Actions:

- **Pause/resume** — flips `is_active` immediately. Paused rows are dimmed, stop reserving and stop producing prompts, but remain in the table and in history.
- **Edit** — opens the bill dialog.
- **Remove** — confirmation then soft delete.

### Bill dialog

Fields: name, amount (labelled **Estimate** when the bill varies), cadence (the six recurring ones and **One time**), due day (1–31; a **Due on** date for a one-time bill), category, paid-from account, autopay and **Amount varies** checkboxes, **Funding schedule** and — when it is needed — **Which paycheck?**.

Autopay marks a bill as one WageRoute records for you. At launch, every active autopay bill whose latest occurrence has passed without a matching payment gets one `bill_payment` dated the due day with a `· autopay` memo, and the month's reserve flips to **Paid**. A part payment already in the ledger counts, so only the remainder is posted; a bill with no usable account (neither its own nor the default deposit account) is skipped and stays on the wall rather than being guessed at. The app still does not move money between accounts — you pay the bill — it keeps the ledger honest without a manual prompt. A hint under the checkbox says exactly that. New bills default to autopay on.


Funding schedule offers the five choices in this order, numbered so the list reads as an answer rather than a set of labels:

| # | Option | What it does |
| --- | --- | --- |
| 1 | **Closest to the due date** | The paycheck whose slot sits nearest the bill's due day carries the whole month; other paychecks reserve nothing for it |
| 2 | **Choose specific paycheck to fund** | Shows a second field, **Which paycheck?**, listing only the slots this pay cadence is certain to produce each month (1st/2nd for biweekly, 1st–4th for weekly, only 1st for monthly) |
| 3 | **Reserve from all paychecks** | The default. The year's cost is spread evenly over every paycheck, so nothing lumps onto one check |
| 4 | **First check of every month** | The month's obligation always lands on the 1st paycheck |
| 5 | **Last check of every month** | The month's obligation lands on the last check the cadence is *guaranteed* to have — the 2nd for biweekly, the 4th for weekly, the 2nd for semimonthly. Biweekly months with a 3rd check still fund on the 2nd, so a short month cannot leave the bill unreserved |

Whatever is chosen, the month is collected exactly once — a strategy moves the money, it never multiplies it. Under 1, 2, 4 and 5 a $50 weekly bill asks $216.67 from one check rather than the $50 instance that happens to fall there.

The "Which paycheck?" field only appears for option 2 and only when the pay cadence has more than one guaranteed slot. A live hint under the field names the paycheck that will actually fund the bill (for example, "Reserves the whole month's obligation on the 2nd paycheck, closest to the due day"), and disappears for option 3.

Validation:

- name is required;
- amount must parse to cents and be greater than zero;
- due day must be a whole number from 1 to 31 — `0`, `32`, a fraction or `NaN` is refused with *"Due day must be a whole number from 1 to 31"* rather than clamped, so a typo cannot silently move a bill to the month end;
- category defaults to `Bills`;
- account is optional;
- funding schedule is one of the five enum values; `funding_paycheck_index` is only read for option 2, the repository requires a whole number from 1 to 4, and the reserve math clamps it to the last slot the cadence guarantees (2 for biweekly and semimonthly, 4 for weekly, 1 for monthly).

New bills get `nextDueOn = null`. Editing preserves the existing `nextDueOn` unless it is explicitly changed.

### Variable bills

Ticking **Amount varies** in the bill dialog (desktop and Pocket) makes the amount an **estimate** ([ADR 0036](decisions/0036-a-variable-bill-is-cleared-by-what-it-came-to.md)) — gas, a utility that moves with the weather. Paychecks set the estimate aside exactly as for any bill. When it clears, you say what it really came to:

- **Where.** The Overview's **Did these clear?** card, the Bills screen's **It cleared** action (a check icon on the row of a variable bill not yet paid this month), and Pocket's bill sheet (**It cleared**). Each shows an amount field that starts at the estimate, so confirming an unchanged bill is still one click. Any ordinary `bill_payment` linked to the bill counts the same way.
- **The rule.** Each payment on a variable bill counts as at least the estimate (`creditedPaymentCents`, `src/shared/variableBills.ts`). A $51 payment against a $70 estimate settles the month's set-aside, stops the prompt and reads **Paid**; the hold is released while only $51 left the account, so **the $19 goes back to Left to spend that month** (Safe to Spend on the phone). Nothing is carried to next month.
- **Overage.** An $85 payment is allowed and counts as $85: the hold is released and Left to spend drops by the extra $15.
- **On a card.** The card's $51 stays withheld (the card still has to be paid); only the $19 difference is freed.
- **What the screens say.** While typing: *$19.00 under the estimate · back to Left to spend* or *$15.00 over the estimate*. After it clears, the Bills row and Pocket's sheet show *Came to $51.00 · $19.00 under, back to Left to spend* for a bill that lands at most once a month; a weekly or every-two-weeks bill shows *$X paid so far this month* instead, because its month is still collecting payments. The row's amount reads *About $70.00 · Monthly · … · amount varies*.
- **Autopay** never posts a guessed figure for a variable bill. The bill stays on the **Did these clear?** card past its due date, marked *autopay*, with the estimate filled in.
- **Re-adjusting later.** Editing the payment's amount in the spreadsheet or Pocket's ledger keeps the bill settled and moves Left to spend with it.
- **Refunds** take back what they return, as on a fixed bill: a $10 refund of the $51 reopens $10 of the set-aside. Remove a whole payment by deleting it.
- Fixed bills are unchanged everywhere: same screens, same buttons, a part payment still asks for the rest.

### One-time bills

Choosing **One time** in the bill dialog (desktop and Pocket) makes a bill that is due once, on a date — new tires, a course fee, a repair ([ADR 0037](decisions/0037-a-one-time-bill-is-saved-up-for-and-then-done.md)).

- **The form.** The due day becomes a **Due on** date (required), the funding schedule is replaced by one sentence, and a new one-time bill starts with autopay off. Account, category, **Amount varies** and **Use this bill** work as for any bill.
- **Saved up for.** Every paycheck between now and the due date sets an equal share of what is still open aside: $900 two months out on twice-a-month pay is four cheques of $225, not one of $900. Each cheque re-divides what is left after earlier cheques' claims and any payment, so a missed or short cheque is made up by the next ones. A cheque after the date carries everything still open. Funding strategies do not apply.
- **Left to spend** holds the share the saving-up has reached by this month — spread evenly from the month the bill was added to the month it is due — less what was paid: $300, then $600, then all $900 from the due month on. Unlike a recurring bill's monthly share, what was set aside is not released the next month.
- **The Bills row** reads *$900.00 · One time · due Jan 15*; the per-paycheck figure says *Spread to the due date* (or *All of it, now* once overdue), the Monthly column says *One time*, and a part payment shows *$300.00 paid · $600.00 to go*. A check icon (**Pay New tires**) opens a payment dialog with the open amount filled in, the account and the date.
- **Left to you.** Unticking **Save up for it from my paychecks** (ticked by default, one-time bills only) leaves the bill to you ([ADR 0038](decisions/0038-a-one-time-bill-can-be-left-to-the-owner.md)): no paycheck sets money aside for it and Left to spend holds nothing back. The Bills row shows $0.00 per paycheck and *Left to you*. It is still a budget with a date: record each purchase with **Pay**, and it is done once the purchases cover it or you close it at what you spent. Pocket's bill form has the same tick.
- **Paid in parts.** A fixed one-time bill can be paid a piece at a time: gifts bought one by one against a $500 budget, say. The payment dialog (Pocket: the bill's sheet) asks **Paid now**, starting at what is still open; each part is recorded and the bill keeps asking for the rest. When the last part comes in under the amount, ticking **That was the last one** closes the bill at what was actually spent (*close the bill at $450.00, $50.00 back to Left to spend*): the bill's amount becomes the total paid, so it is done by the ordinary rule below. With the amount left blank, the same tick closes it at what is already paid, with no new payment. On the phone the last payment and the close are one write; on the desktop the payment is saved first, and if the close then fails the bill simply still asks for the rest. A variable one-time bill clears on one payment instead (ADR 0036).
- **Paid means done.** A one-time bill is done when its payments cover the amount, whichever month each landed in (a variable one after any payment). It leaves the plan, Left to spend, projections and the prompt card, and moves to the **Done** card under the bills (Pocket: a **Done** list), where it can still be opened, edited or deleted. Nothing stores "done": deleting the payment brings the bill back.
- **Overdue, not rolled forward.** Past its date and not covered, it stays on its date: the row is marked **Overdue**, Home's *Due in the next two weeks* says *Nd overdue*, the **Did these clear?** card asks about it, and Pocket keeps it in Due soon as **Overdue**. Autopay posts it once on its date, and never again.
- **Projections** (the Spreadsheet's *Next 90 days*, Home's upcoming list) show it once, on its date.
- The **Bills every month** and **Average per paycheck** summaries count recurring bills only; the per-paycheck column and the next-paycheck total include one-time bills.

### Notes

- The wall is a reservation model; autopay only records the payment, it never moves money.
- Monthly figures are smoothed; a large annual bill does not create a spike in the month it lands.
- Deleting a bill does not delete its past payments: a `bill_payment` row becomes an ordinary expense, keeps its money and its memo, and simply stops proving the bill. Its set-asides are retired with it. The confirmation counts both halves from the same filters the write uses, so *Its 2 set-asides go with it, and 1 entry recorded against it stays in the ledger without the bill* is exactly what the delete does.

---

## Sinking funds

### Goal cards

Each card shows:

- colour dot, name and target date (or “No deadline set”);
- funded amount of target;
- progress bar coloured by the goal;
- percent funded, capped at 100 for display;
- amount remaining (`max(0, target − funded)`);
- priority chip, emergency chip when flagged, a monthly pace chip, a **Funding paused** chip or a **Paced to <date>** chip for the goal's chosen pace, and a **Dedicated account** / **N dedicated accounts** chip when the goal is fed by its own accounts;
- a pause/resume button beside the goal: pausing sets `fundingPace = 'paused'`, and resuming sets it back to `asap`;
- when accounts fund the goal, each one is listed under the total with its own balance, so the sum is never a black box.

Monthly pace:

```text
months = targetDate ? max(1, ceil(daysUntil(today, targetDate) / 30.4375)) : null
monthlyNeed = months ? ceil(remaining / months) : null
```

A goal with no target date shows “No pace set”. A goal whose deadline is today still gets a one-month pace.

Progress has two sources (see [ADR 0007](decisions/0007-dedicated-accounts-balance-is-progress.md) and [ADR 0009](decisions/0009-the-goal-chooses-its-funding-accounts.md)):

- **A dedicated account.** If any live, non-archived account is ticked as a funder of this goal, those accounts' **balances added together are the funded amount** — the allocation total is replaced, not added to. The card lists each contributing account with its own balance under the total, and the number moves with every entry that touches them. An overdrawn dedicated account reads as zero.
- **Otherwise, allocation lines** written by paycheck routing. Moving money into the account named in “Deposit account” does not increase progress on such a goal.

Detaching or archiving the last dedicated account puts the goal back on its allocation total. The historical allocation rows are never deleted; they are simply not shown while an account is the source.

### Goal dialog

Fields: name, target amount, optional target date, priority, **Funding pace**, **Funded by**, **Deposit account**, colour. Goal colours are a fixed six-swatch palette.

**Funding pace** is the goal's own answer to what happens on payday, and it is stored on the goal (schema 10):

- **As fast as possible** (`asap`) — take the remaining need from this paycheck's goal slice, which is the original behaviour;
- **Spread until the target date** (`by_date`) — take only `ceil(remaining / checksLeft)`, where `checksLeft` counts the pay periods from the paycheck date to the target date. With no target date it behaves like `asap`;
- **Paused — leave it alone** (`paused`) — keep the target, progress and card, but write no paycheck money against it.

The hint under the field changes with the choice, and a paused goal stays excluded from routing until it is resumed from the card or the dialog.

**Funded by** is the picker that decides where progress comes from, and it is a property of the goal, not of the account:

- by default one dropdown, because one account is the common case — it lists savings, checking and cash accounts with their balances, plus **“No account — count allocations instead”**. An account that already funds a *different* goal is labelled `(funds That Goal)` so taking it is a visible decision, not a surprise;
- a **“Let several accounts add up together”** checkbox swaps the dropdown for a tick list, and the ticked balances are summed. Unticking here is the way to release an account; the account dialog's pointer is the same relation seen from the other side;
- choosing funders never touches **Deposit account**, which stays a separate, informational “where does the finished lump get spent”.

Saving applies both sides at once: the goal row and every funder binding commit in one transaction, so a newly created goal cannot arrive with a target but no accounts, and a failed binding rolls the whole save back rather than half-applying ticks. An archived account is refused as a funder.

Validation: name required, target greater than zero. Priority is numeric; lower numbers are funded first.

Creating a goal does not backfill it with existing savings. Editing a target recalculates progress against the new target immediately.

Removing a goal asks for confirmation, then soft-deletes it. Its historical allocations remain in the ledger but no longer appear as progress, and every account dedicated to it is detached in the same transaction so none points at a removed goal.

### Funding order

When the allocator distributes the goal percentage, eligible goals are sorted by:

1. priority ascending;
2. target date ascending, with no date sorting last;
3. name ascending.

Fully funded goals and `paused` goals are skipped, and so is every goal fed by a dedicated account: an allocation written against it would be invisible, so its share of the budget falls through to savings instead. When no goal is allocatable at all the warning is “no goals”, whether that means none exist or all of them have their own account. Each remaining goal takes `min(remaining need, remaining goal budget, pace allowance)`. A `by_date` goal's allowance is `ceil(remaining need / checksLeft)`; an `asap` goal has no extra cap. Any leftover goal budget becomes savings.

---

## Emergency fund

The emergency calculator is embedded at the top of Sinking funds, not in Settings.

### Inputs

| Input | Behaviour |
| --- | --- |
| Mode | **Auto calculate** or **Manual** |
| Months | 3, 4, 5 or 6 in auto mode |
| Extra buffer | Optional amount added on top of the automatic target; blank or invalid adds nothing |
| Include variable spending | Adds recent variable expenses to the wall |
| Manual target | A free-form amount shown only in manual mode |

### Automatic target

```text
monthly wall = smoothed active bills
variable average = average monthly variable expenses over the last 6 months
essentials = wall + (includeVariable ? variable average : 0)
target = essentials × months + buffer
```

The variable average:

- considers only `kind = 'expense'` rows with a negative amount;
- starts at the first day of the month five months before the current month;
- ends today (inclusive);
- divides the total by the number of calendar months from the earliest included expense to today, inclusive, with a minimum of one;
- ignores bills, transfers, investments and adjustments.

Example: three expenses of $100, $200 and $300 in three months average $200/month.

### Manual target

Manual mode replaces the calculation with a typed amount. Switching to manual pre-fills the field with the current automatic target if it is empty. The manual amount is still saved to settings when switching back to auto, so it is not lost.

### Which accounts fund it, and whether to save this paycheck

The card reuses the same **Funded by** picker as the goal dialog, pointed at the emergency goal:

- one account by default — a single dropdown, because one savings account holding the float is the common case;
- **“Let several accounts add up together”** switches to a tick list whose balances are summed;
- nothing ticked means progress is counted from the allocations each paycheck routes.

There is no separate list of emergency account IDs in settings. The relation lives on the goal like any other sinking fund, so the emergency fund cannot disagree with the accounts screen, and an account can only ever be an emergency funder or another goal's funder — never quietly both.

**Save towards it every paycheck** pauses the contribution, not the fund: `emergencyActive = false` makes the allocator stop routing surplus into the emergency goal while leaving its target, progress and coverage visible. While paused the card shows a **Saving paused** chip and a **Resume saving** button. Bills use **Bill inactive / Resume bill** for the same idea; the two labels are deliberately different because a goal is not a bill.

### Applying

“Apply target” / “Create emergency fund”:

1. validates the target is above zero;
2. saves the emergency settings (`emergencyMode`, months, include-variable, `emergencyBufferCents`, manual target, `emergencyActive`) — no account list, because accounts belong to the goal;
3. if an emergency goal exists, updates `target_cents` **and** its `fundingAccountIds` in the one `goal:update` call, which binds the ticked accounts and releases the ones unticked;
4. otherwise creates a goal named **Emergency Fund**, priority 1, colour `#38BDF8`, `isEmergency = true`, funders attached in the same `goal:create`.

Progress on the card is read from the goal's own `fundedCents`, not recomputed in the component, so the meter, the goal card and the allocator cannot show three different totals.

The card also shows the wall, variable average, essentials, target, a progress bar, coverage in months and whether an emergency goal exists. Coverage is `funded / essentials`, and is 0 when essentials are 0.

The emergency flag is a label and a lookup key. It does not change allocation ordering; priority does that. Migration v3 flagged any existing goal named “Emergency Fund”.

---

## Accounts

### Grouping

Active accounts are grouped by `institution`, sorted alphabetically. Accounts with no institution fall under **No bank assigned**. Each group header shows the group total and, when present, credit owed.

### Summary tiles

| Tile | Value |
| --- | --- |
| Total wealth | `Σ` non-archived balances; credit is already negative |
| Cash across accounts | Non-archived checking + savings + cash |
| Credit owed | `Σ max(0, −balance)` for credit accounts |
| Available credit | `Σ max(0, limit − owed)` for credit accounts with a limit |

The hint also counts tracked credit cards.

### Account rows

Each row shows the account kind dot — painted with the account's chosen colour when it has one — name, kind label, credit limit when present, a utilization bar for credit cards, the display balance and an available/owed label.

Display rules:

- credit: `max(0, −balanceCents)` labelled “owed”;
- non-credit: signed balance labelled “available”; a negative non-credit balance is styled red.

Credit utilization is `min(100, round(displayBalance / limit × 100))`, shown only when the limit is a positive number.

A credit card with its cycle recorded also prints a second line:

```text
$412.30 due · closes Oct 18 · due Nov 8
```

The amount is `max(0, last_statement_balance_cents − payments recorded since the close)`, so a payment logged early reduces it. When the APR and minimum payment are set, the row adds a payoff line — `19 mo at minimum · $263.14 interest` — or says the minimum never clears the balance when the payment cannot cover the month's interest. Missing terms print nothing rather than an estimate.

### Add / edit account

Fields:

- **Account name** — required.
- **Bank or institution** — free text with a datalist of existing institutions.
- **Type** — checking, savings, cash, investment, credit.
- **Starting balance** — create only. For credit cards the label becomes “Balance owed today” and a positive entry is stored as a negative balance.
- **Credit limit** — credit cards only.
- **APR** — credit cards only. A percentage between 0 and 100, stored in basis points; validated on the field.
- **Minimum payment** — credit cards only. The monthly figure the card asks for; drives the payoff estimate.
- **Last statement balance** — credit cards only. What the last statement asked for; drives the amount due.
- **Statement closes on** / **Payment due on** — credit cards only. Days 1–31; the due date is resolved as the first due day after the close date, so either ordering works. A hint explains that the cycle and APR drive the due queue and the payoff estimate.
- **Mine only for** — any live sinking fund, or **Nothing in particular**. Choosing a goal makes the account dedicated: its balance becomes that goal's progress, a hint explains that money parked here is spent when the goal is funded, and the account drops out of the spendable pool by default. This is the same relation the goal dialog's **Funded by** picker writes, seen from the other side; whichever end you edit last wins, and an account never funds two goals.
- **Safe to spend** — Automatic / Always count it / Never count it. Automatic follows the account type (checking, savings and cash are included; investment, credit and dedicated accounts are not), and an explicit choice wins in both directions.
- **Colour** — eight swatches plus **Automatic colour**. The chosen colour paints the account's dot on the Accounts list; *Automatic* stores nothing and lets the account type decide, so an account that has never been touched keeps the type colour and a v4 database shows no change at all.

Both purpose fields appear on create *and* edit, and are written as one pair with the colour so the dialog cannot save a purpose change without its pool consequence.

Editing cannot change the starting balance. The subtitle explains that corrections use an adjustment entry so the opening balance stays intact.

### Adjust balance

The dialog asks **What changed?** first. The answer decides the ledger memo and category, so reports can tell a gain from a typo fix:

| Reason | Memo | Category | Offered on |
| --- | --- | --- | --- |
| Correct a mistake | Balance adjustment | Adjustment | Every account |
| Rounding or small difference | Rounding adjustment | Adjustment | Every account |
| Interest earned | Interest earned | Income | Checking, savings, cash, investment |
| Interest charged | Interest charged | Adjustment | Credit |
| Investment gain | Investment gain | Investing | Investment |
| Investment loss | Investment loss | Investing | Investment |

A gain or earned interest must raise the balance, and a loss or charged interest must lower it; the form refuses the opposite direction instead of mislabelling it.

It also takes a target balance and a date. On a credit card there are three ways to say the same thing:

| Mode | You type | Target owed becomes |
| --- | --- | --- |
| Amount owed | The amount owed | The typed amount |
| Available credit | The unused part of the limit | `limit − typed` |
| Utilization | How full the card is (0–100); typing `5` means five per cent | `round(limit × typed / 100)` |

Available credit and utilization need a credit limit; without one the form only offers the amount itself. Every mode previews the resulting owed, available and utilisation figures before saving, and clamps available credit and percent at zero.

All of that lives in one shared function, `resolveAdjustBalance` in `src/shared/adjustments.ts`, which the desktop dialog and the phone sheet call alike: it returns the target in the ledger's signed cents, the delta, the one-sentence refusal, and the figures for the preview, so neither device can read the same typing differently.

It then computes:

```text
delta = target − current derived balance
```

If the delta is zero, it reports “That balance is already correct” and writes nothing. Otherwise it posts one `adjustment` transaction for the delta, carrying the chosen reason's memo and category — “Interest earned” as Income, “Investment loss” as Investing, and a plain fix as “Balance adjustment” under Adjustment. For a credit card, the typed amount owed is negated before comparison — a negative “owed” entry records a credit balance in the card's favour.

This keeps every correction visible in the spreadsheet.

### Pay a credit card

Available on live credit accounts only, on either device.

- Source accounts come from `cardPaymentSources` in `src/shared/accounts.ts`: active, non-credit, non-investment accounts. With none of them, the form names the problem and the button stays off.
- The default amount is the current amount owed.
- The action posts a paired `transfer`: negative leg on the source, positive leg on the card, memo `Payment · <card name>`, category **Debt**.
- Paying more than owed is allowed; the card balance becomes positive and displays as zero owed.

### Which accounts a picker offers

Not every picker lists every account, and the difference is deliberate:

- **Deposit and routing destinations** (paycheck deposit, plan moves, the account a goal's money is spent from) offer live checking, savings and cash accounts. Money has to land somewhere spendable; a credit card or brokerage account is a different instrument, not a place a paycheck is deposited, so `fundableAccounts` excludes both.
- **“Paid from” on a bill, and the account select in the entry dialog, stay wider.** A bill can legitimately be charged to a credit card, and an entry can be a transfer onto that card (paying it) or into an investment account. Restricting those lists would make real ledgers impossible to record, so every live account remains selectable there.
- **Money hints use the one currency from Settings.** Every money field formats its example with that currency (`Enter 12.34 for $12.34`) instead of a hard-coded symbol, so a EUR ledger is never explained in dollars.
- **Every money field is typed as money.** Bill, entry, goal, account, card and adjustment amounts accept digits and separators, show a decimal keypad on touch devices, and settle on one exact form when the field is left (`1,850` → `1850.00`, `12,50` → `12.50`). Typing keeps the commas and periods already entered, so a grouped figure survives keystroke by keystroke; letters and currency symbols never reach the field, at most two decimals are kept, and a string the parser cannot read is left as typed rather than rewritten. A ledger entry additionally accepts a leading minus for an expense.

### Account history

Clicking an account's name, or its **History** button (on archived rows too), opens the Spreadsheet narrowed to that account: every entry that touched it, in and out, newest first — expenses, income, bill payments, card charges, transfers both ways, split-transfer legs, card payments, investment entries, adjustments, round-up sweeps and paycheck routing. The page is the ordinary ledger grid with the account preselected in its **Account** box (see **Account history view** under [Ledger grid](#ledger-grid)), so rows edit and delete exactly as they do there and **Add entry** starts on that account when it can take one. Pocket opens the same view from **History** on the account sheet.

### Lock an account

The lock button on an account row freezes it ([ADR 0034](decisions/0034-a-locked-account-is-frozen-money.md)). A locked account stays on the screen with its balance and counts in total wealth, and its row reads *locked: nothing moves in or out*. It is never spending money, so Safe to Spend leaves it out whatever its own setting. Every picker that leads to a write leaves it out, Pay card and Adjust balance are hidden on it, and both devices refuse any new entry, transfer or split line into or out of it, any bill or paycheck pointing at it, and any edit or delete of an entry recorded in it, with *That account is locked — unlock it before using it here*. Its name, bank and colour can still be edited. Locking also switches off a round-up sweep aimed at it. Press the button again to unlock it. Pocket has the same **Lock** / **Unlock** on the account sheet.

### Account floor

A checking, savings or cash account can carry an optional **floor**, the least it should ever hold ([ADR 0035](decisions/0035-a-floor-is-money-the-app-will-not-offer.md)). It is set as **Floor (optional)** in the account dialog, in dollars and cents; blank means no floor, and `0` is a floor that stops the app offering an overdraft. Credit cards (whose equivalent is the credit limit) and investment accounts take no floor.

- **Usable money.** Wherever the app says what can be spent or moved, it uses `usable = balance − floor`, never below zero, and shows the floor beside it: "$110.00 usable · $90.00 floor" for $200 with a $90 floor. That covers the Safe to Spend pool (each account's usable settled cash; the breakdown adds "after $X kept as floors"), the account rows on Overview, Accounts and Pocket, the Transfers and split-transfer pickers and their *after* lines (and the **All usable** chip), the entry dialog's account hint, Pay card, and the goal funding pickers and dedicated-account lists. An account without a floor reads exactly as before.
- **Nothing is hidden.** The balance, the ledger, total wealth, cash on hand and a dedicated account's goal progress all use the full balance.
- **Going under it.** A new entry, transfer, split, card payment, bill payment or plan move that would leave the account below its floor asks *Go under the … floor?*, naming where it lands, with **Save anyway** or Cancel. Money coming in never asks, and landing exactly on the floor is fine. Pocket shows the same sentence in the sheet and turns the save button into **Save anyway** for a second tap. Editing an existing entry in the grid does not ask.
- **The app's own moves.** A round-up sweep that would take the spending account under its floor is skipped on both devices.

### Remove an account

**Remove** asks first, and the question counts what actually leaves. The number is the rows the ledger retires, not the rows filed under this account: a transfer's twin leg and the sweep leg a rounded-up purchase owns can stand in another account and go with them. So an account with 3 entries can honestly say *Delete account and 5 entries* when one of its legs has its twin in Savings. When the read fails the dialog says *every entry recorded in it or linked to it* rather than naming a figure it cannot check, and the delete button waits until the count is back. **Archive instead** sits beside it and keeps every entry.

On delete-with-entries:

- the account's own transactions, each transfer twin and each sweep leg it takes are soft-deleted, and any bill whose payment disappeared has its claims for the month re-derived;
- bills, goals and paychecks referencing the account have the reference set to null;
- the account is soft-deleted;
- balances, cash and credit totals stop including it.

---

## Paycheck allocator

The allocator is a modal wizard opened from the sidebar or any “Route a paycheck” action. Opening it resets all fields from current settings.

### Step 1 — Income

Fields:

- paycheck amount (large currency input; Enter advances when positive);
- pay date (defaults to today);
- source (defaults to “Payroll”);
- deposit account (defaults to the account chosen in Settings → Paycheck, falling back to the first non-archived checking account, then the first non-archived checking or savings account; the list offers checking, savings and cash accounts);
- pay cadence (defaults to the saved cadence).

The step also previews the wall reserve: “Next we hold back X for the Priority Wall”, and, when a payday label is set, names the paydays — “Paydays: 15th and last day — edit this label in Settings.”

If the Same amount, date and account were already routed, the wizard shows a **duplicate warning** and the button becomes **Confirm duplicate**; only the confirming click passes `allowDuplicate`, so a double-click cannot reserve the wall twice.

Validation before advancing: the amount must be greater than zero. The commit also requires a deposit account.

### Step 2 — Priority Wall

Shows:

- the number of active bills;
- the total reserve for the selected cadence **on the pay date entered in step 1** — a bill scheduled onto one paycheck appears at its full monthly figure there and at nothing on the other check of the month;
- an expandable per-bill breakdown that lists every active bill, showing **$0.00** for one an earlier cheque already claimed this month or one already paid this month, so it is not charged twice;
- true surplus = income − funded wall;
- a shortfall warning when the wall exceeds income.

Payments count when they fall in the **same calendar month as the pay date**, not the day the screen is read: a cheque dated 13 November is not released by a payment made on 31 October, and one dated 31 October is.

A shortfall does not block the wizard, but the plan has no surplus and every split is zero. Committing such a paycheck is allowed; it records the partial wall funding and a shortfall health value.

### Step 3 — Distribute

Four percentage controls, each with a slider and a number input:

- savings;
- investments;
- sinking funds;
- debt payoff.

All are clamped to 0–100 by the component and by the domain layer. The component also caps each control at **100 minus the other three**, so the four can never total more than 100%: with debt at 90, the other three sliders stop at 10 and typing 100 into savings snaps to 10. Space freed by one bucket is immediately available to the others.

The panel shows:

- the true surplus;
- the cent amount for each split;
- a routed-percentage summary: `splitTotal% of True Surplus`, with `100 − splitTotal` staying guilt-free, or an over-allocation warning;
- “Round every bucket to whole dollars”;
- the guilt-free amount;
- goals funded from this check, with remaining need;
- plan warnings.

If the splits add up to more than 100%, the route button is disabled and labelled “Splits exceed 100%”. The pure allocator would scale them proportionally, but the per-control cap means the UI cannot reach that state; the guard stays for imported or hand-written settings that already total more.

The step also states what the button does: WageRoute records the plan against the deposit and does not move money between accounts or pay bills. There is no paired transfer behind a route; the ledger entries that move money are the ones the user records ([ADR 0013](decisions/0013-a-route-is-a-plan-not-a-movement.md)).

### The algorithm

In order:

1. Clamp income to ≥ 0 and round to cents.
2. Compute the Priority Wall reserve from **active** bills, the selected cadence and the paycheck's own date (`billFundingReserveCents` per bill), passing the payments dated in the pay date's month and already linked to the bill so a fully paid bill withholds nothing and a part payment withholds only the remainder.
3. Fund the wall up to income. If income is short, stop: all other buckets are zero and health is `shortfall`.
4. Compute the true surplus.
5. Compute each split as `round(surplus × percent / 100)`.
6. If the requested splits exceed the surplus, scale them with largest-remainder apportionment so the cents still sum exactly.
7. Sort goals by priority, date, name and fund each up to its remaining need.
8. Sweep unused goal budget into savings.
9. If whole-dollar mode is on, floor savings, investments, debt and each goal funding to whole dollars.
10. Recompute goal total.
11. Leisure = surplus − savings − investment − goals − debt.
12. Health: `shortfall` if the wall was not covered; otherwise `tight` when the paycheck is fully spoken for (income is zero or nothing is left after the bills and splits); otherwise `covered`. Saving almost everything on purpose is `covered`, not tight — the bills are funded and the choice was deliberate.

The identity `priority + savings + investment + goals + debt + leisure = income` always holds.

### Warnings

| Code | Meaning |
| --- | --- |
| `shortfall` | The paycheck cannot cover the wall |
| `splits_scaled` | Requested splits exceeded the surplus and were scaled down |
| `goal_overflow` | Goal budget remained after all goals were funded and swept to savings |
| `no_bills` | The wall is empty |
| `no_goals` | No goals exist, so the goal share became savings |
| `tight_margin` | The paycheck is fully spoken for: nothing is left after the bills and splits |

The UI suppresses `splits_scaled` when the user's own split total is over 100%, because the over-allocation message is clearer.

### Commit

On submit:

1. Validates income > 0, deposit account present and splits ≤ 100.
2. Saves `payCadence`, the four split percentages and `wholeDollarBuckets` to settings.
3. Calls `commitPaycheck` with the draft.
4. On success, closes the wizard, switches to Overview and shows “Paycheck routed”.
5. On failure, shows the error and leaves the wizard open.

The commit writes one `paychecks` row, one allocation row per positive line, and one `income` transaction on the deposit account. It does **not** move money to savings, investments, goals or debt. Those movements remain manual transfers or spending decisions.

Because settings are saved before the commit, a failed commit can still update the saved cadence and splits. This is intentional: the user's preferred split is a preference, not part of the paycheck transaction.

---

## Transfers

The dedicated **Transfers** screen (`transfers`) moves money between two accounts in a single movement.

### Capabilities

- **Single-step movement**: Select source and destination accounts, amount, date, a category and an optional description. The category box suggests the ledger's categories and takes a new name (`Round-up`, say). Both legs are filed under it, and it stays filled in for the next transfer. A small labelled move, like a round-up, is therefore one entry ([ADR 0032](decisions/0032-a-typed-category-is-the-persons-label.md)).
- **Split transfer** ([ADR 0033](decisions/0033-a-split-transfer-is-ordinary-transfers-saved-together.md)): **Several accounts** at the top of the form sends one source to up to 20 accounts at once. Each line takes an account, an amount, a category and a description. The **Total to move** and the source's balance afterwards update while typing, so the owner knows the lump sum to move between banks. An optional **Through** account records the hop: the total moves from the source into it, then each other line moves on from there, and a line naming it is the share that stays. Saving writes every line as an ordinary transfer in one SQL transaction, so a refusal on any line saves nothing. The refusals are shared with the phone: no card as the source or the through account, no account on two lines, no line back to the source, and an amount on every line. Every leg of a split shares a split group. Recent transfers shows the split as one line (source ➔ every account it reached, *Split · N transfers*, the total that left the source), the spreadsheet tags each leg *Split ×N*, and deleting any part deletes the whole split, with the confirmation counting every row. A transfer's amount, date, note and category can still be edited on its own.
- **Split a total**: the split form asks **Add up the lines** (the split above) or **Split a total**. *Split a total* starts from the **Total to move** and shares it out: each line has a slider and a typed field, **Share by Amount** or **Percent**, and the readout beside each slider shows its dollars and percent while it moves. The box under the lines shows what is shared out and what is *left to place* or *over the total*, and the save stays off until the lines equal the total. **Split evenly** shares the total to the cent ($500 three ways is $166.67, $166.67, $166.66) and says which line rounding moved; **Take the rest** puts what is left (or takes back what is over) on one line. Percent lines follow the total if it changes; amount lines keep their amount. Switching between the two modes carries the figures across. Saving is the same split transfer, with the same refusals and the same all-or-nothing save. The arithmetic is shared with the phone (`src/shared/splitTotal.ts`).
- **Account swap**: A one-click swap button inverts the from and to accounts. It is disabled when the destination is a credit card.
- **A card only receives**: credit cards are left out of **From account**, and both devices' writers refuse a transfer out of one. Paying a card is a transfer into it; spending on it is an expense.
- **Live balance previews**: Previews the current balance and the post-transfer balance on both accounts simultaneously (including debt reduction for credit card accounts).
- **Quick-amount presets**: One-click chips for common increments (`+$50`, `+$100`, `+$250`, `+$500`) plus contextual shortcuts to pay a card in full or transfer the entire available balance.
- **Ledger-backed**: Records two linked transaction legs with a shared `transfer_group_id` atomically.
- **Recent transfers table**: Displays recent transfers with date, route (source ➔ destination), category and description, amount, and deletion actions that remove both legs together.

---

## Spreadsheet

### Tabs

The toolbar switches between:

- **Transactions (N)** — the editable ledger. `N` is the number of entries matching the current filter, so it changes as the filter does and is not capped at the page.
- **Next 90 days (N)** — a read-only projection.

The hint text changes with the tab.

### Ledger grid

The ledger is queried, not filtered in the renderer: every filter, the sort and the page go to `transaction:query`, which returns one page of rows and the number of matches. The grid therefore holds 100 rows at a time and can page through the whole table, not the 500-row snapshot.

**Filter bar** (`role="search"`, labelled **Filter the ledger**): a search field matching description or category text, From and To dates, Account, Kind, Category and Sort — **Newest first**, **Oldest first**, **Largest amount** (by absolute value) or **Smallest amount** — plus **Clear**. Changing any filter resets to the first page. The empty state offers **Clear the filter**; with no entries at all it offers an add action.

**Show window.** The **Show** box (*Last 30 days*, *Last 90 days*, *Last 12 months*, *Everything*) sets how far back the grid looks by default. It is saved with the other settings (`ledgerWindow`, default *Last 90 days*). Older entries are hidden, never deleted or archived: every balance, total and export still counts them. When the window hides something, a note under the bar says from which day it shows and how many older entries are out of sight, with **Show everything** beside it. A From date typed in the filter bar is a deliberate look and wins over the window, so the box greys out while one is set. If nothing falls in the window, the grid says *Nothing recent* and offers the same button instead of claiming the ledger is empty.

**Columns:** Date, Account, Kind, Category, Description, Amount, Balance after (account history only), delete action.

- Click or double-click a cell to edit in place.
- Date uses a native date input and accepts only `YYYY-MM-DD`.
- Account and Kind use selects; both are read-only on a paired transfer row.
- Category is a text editor with a `datalist` of existing category names; the typed or picked name is resolved back to its category id, so reports stay grouped. Description uses a plain text editor; a row whose entry names a bill or goal shows that name as a small tag after the text.
- Amount parses through `parseMoneyToCents`; invalid input cancels the edit.
- Each changed cell produces a patch containing only the fields that changed, then calls `updateTransaction`.
- Delete asks for confirmation, and the question counts the rows that actually leave the ledger, not the one ticked: the desktop asks the database, which is the only place that can see a transfer's twin and the sweep legs a rounded-up purchase owns. A plain row asks *Delete this entry?* and names it; a leg asks *Delete both legs of this transfer?*; a purchase that swept twice asks *Delete 3 entries?* and its button reads **Delete 3**.

**Account history view.** Whenever the Account box names one account — from the box itself or from an account's **History** — the page becomes that account's history ([Account history](#account-history)): the header reads *Account history* and the account's name, with a **← Accounts** button, and a strip above the grid shows **Balance now** (a card: **Owed now**, as on the Accounts screen) with the kind, any floor as *usable · floor*, and *archived* when it is; **Money in** and **Money out** (a card: **Paid onto the card** and **Charged**) summed over every entry the filter keeps, labelled with the period (*Since Aug 15*, *All time*); and a **Locked** tile when the account is locked. The grid gains a **Balance after** column (a card: **Owed after**, the debt as a positive figure): the account's balance right after each row. It is the account's own running balance — the starting balance plus every live entry up to that row, ordered by date, then time written, then id — so the newest row always ends on the balance the Accounts screen shows, and a search, type or date filter hides rows without changing any row's figure. A balance under the account's floor is shown red with *Under the $X floor*. The query stays paged: the balance is a window sum over that one account's entries through `idx_transactions_account`, and only the page's rows come back. The Show window applies as everywhere else; an account with no entries at all says *Nothing on this account yet*. Clicking the sidebar's Spreadsheet goes back to every account. Any transfer row, in either view, names the other account after its description: *to Visa* on the leg that left, *from Savings* on the leg that arrived.

**Paging and selection.** The footer prints the visible range (`1–100 of 520`), the page number and previous/next controls. A header checkbox selects every row on the current page only; the bar above the grid reads `N entries selected` and offers **Clear selection** and **Delete selected**, which asks one confirm and then removes those rows together with any twin or sweep they drag along — so the number the confirm names can be larger than the number of rows ticked, and is the number the toast reports as removed. A selection does not survive a page change or a new filter.

### Projections

`projectUpcoming` runs over active bills and all goals for the next 90 days:

- **Bills** start at `nextDueOn` when it is on or after today, otherwise at the next occurrence of `dueDay`. They repeat by frequency up to the horizon, with a guard of 400 occurrences per bill.
- **Goals** appear when they have a target date within the horizon and a positive remaining amount. The row amount is the remaining amount, not the target.
- Rows are sorted by date, then name.
- The grid is read-only and shows Date, Type (Bill/Goal), Name, Category, Amount.

### Add entry dialog

Fields: date, account, kind, destination account (transfers only), bill (bill payments only), goal (goal funding only), amount, category, description. Category offers the existing category names as a `datalist` and resolves the typed text to its id; a new name becomes a new category through `ensureCategory`.

Amount direction:

| Kind | Stored amount |
| --- | --- |
| Income | `+abs(typed)` |
| Expense, bill payment, transfer, goal funding, investment | `−abs(typed)` |
| Adjustment | the typed sign, unchanged |

Validation:

- account required;
- amount required and non-zero;
- transfers require a different destination account;
- a bill payment requires a bill, and goal funding requires a goal.

A **bill payment** names the bill it settles: the repository checks that the bill exists and belongs to the user, writes `bill_id`, and closes the bill's reservation for that cycle, which also stops its reminder. An **expense** or **adjustment** may carry a bill id from an import, but only the first two kinds reconcile the claim — an adjustment is a note, not a payment. **Goal funding** records `goal_id` as a label on the entry; the goal's progress still follows its dedicated accounts. Changing the kind clears the picker, so a stale link cannot be posted silently.

Transfers create both legs, and an expense may trigger a round-up. The dialog closes only once the store has confirmed the write; a rejected save keeps the dialog open with its error in place. In the ledger, an entry with a bill or goal shows a small tag with that name beside its description.

### Empty states

- No ledger rows: “No entries yet” with an add action.
- No projections: the grid simply renders zero rows.

---

## Settings

### Profile

The first card sets the name the Home screen greets you with. It is trimmed, capped at 60 characters, and refuses line breaks so the greeting stays on one line; saving an empty field is allowed and restores the plain **Good afternoon**. The name lives in the local database with the rest of the ledger and travels in a backup. **Save name** appears only when the draft differs from what is stored, and the field follows an import or an erase that replaces the user row.

### Where your data lives

The ledger is one SQLite file — plus `ledger.key.json` beside it when the owner turns encryption on. It lives in WageRoute's own per-user folder by default, and the **Where your data lives** card can point it at a folder the user chooses — a NAS share, an external disk, or a folder that Google Drive, Dropbox, OneDrive or iCloud already syncs.

- **Choose another folder…** opens the directory picker and inspects the choice. A folder with a ledger can be **opened** (adopt: the ledger on this computer is left untouched), an empty folder can receive **Move my data here** (copy the current ledger, keeping a `pre-move-*.db` safety copy in the backups folder beside the ledger it leaves) or **Start empty here** (a fresh profile in that folder). An encrypted ledger moves with its key file: the copy is taken with the same data key, and the marker is written into the new folder before anything is read back.
- **Move it back to this computer** copies the current external ledger over the local one after writing a `pre-return-*.db` safety copy, then returns to the default folder.
- Every switch validates the folder (exists, writable, not in use), refuses a ledger from a newer schema, writes `storage.json` outside the database and **restarts** WageRoute. The next launch opens the chosen file through the normal boot path.
- The folder is locked while WageRoute runs (`wageroute.lock`, refreshed every 30 seconds). A second computer is told which machine holds the lock instead of opening the ledger. A lock that has not been refreshed for three minutes is treated as abandoned. If the running app loses the lock, it closes the database and quits rather than overwrite the new owner.
- A folder on anything other than the default per-user location opens with rollback journaling (`journal_mode = DELETE`, `synchronous = FULL`, no mmap), because WAL's shared-memory and locking assumptions do not hold on SMB, NFS or a cloud-sync client. This is slower and deliberate.
- If a recorded folder is missing at launch, WageRoute shows a dialog naming it and quits. It never falls back to the local copy, because two divergent ledgers would be worse than a clear error.
- The app warns, in the confirmation dialog, that only one computer may have the ledger open and that a sync tool can create conflict copies; WageRoute can only see the file it opens. See [ADR 0022](decisions/0022-the-ledger-can-live-in-a-folder-you-choose.md).

### Appearance

Four choices in Settings → Appearance, presented as a radio group — **Dark**, **Light**, **Glass**, **System**. All three palettes draw the same layout (the frosted pane, the icon rail, rounded tiles, pill controls, Quicksand); only the colours differ. It is one tab stop: the arrows move the selection between options, Home and End jump to either end, and only the checked button is in the tab order. System follows `prefers-color-scheme` and switches live across a running app, because the preference is read through `useSyncExternalStore` rather than sampled once at startup. The resolved theme is written to `document.documentElement.dataset.theme` and cached in `localStorage['cfr-theme']` so the next launch paints the right palette immediately. Settings remain the source of truth; the cache is only a first-paint hint. On macOS, Glass is the system's own frosted glass: the window turns see-through and macOS blurs the desktop behind it (the material Control Center uses), with a dark tint and darker, rimmed tiles so text stays readable on any wallpaper. Elsewhere, and on a Mac with *Reduce transparency* on, Glass keeps its painted backdrop.

### Money

- **Currency** — the code every amount is formatted in. The select offers the common ledger currencies above; a backup that carries another valid ISO code keeps it and is listed rather than silently replaced. `parseSettings` rejects anything that is not a three-letter code `Intl` knows, so a typo cannot become a ledger that shows one currency and no error.
- Changing the currency changes the symbol, grouping and decimal places only. Amounts already recorded are **not** converted and no exchange rate is fetched; a ledger kept in euros but switched to dollars reads the same numbers with a different sign.

### Round-up

- Toggle “Round up debit spending”. It is disabled when no active savings account exists, with a shortcut to Accounts; turning it on preselects the first active savings account.
- Choose the destination savings account. When the saved destination is archived or is no longer a savings account, the switch reads off and the select says the destination needs re-choosing before sweeps resume; when no destination was ever chosen, the select simply asks for one.
- Choose which purchases round up: **All accounts** (every checking and cash account, the default) or **Only some**, with a tick list of the live checking and cash accounts. Switching to *Only some* starts with one account ticked, and the last ticked account cannot be unticked, so the pick is never silently empty; turning the switch off is how to stop every sweep. A picked account that is archived drops out of the list shown but stays in the saved pick, so restoring it restores the choice.
- Choose the increment: 1, 2 or 5 in the ledger's currency, labelled with its symbol (`$`, `€`, `£`, `CA$`, …).
- The hint shows a live example in the chosen currency, e.g. “A $12.40 coffee sweeps $0.60.”

Rules enforced at write time:

- only `checking` and `cash` source accounts trigger a sweep, and when `roundUpSourceIds` names accounts, only those (`roundsUpFrom` in `src/shared/settings.ts`, asked by both the desktop and the phone writer);
- the destination must be active and must not be credit or investment;
- the destination cannot be the source account;
- the sweep is `increment − (|amount| mod increment)`, and zero when the amount is already divisible;
- the sweep is a paired transfer with category `Round-up` and memo `Round-up · <original memo>`;
- only newly created negative expenses trigger it. Editing an existing expense, importing entries and logging a bill payment do not.

### Paycheck

- **Pay cadence** — weekly, biweekly, semimonthly or monthly. It is the same setting the Priority Wall and the allocator read; the wall's summary line and the allocator's step-1 hint name it.
- **Payday label** — free text such as `15th and last day`. It is a label, not arithmetic: it appears next to the cadence on the wall and in the allocator's step-1 hint, and never changes a reserve. Saved on blur, trimmed, and an all-blank value clears it.
- **Pay schedule anchor** — one real payday as a date. Weekly and biweekly checks are projected from it, so the wall's **Next check** date and reserve column stay on the weekday the user is actually paid and a third check in a month counts as surplus. Clearing the field returns the wall to day-of-month slots. Unlike the label, this value is read by formulas; invalid dates read as blank.
- **Default paycheck account** — the deposit account the allocator preselects. The list offers active checking and savings accounts plus **First checking account**, which restores the built-in fallback. An archived or deleted pointer falls back to the first non-archived checking account rather than failing.

### Data

Three actions:

- **Export full backup** — a dialog first, because a file that leaves the computer is a different exposure from the ledger on disk. *Plain JSON* is the default and writes exactly what it always wrote; *Sealed with a passphrase* takes the phrase twice — the same `passphraseProblem()` rule and the same mismatch sentence as the encryption card — and writes a `wageroute-envelope` file under AES-256-GCM whose name ends `-encrypted.json`, with the marker, parameters and the export date left in the clear so the file identifies itself without the phrase. Each choice prints its own honest line: a plain file is readable by anyone who can read it, a sealed one can be guessed at offline by whoever holds it. Then the JSON save dialog, default `~/Documents/wageroute-backup-YYYY-MM-DD.json`. Nothing in WageRoute recovers that phrase, and it is not the ledger's passphrase unless it was typed the same.
- **Export transactions CSV** — CSV save dialog, default `~/Documents/wageroute-transactions-YYYY-MM-DD.csv`. Memo, category, account name and institution are written as text cells with any leading `=`, `+`, `-`, `@`, tab or carriage return prefixed by an apostrophe, so opening the file in a spreadsheet evaluates nothing; amounts stay numeric. Importing the file back strips exactly one leading apostrophe from those cells, so a round trip returns the original text — and a memo that genuinely begins with an apostrophe keeps it. **There is no sealed CSV:** the cipher lives in the JSON envelope only, so a CSV is always plaintext whoever holds the file.
- **Import data** — open dialog accepting `.json`, `.csv`, `.ofx`, `.qfx` and `.qif`, then the import wizard. A CSV with no Account column and any OFX/QFX file are read as a statement; a QIF is read as one account's Quicken history.

Both exports are written to a temporary file, flushed and renamed into place, so a failed or interrupted export leaves the previous file untouched instead of a half-written one. The file is created mode `0600` on macOS and Linux; on Windows it inherits the user profile's ACL.

An **encrypted ledger does not make its exports encrypted.** The seal is chosen per file, and turning encryption on changes nothing about what a plain export contains — which is the reason the export dialog exists rather than a silent rule.

### Import wizard

The wizard has three steps — choose file, missing info, review — and the same component serves the first-run "Import a backup" button on the dashboard. A sealed backup makes it four: the passphrase is asked before anything is counted, because nothing can be counted until it is given.

- **A sealed file is opened before it is read.** `data:preview` answers `sealed` with the token and the export date instead of counts, and the wizard shows *Open an encrypted backup* — the file name, the phrase box, and no row information at all, because the rows are under the cipher. **Open it** writes nothing; unlocking only lets the wizard count, and the import still needs its own press. A wrong phrase names itself on the field and stays on the same box; a file that is not damaged-but-readable answers *that is not a problem the passphrase can fix* rather than asking again, because inside AES-GCM a wrong phrase and a wrecked file look the same and the wizard distinguishes them only by the code the reader returns. The hint says there is no reset and no copy kept.
- **Missing info** shows one card per row that cannot import as it stands, with an editor per question: text, amount, whole number, date, an enum dropdown, or a dropdown of local rows for a foreign key (with **Leave unlinked** where the column allows NULL). CSV account names that match nothing are grouped into one question per name covering every line that shares it.
- **Statements** (OFX 1.x/2.x, QFX, QIF, and any CSV without an Account column) are read as one account's history: the wizard prints the bank (or the QIF's account name), masked account number, covered date range and closing balance when the file states one, lists lines it left out (bad dates, zero amounts, transfers, and an investment statement's trades and holdings), and asks a single question — which local account these lines belong to. Nothing is pre-selected and **Import** stays disabled until you answer, because a statement's account number is not a local account name and a guess would post money into the wrong balance. A bank, card or loan statement's cash lines import; a loan's outstanding principal and an investment's holdings never do. A QIF naming more than one account is refused. Amounts are read without assuming one locale: `12,50` is twelve fifty, `1,250` is one thousand two hundred fifty, both separators together follow the rightmost one (`1.234,56`), and grouping that fits neither pattern is refused rather than guessed.
- **Closing-balance check.** When the statement carries a closing balance and a closing date, the import compares the bank's figure with the account's balance on that day *after* the lines land. If they agree, the toast says so and nothing else happens. If they differ, a dialog names both figures and the gap and offers one adjustment dated on the closing day; **Leave it** writes nothing. A card statement prints what is owed as a positive number while the ledger holds debt as negative, so the comparison converts it first. Entries recorded after the closing day are never touched.
- Each card offers **Leave this row out** (or **Leave these lines out** for CSV). Filling an answer in patches the row; leaving it blank drops the row instead of failing the import.
- An answer is checked as you type with the same rules the import will apply: a bad amount, date, choice or link is named on its field and keeps **Import** disabled, so the review cannot promise a row the confirm step would drop.
- **Review** names what is being imported, echoes the values you supplied, lists only the rows you deliberately left out under **Not imported**, and names any row still incomplete in one alert (up to three names plus a count) that points back to **Missing info**. Each row is explained once. A backup also prints the date it was exported on; one from the future is labelled and read as today.
- A file with nothing missing skips straight to review, so a clean WageRoute backup is still one click.
- Rows that pass the wizard but break a database rule anyway are reported individually; the rest of the transaction commits.

The file path stays in the main process between the two steps — the renderer only ever holds a single-use token. See [docs/IMPORT-EXPORT.md](IMPORT-EXPORT.md#the-import-wizard).

The database path is displayed below the actions. Settings → About shows the running version (a local build reads `X.Y.Z-dev`).

### Encryption at rest

An **Encryption at rest** card sits between *Where your data lives* and the Emergency fund pointer. It is opt-in and off by default: nothing in the app encrypts a ledger the owner did not ask it to encrypt.

- **The state is read, not remembered.** The headline is `Not encrypted`, `Encrypted — this computer opens it without asking`, `Encrypted — only the passphrase opens it`, or `Encrypted — this computer or the passphrase opens it`, built from the ledger file's first bytes and the `ledger.key.json` marker beside it — not from a setting. While that read is in flight the card says `Checking this folder…`. A key file with plaintext pages (`staleKeyFile`, what an interrupted change leaves) is disclosed as one rather than hidden; a half-finished change (`pending`) prints what it was and tells the user to relaunch before pressing anything, because the next launch reconciles it.
- **Encrypt my ledger…** asks who holds the key first: *This computer*, *A passphrase*, or *Both*. *This computer* is withheld when the system offers no keychain (`deviceAvailable` is false on a headless or containerised launch) and the card prints the reason instead of leaving an option unexplained. A passphrase is checked before the write: at least 10 characters, at most 1024, not one character repeated — the same `passphraseProblem()` the main process applies, so the two boxes cannot disagree. The confirm dialog says the whole ledger is rewritten as ciphertext and WageRoute restarts when it is done; the button stays busy after that, because the reply only announces the restart.
- **Turn encryption off** is the same rewrite in the other direction, plus deleting the key file, plus a restart, and says so before the button is pressed. It is the action that returns the file to readable-by-anybody, so it is a `danger` confirm.
- **The custody actions rewrite no page**: let this computer open it too, add / change / remove a passphrase, add / change / remove a PIN, open it with a fingerprint or face (Windows only), stop using it, stop letting this computer open it. Only the 32 key bytes are re-wrapped, so these are instant and repeatable. A removal is offered only while something that can stand alone would remain — the keychain, a passphrase or a PIN — and a fingerprint never counts as one ([ADR 0031](decisions/0031-a-fingerprint-is-one-more-way-in.md)); removing one asks first, in words that name what is left.
- **A PIN** is digits only, at least six. The sheet shows the warning that anyone with a copy of the file can try every PIN offline, and saving asks the owner to confirm that sentence in a dialog of its own. The launch prompt then asks for a *PIN*, a *passphrase* or *passphrase or PIN*, whichever the key file holds.
- **Fingerprint or face** is offered only on Windows. The button opens a small *Confirm it is you* window; Windows Hello asks up to three times (create, then two assertions that must give back the same secret), and nothing is written unless they agree. At launch it is tried after the keychain and before the typed prompt; cancelling it, or closing the window, goes to the typed prompt.
- **The honesty table is mandatory.** Every custody option renders `It protects against` / `It does not stop` / `If you lose it` — one block per way in that the ledger holds, headed by its name when there is more than one — from the one `CUSTODY_COPY` table in `src/shared/encryption.ts`, never from sentences of its own — the rule [ADR 0020](decisions/0020-there-is-no-app-lock.md) set and [ADR 0029](decisions/0029-encryption-is-a-choice-on-the-disk-and-on-the-way-out.md) extended to ciphers: an offer that implies more protection than it gives is a defect. Three standing hints repeat the boundary in the card itself: the `backups/` copies follow the ledger, moving the data folder carries the key file, an exported backup is *not* covered unless it was sealed with a passphrase, the phone keeps its own separate copy, and the whole thing is encryption of a file rather than a lock on the app — once the key is in hand WageRoute opens without asking, and the keychain answers to the login, not to a fingerprint.

A ledger that is encrypted and locked has no screen at all: the boot opens the file before it registers any ledger IPC, and a refused open loads the same bundle at `?mode=unlock` so the only writable surface is the passphrase field. See [ARCHITECTURE.md](ARCHITECTURE.md) and [ADR 0029](decisions/0029-encryption-is-a-choice-on-the-disk-and-on-the-way-out.md).

### About

- **Version** — `app.getVersion()`, the version baked into the running bundle, delivered over the `app:info` IPC channel. It is *not* read from the checkout's `package.json` at runtime, so a build launched from `release/` reports the version it was packaged as.
- **Database schema** — `SCHEMA_VERSION`, the last migration this build applies. A database at a lower `user_version` is migrated on launch; one above it is refused before any window opens, and the file is left untouched. The published `1.2.0` is schema 8 and the tree in this repository is 10, so the number is the quickest way to tell a build that has the encryption layer from one that does not — see the downgrade warning in [DEPLOYMENT.md](DEPLOYMENT.md).
- **Electron** — the runtime version the bundle carries, useful when a bug could be a runtime bug.
- **Buy me a coffee** — an `https://buymeacoffee.com/revax` link with `target="_blank"`. The main process denies in-app windows and opens only that allowlisted URL in the system browser, so the app never navigates away from the ledger and no other host can be reached through the handler.
- **Licence** and **Third-party notices** — open the packaged `LICENSE` and the generated `THIRD-PARTY-NOTICES.txt` in a scrollable dialog instead of sending the user to the repository. Both files are copied beside the packaged app as extra resources, so a build always carries the texts it is required to.

### Diagnostics

A **Diagnostics** card next to About prints version, schema, Electron/Chromium/Node, platform and architecture, whether the build is packaged, the database path and size, whether the ledger on disk is ciphertext and which wraps can open it, the backups and log paths, the last lines of `logs/main.log`, and how many rows each imported table currently holds. **Copy diagnostics** puts that report on the clipboard, and **Show details** reveals it as selectable text. Every value comes from the running process (`app.getVersion()`, `process.versions`, the live database, the file's own first bytes), not from the checkout, so the report describes the binary in front of the user. The encryption line is the part that earns its place: an older build meeting a keyed ledger and a genuinely damaged file both arrive as *WageRoute refused to open this*, and the report is where a support reply tells them apart. It carries the cipher name and which custody wraps answered — booleans, never a key, a salt, a wrap or a passphrase — and `src/shared/diagnostics.test.ts` fails the report if a long run of encoded text ever appears in it.

### Danger zone

**Erase all data…** starts a two-step confirmation. The first dialog counts what is deleted — the live database's own totals, so *This deletes 47 ledger entries, 2 accounts, 1 bill, 3 goals and 0 paychecks* rather than a general promise — and adds that settings go back to their defaults while exported backups and CSV files are untouched; **Continue** opens a second dialog with a final **Erase everything** button. The counts are `transactionTotal` and `paycheckTotal` from the snapshot, not the 500-row window the grid shows. The erase wipes the database, re-seeds a blank local user with default settings, and returns to the dashboard in the same blank state as a first launch.

The erase is physical, not a tombstone: every row is dropped and the file is compacted (`VACUUM`), so the previous contents are not recoverable from free pages or the write-ahead log. Before the wipe the main process writes one last-resort copy with `VACUUM INTO` to the app's `backups` folder (`pre-erase-<timestamp>.db`, newest three kept), and the dialog says so — a user who erases by mistake has a way back, and a user who wants the data gone can delete that file too. The live ledger itself cannot be recovered. A single row deleted elsewhere in the app is different: it is soft-deleted and still present in backups.

Encryption survives an erase, and that is deliberate. Whether the file is ciphertext is a property of the ledger, not a setting, so the *settings go back to their defaults* promise does not quietly switch protection off on the blank profile that replaces it; the key file is left where it is and `Turn encryption off` remains the way to stop it. The last-resort copy follows the ledger it was taken from — when the ledger is keyed, `VACUUM INTO` writes ciphertext and that copy opens with `ledger.key.json` beside it or with nothing at all once the key file is deleted, which is what makes *a user who wants the data gone can delete that file too* still true of the copy as well as the original.

### Safety copies

When a build opens a database from an older schema, it writes a consistent copy to `backups/` in the app data folder before migrating, named `pre-upgrade-<from>-to-<to>-<timestamp>.db`. The newest three are kept. If the database fails SQLite's `quick_check` at launch, WageRoute refuses to open or change it and says so rather than migrating a damaged file.

Once the schema is settled, every launch also keeps one copy per local calendar day, named `daily-YYYY-MM-DD.db`. An existing file for today is left alone — restarting the app does not write another — and the newest seven are kept, so a week of history survives without a manual export. The copy is written after the pre-upgrade copy and a failure is only logged: a full disk must not stop the app opening a ledger someone needs.

Every one of those copies is taken with `VACUUM INTO`, not the file-copy backup API, because SQLite's backup API refuses a database with a codec attached — and that is also why a copy of a keyed ledger is ciphertext. `backups/` is not a plaintext escape hatch from an encrypted ledger: it holds copies that need the same `ledger.key.json` to open, and none of them is useful on a machine without the key file.

The two transition copies are a separate rule, written beside the ledger in the data folder rather than in `backups/` — `pre-encrypt-<stamp>.db`, `pre-decrypt-<stamp>.db`. If the rewrite fails, that copy is renamed back over the ledger, which is what makes the failure reversible instead of merely disclosed; if it succeeds, the copy is deleted, so switching encryption on or off leaves no readable older copy of the ledger lying beside it.

A crash between those two outcomes is what the `pending` marker in the key file is for. The next launch decides from three facts — the promised direction, the file's first bytes, and whether the copy reads. If the ledger is still readable in the state before the change, nothing moved and the duplicate copy is discarded; if the ledger is half-written and the copy reads, the copy is renamed into place and the wrecked file is preserved beside it as `<the ledger file>.wrecked` rather than overwritten, because it is the evidence of what happened; if neither reads, the launch says so instead of guessing.

### Emergency fund

A pointer card to Sinking funds; the calculator itself lives there.

---

## Pocket (phone)

Pocket is an optional, installable web app built from the same repository. It is not a second ledger and never syncs: it opens one backup, works from a copy in the browser, and merges with the desktop through the same backup file in both directions. A record changed on either side is carried across by the next file, with the newer copy winning. The phone is an editing peer of the desktop for bills, goals, accounts and entries, and it writes through the same validation the desktop dialogs use. This section is the reference; the step-by-step guide a person follows is [POCKET.md](POCKET.md).

### First run and storage

The welcome screen asks for a WageRoute backup file and explains where to get one (Settings → **Export full backup** on the computer). Nothing else is asked: there is no account, sign-in or server. A file must be JSON with `format: "cash-flow-routing-backup"`, a version of at least 2 and a `tables` object with at least one live account; larger than 24 MB is refused. Every row is checked against the schema the file claims: a value outside the kinds, frequencies, funding strategies, reserve states or other enums the build knows is refused for a known version instead of being silently replaced, and every money field must be a whole number of cents. A file from a newer schema opens with a warning and the Data screen says not to export it back until the desktop is updated. The imported tables, schema version, file name and the ids the phone created are stored in IndexedDB under one key. A file's reservations arrive with the states the computer derived when it wrote the file, so the phone replays them against its own payments on opening — a bill the phone paid after that export reads paid here, and a claim the phone destroyed reads open again. Closing the app, going offline or restarting the phone keeps them; clearing site data or using another browser does not. A save is announced only after IndexedDB accepted it, an import that opened but could not be stored says so, and a storage open that fails shows its reason on the welcome screen rather than an empty app.

A sealed backup is recognised before it is read. `PickBackup` notices the `wageroute-envelope` marker, holds the file's text in `pendingSeal` and asks for the phrase instead of showing tables it cannot have; the phrase is the only thing that turns it into rows, and **Choose a different file** discards it. The file's export date is in the clear, so the sheet can name the file and when it was written without opening it. Nothing is half-imported while it waits: a sealed file that never gets a phrase leaves the phone exactly as it was.

### What it shows

| Tab | Content |
| --- | --- |
| **Home** | Safe to Spend with spendable accounts, bills still due, goals money and unsettled routing; cash on hand and total wealth; next payday; bills due in the next 14 days; the first three goals; every live account; entry count and import date |
| **Bills** | Monthly bill total and per-paycheck reserve; each open bill with its next due date (from the same recurrence engine the desktop uses), account, amount and a **Due**, **Set aside** or **Paid** state; a part payment reads **Part paid** with the amount already taken, and a card payment settles the bill while Safe to Spend still holds the cash for the card. A bill opens a sheet with **Mark paid**, **Pause**, **Edit** and **Delete**, and **Add** sits above the list |
| **Goals** | Funded total, progress, each goal's target, remaining and target date; a goal opens a sheet with **Edit**, **Archive** and **Delete**, and archived goals stay listed under their own heading until they are brought back |
| **Accounts** | Total wealth, cash on hand, card debt and the room left on the cards, with a utilisation meter on each card row; an account opens a sheet with its balance, opening balance, limit, available, used, APR, minimum payment, statement close and due days, what is due now and the payoff at the minimum, plus **Adjust balance** and — on a card — **Pay this card**, then **Edit**, **Archive** / **Bring back** and **Remove**; archived accounts keep their own heading until brought back |
| **Entries** | The ledger grouped by date, with paired transfers shown as two legs, each naming the other account (*to Visa*, *from Savings*); **Add** opens the entry sheet and a row opens it again for editing or removal; every row this phone posted carries *on this phone*, including the leg a transfer writes second and the two rows a rounded-up purchase sweeps. **History** on an account's sheet opens this tab narrowed to that account: its balance (a card: owed) with any floor and lock, money in and out for the window shown, and the balance after each entry under its amount. It reads the account's entries from the whole file, not the newest-500 window, shows 200 at a time with **Show more**, and **Every account** or another tab widens it again. It has no search or type filter |
| **Data** | File facts, last merge notes, how many ledger entries this phone posted, open a newer backup, export, seal this phone's copy, install, privacy and forget |

Every figure is calculated with the desktop's shared functions: the snapshot derives balances from live entries, cash restricts them to today, the wall subtracts the month's unpaid claims, goals read allocation lines or their dedicated account balance, and Safe to Spend subtracts the same pool, wall, goal money and unsettled routing. A parity test compares the phone with a desktop snapshot of the same database.

A bill's set-aside is decided the same way on both devices. Whether a paycheck's reservation has been spent is not remembered anywhere — it follows from the payments, and one shared rule (`src/shared/claims.ts`) replays them on either device. Paying, editing, deleting or moving a payment on the phone settles or reopens that bill's claim in the same keystroke the desktop does, so the phone's own screen is right between backups instead of only after one. A claim is only rewritten when the derivation disagrees with what is stored, so a device with nothing to say never inflates a revision the other device would have to win.

### Editing

Bills, goals, accounts and entries have real editors on the phone, and they write through the desktop's own rules: the same shared validator (`src/shared/writeRules.ts`) produces the same refusal sentence on either device, so a typo is answered identically whether it was typed into a dialog or a phone sheet.

**Bills.** Add or edit a bill's name, amount, frequency, due day, category, paying account, funding strategy and — for *Choose specific paycheck to fund* — which paycheck; flip autopay and the active switch. **Mark paid** posts the month's bill payment the way the desktop's prompt would, into the bill's account or the first live checking account if that one is archived, refuses a second payment for a month already settled, and settles the bill's reservation on this phone the moment it writes — the bill moves to **Paid** without waiting for a round trip. Pause, resume and delete a bill; a paused or deleted bill hands its payments back to plain expenses. The delete question counts both sides of that from the copy in the browser — the set-asides that go with the bill and the entries that stay — in the desktop's sentence.

**Goals.** Add or edit a goal's name, target, remaining date, priority, pace, funding accounts and deposit account; archive and restore it. Deleting a goal releases the accounts dedicated to it.

**Accounts.** Add or edit an account's name, bank, type, starting balance, the purpose choices (mine only for one goal, and whether it counts as spending money) and its colour. A credit card also takes its limit, APR, minimum payment, last statement balance and the two cycle days, and the sheet reads them back as the facts the desktop shows: what is owed, what is still available, the percentage used, when the statement closes and the payment is due, what is due now, and how long the balance takes to clear at the minimum. The type is locked once the account exists, on either device — the entries behind it were written as a different instrument. What you owe is never edited in place either: **Adjust balance** posts an adjustment entry instead, so the opening balance stays the figure the account started with. It asks **What changed?** from the reasons that account type can honestly carry, then takes the new figure and a date; on a card with a limit it also lets the figure be typed as available credit or as a utilization percentage, and previews the owed, available and used figures before saving. **Pay this card** sits beside it on a card and records a real payment — a transfer out of a spendable account and onto the card, both legs in the ledger, cash down and the debt down by the same amount, total wealth unmoved. Both sheets answer a bad typing with the desktop's own sentence, and both hide themselves on an archived account, which the desktop does too. **Split** in the header sends one account's money to several at once, with the same rules and the same all-or-nothing save as the desktop's split transfer. The sheet has the same **Add up the lines / Split a total** choice, with thumb-sized sliders. One category covers the whole split on the phone, entries from a split read *split transfer*, and removing one removes the whole split ([ADR 0033](decisions/0033-a-split-transfer-is-ordinary-transfers-saved-together.md)). **Lock** on an account's sheet freezes it exactly as on the desktop ([ADR 0034](decisions/0034-a-locked-account-is-frozen-money.md)). Archive keeps every entry and can be undone; **Remove** asks first and offers *Archive instead*, and deleting an account that has entries deletes them with it — counting the rows that actually leave, including a transfer twin or a sweep leg standing in another account, in the button the way the desktop does.

**Entries.** The list follows the desktop's **Show** window from the shared settings, so older entries are hidden, not deleted. A note says how many, and **Show older** brings them back for that visit. **Add** offers every kind the desktop has — expense, income, transfer, bill payment, goal funding, investment, adjustment — with an amount, a live account, a date up to today and an optional note. The category field takes one you already use or a new name, and a new name creates the category exactly as the desktop's entry dialog does. The amount uses the same money sanitiser as the desktop: separators survive typing and the field settles on one exact form when it is left. A transfer writes both legs with a shared group and crossed counterpart accounts; a purchase that rounds up writes its sweep. Editing an entry changes what the sheet offers: a transfer leg or a round-up sweep keeps its account and kind locked and says why, because those rows are half of a pair the ledger only reads together.

Any live entry can be removed, whether it was added on the phone or arrived from the computer. The removal is written as a tombstone (`deleted_at` set, `updated_at` and `revision` bumped) rather than dropping the row, so the next export carries the deletion to the desktop. A transfer takes its other leg with it and a purchase takes its round-up, matching the desktop's delete, so a half-pair cannot be left behind — and the question says how many rows are going: *Delete 3 entries?* for a rounded-up purchase, *Delete both legs of this transfer?* for a leg, and *Delete this entry?* only when the row really stands alone. Both devices build that sentence from the same module (`src/shared/deletion.ts`), so the phone and the desktop ask the same question in the same words about the same money; the phone's plural button now reads **Delete 3** the way the desktop's does.

Deleting a bill, a goal, an account or an entry asks first, in the desktop's own words, and *Keep it* is the safe answer. Categories need no screen on either device: a new one is typed into an entry, which creates it. Paychecks, allocations, settings and the writing of a paycheck's set-aside stay on the computer and arrive with the next backup; whether a set-aside has already been spent is worked out on the phone too, from the payments it holds.

### Exporting back

**Data → Export a backup** writes every table as the phone now holds it, including tombstones, under `wageroute-pocket-<date>.json` at the highest schema version the phone has seen. Import that file on the computer with the normal Import wizard. The merge adds rows the computer does not have, replaces a row when the phone's copy is newer, and applies a newer deletion; a row the computer changed more recently stays as it is. Settings merge per key under the same rule. The toast reports how many rows were added, updated and removed. Importing the same file twice is safe: the second pass has nothing newer to apply.

Opening a second backup on the phone merges the same way, so a desktop export does not overwrite entries added on the phone since the last import. The Data screen shows **Imported** and **Backup from** separately, and lists any notes from the last merge, such as a category name that already existed under another id.

The export sheet asks the same question the desktop's does — *Plain JSON* or *Sealed with a passphrase* — with the same two boxes, the same rule and the same `-encrypted.json` name, because the file is one format read by both devices. Plain is the default and a phrase is asked for only when the choice is changed. A sealed file leaves the phone carrying the ledger under AES-256-GCM, which is the point: the thing that travels through someone else's sync folder or email is the copy worth sealing.

### Sealing this phone's copy

The desktop's encryption protects a file; this protects a browser's storage, and the two are separate decisions about separate exposures.

- **What it is.** `src/pocket/lib/vault.ts` seals the copy that lives in IndexedDB as `wageroute-vault` v1: one marker in the clear (the algorithm names, the iteration count, the salt, a sealed verifier token) over one sealed record. It shares the export envelope's constants and its WebCrypto seam but not its shape, because it is written many times from one key — the phrase is stretched **once per unlock**, the derived key is non-extractable and lives only in module scope, and every save re-seals with a fresh initial vector. Sealing and unsealing are two members of one union under the same store key, so there is no bulk migration and no half-moved state to recover from, and sealing costs no IndexedDB version bump.
- **What the card says.** The Data tab's *Seal this phone's copy* / *This phone's copy is sealed* card answers ADR 0029's three questions in the phone's own words — it stops anyone reading this handset's storage (a copied app folder, a device backup, a browser you did not open), it does not stop anyone using the phone while the app is open, and a lost phrase means this copy is gone for good while the computer and the exported backups are untouched. When sealed it also prints the date and the iteration count, so the cost of a guess is visible rather than assumed.
- **Four actions, all reversible.** *Seal it*, *Change the passphrase* (which asks the current one first, so a typo in the new one cannot lock the owner out of their own phone), *Turn it off*, and *Close it now* — the last takes the key out of the page without touching the data, and reopening asks for the phrase again.
- **What "locked" means here.** Closing the page loses the module-scope key, so the next open is a gate, not a dashboard: `UnlockVault.tsx` asks for the phrase and the ledger screens behind it hold nothing until it answers. A vault with no key in hand reports `closed`, distinct from `passphrase` and `shape`, because the advice differs — and a copy whose sealed record does not parse is answered with *Typing again will not change this. The copy on this phone is damaged, and the way back is a backup from your computer*, because inside AES-GCM a wrong phrase and a wrecked file are indistinguishable and only the code the reader returns can tell them apart.
- **Forget stays reachable — except where it would be a destruction.** On the unlock gate, *Forget this phone's copy* is the door for a phrase that is gone for good: it deletes what is on this handset and nothing else, and the computer's ledger and every exported backup are untouched. On a page with no cipher the same button is disabled, because such a page cannot open a healthy vault and a delete there would end a copy that merely looks lost — the way out is a different URL, and the notice says so.
- **The cipher is a privilege of the origin.** A browser hands `crypto.subtle` only to a secure context, so Pocket on `http://192.168.x.x` has `getRandomValues` and no cipher at all. `hasCipher()` is asked before any sheet offers sealing, opening a sealed file, or unlocking a vault; the answer is one sentence — *This page has no cipher: a browser lends WageRoute its crypto only over HTTPS, or on the machine the app is running on* — and on that page **Open it** stays disabled and **Forget this phone's copy** stays disabled too, because a healthy vault on a LAN address is exactly the copy that must not be erased by someone told it is lost. TLS in front of a self-hosted Pocket is therefore a functional requirement, not a preference.

### Installing and limits

The built folder is static. On a browser that offers `beforeinstallprompt`, Data shows **Add WageRoute to this phone**; on iOS it explains Share → Add to Home Screen; otherwise it names the browser menu. The service worker caches the shell and its hashed bundles, so the app opens offline, and navigation is network-first so a release lands on the next open. Opening another backup and **Forget this phone** both confirm first; the merge confirmation names the entries added here that could still be replaced by a newer copy in the file, and the forget confirmation counts the entries this browser holds and names how many of them this phone wrote, so it warns about the rows no other device is known to hold and tells the person to export first. If storage refuses the erase, the screen clears but the app says the stored copy may remain. Pocket has no analytics, remote font, third-party request or upload; the production page carries a same-origin CSP. The app cannot merge two phone copies, show which side won a conflict, or read a file from the desktop automatically: the person carries the file. It keeps no field-level history, so editing the same record on both devices keeps the newer edit and silently drops the other; that rule is recorded in [ADR 0024](decisions/0024-two-copies-merge-by-time.md). And a plain-HTTP origin costs it more than the install prompt: the service worker and every cipher go with it, which is why [POCKET.md](POCKET.md) treats TLS as a functional requirement rather than a preference.

---

## Cross-cutting behaviour

### Bill prompts

On the Overview, active bills are checked against payments:

1. Find the most recent occurrence of the bill's due day on or before today.
2. Ignore it when `dueOn >= today` (a bill is never late on its due date).
3. Define the payment window as `[dueOn − 5 days, nextDueOn)`.
4. If any transaction with a matching `billId` falls in the window, the bill is considered confirmed.
5. Otherwise show a prompt with the bill name, due date, days late and autopay flag.

Matching is by `billId`, not category, so an unrelated “Housing” expense does not silence the prompt.

Actions:

- **Yes, it cleared** posts a `bill_payment` for the bill amount on its linked account, or a fallback checking/first active account when no account is linked. If the linked account has been archived, the prompt is blocked instead: it says the account is archived and asks you to edit the bill, because a payment into an archived balance would leave every total unchanged. The memo is the bill name and the category is copied from the bill. This does not advance `nextDueOn`; the next cycle is derived from the due day.
  - A prompt whose due date falls in an earlier month shows **When did it leave your account?** with a date field: it starts on the due date, cannot be later than today, and prints the month the chosen date counts in. The chosen date is the entry's `occurredOn`, so a bill that was actually paid on the 2nd is no longer recorded in the previous month. A cleared or future date keeps the button disabled. A prompt due this month posts its due date with no field.
- **Not yet** snoozes that occurrence, keyed by bill and due date, so next month's prompt still appears. Snoozed rows move to a **Snoozed** list under the open prompts with a **Bring back** button. Snoozes are session-only and reset on restart.

A **variable** bill ([Variable bills](#variable-bills)) is confirmed by any payment in its window, whatever the size, and its prompt shows an amount field filled with the estimate in place of the fixed amount, with a line saying how far under or over the estimate the typed figure is. **Yes, it cleared** posts the typed figure. A variable bill marked autopay is never posted at launch; it appears here instead, marked *autopay*.

A **one-time** bill ([One-time bills](#one-time-bills)) is asked about after its date until its payments cover it, counting every payment ever linked to it; a done one is never asked about again.

Prompts are sorted by due date, then name. The count badge reflects visible prompts after snoozing.

### Paired transfers

- Created by the transfer entry kind, credit-card payments and round-ups.
- Both legs share a `transfer_group_id`.
- Editing amount, date, memo or category through either leg updates both.
- Account and kind are locked for paired legs; the error explains to delete and re-enter.
- Deleting either leg deletes both.
- The transfer amount is the absolute value; the source leg is negative and the destination leg positive.

### Money parsing

`parseMoneyToCents` accepts:

- optional `$`, spaces and commas;
- a leading `+` or `-`;
- parentheses for negatives, e.g. `(42.00)`;
- a leading `USD`;
- zero, one or two decimal places;
- whole numbers without decimals.

It rejects more than two decimals, non-numeric text, an empty string (returns `null`) and unsafe integers. It never uses floating-point arithmetic for the result.

### Toasts and confirmations

- Success messages are toasts, auto-dismissed after 4.2 seconds; errors stay until dismissed, because an error is a fact the user has to read. Hovering or focusing a toast pauses its timer, so it does not vanish mid-read.
- A toast is a live region — `role="status"` for success, `role="alert"` for errors — with a dedicated **Dismiss notification** button. Its text is selectable, so an error can be copied into a bug report.
- Destructive actions — deleting a bill, a goal, an account, a ledger row or a selection, and a grid edit that changes an entry's kind or account — use one styled `askConfirm` dialog that names the consequence. Every one of those sentences comes from `src/shared/deletion.ts`, and any that quotes a number asks the ledger first: the desktop reads it over a read-only channel, the phone measures its own copy. A question that could not get a number says so in words instead of guessing one. Import uses a confirmation before opening the file picker.

### Keyboard, focus and dialogs

- **One dialog model.** Every dialog — account, bill, goal, entry, erase, allocator — is built on the same `useDialog` hook: focus moves into the panel on open, Tab and Shift+Tab cycle within it, Escape closes it, the page behind is scroll-locked, and focus returns to the element that opened it.
- **Named by their heading.** `Modal` and the allocator panel set `aria-labelledby` to their visible `<h2>` and `aria-describedby` to their subtitle, using generated ids, so a screen reader announces the dialog's real name rather than a duplicated `aria-label`.
- **Backdrop clicks are deliberate.** A dialog closes only when the press *starts and ends* on the backdrop, so a drag that begins inside the panel and releases outside does not discard the form.
- **The allocator cannot be dismissed mid-write.** While a route is saving, Escape, the backdrop and the close button do nothing; the write finishes or fails visibly first.
- **Skip to content.** The first Tab from the window chrome reveals a **Skip to content** link that jumps to the workspace, bypassing the sidebar.
- **Visible focus everywhere.** `:focus-visible` draws a two-pixel accent ring on every interactive control, including the spreadsheet's cell editor and the allocator's income field.
- **Import wizard steps are labels.** Only a step you can actually navigate back to is a button; the current step is a non-interactive `aria-current="step"` marker, so clicking a step marker can never reopen the native file picker.
- **Per-row pending state.** Logging a bill payment disables only that prompt's buttons and shows *Logging…* there; the other prompts stay usable.

### Theme propagation

The theme is applied at the document root. The grid is styled through the shared design tokens; a small number of components use dedicated classes for chart and grid surfaces. Theme choice is independent of data.

### Time and time zones

All domain dates are constructed as UTC dates from `YYYY-MM-DD` strings. “Today” is derived from the local calendar date via `todayISO()`, then treated as a date-only value. Timestamps (`created_at`, `updated_at`, `exportedAt`) are ISO UTC instants. There is no timezone setting and no daylight-saving adjustment for date-only calculations.

---

## Status matrix

| Capability | Status | Notes |
| --- | --- | --- |
| Manual accounts, bills, goals, entries | Implemented | |
| Paycheck routing with priority-first allocation | Implemented | Pure, tested |
| Sinking funds and goal priorities | Implemented | |
| Emergency fund auto/manual target | Implemented | 3–6 month presets |
| Credit accounts, limits and utilization | Implemented | Credit limit and utilization |
| Card terms: APR, minimum payment, statement cycle | Implemented | Payoff estimate is arithmetic on the entered terms; no statement download |
| Paired transfers | Implemented | |
| Round-up sweeps | Implemented | Expense creation only |
| Bill payment prompts | Implemented | Session-only, per-occurrence snooze |
| 90-day projections | Implemented | Bills and goal deadlines |
| Dark/light/glass/system themes | Implemented | System follows `prefers-color-scheme` live; Glass is one frosted pane over a drawn room backdrop with an icon rail and Quicksand, and turns solid under Reduce transparency |
| JSON backup, partial JSON import | Implemented | Merged by record: newer copy wins, newer deletes apply, omitted rows are untouched. Optionally sealed with a passphrase — see *Sealed backup* below |
| CSV export and entries import | Implemented | Export covers the whole ledger; Debit/Credit columns are read |
| Statement import (OFX/QFX bank, card and loan, QIF, account-less CSV) | Implemented | Destinations chosen in the wizard; `FITID`/reference dedupe; closing balance compared and optionally reconciled with one adjustment; investment cash lines import while trades and holdings are reported |
| Keyboard dialogs and focus management | Implemented | Trap, Escape, focus restore, skip link, named headings |
| Multi-currency display | Implemented | Selector in Settings → Money; display only, no conversion or exchange rates |
| Bank connections / statement sync | Not implemented | Manual entry and file import only |
| Recurring transaction generation | Partial | Autopay bills are posted at launch; other bills stay a reserve model |
| Paycheck editing or deletion | Not implemented | Commit is append-only in the UI |
| Goal withdrawals or spending from a goal | Partial | Spending from a **dedicated account** lowers that goal's progress, because its balance is the progress. Allocation-funded goals have no withdrawal path — their money never left the spendable accounts |
| Debt payoff schedule / APR | Partial | Payoff months, interest and a two-year payment are computed from the entered terms; no extra-payment planner |
| Category budgets and reports | Partial | Monthly spending by category; no budgets |
| Cloud sync, multi-device, accounts | Not implemented | Schema prepared only |
| Auto-update | Not implemented | |
| Encryption at rest | Implemented, opt-in, unreleased | Off until the owner turns it on. `chacha20` through the SQLite codec, wraps in `ledger.key.json`; this computer, a passphrase, or both; reversible in both directions, and a custody change rewrites no page. The whole transition, plus the keyed folder move and return, ran in the **packaged** macOS app on 2026-11-04 with passphrase custody; a shipped build has **never** written a device wrap |
| Sealed backup, opened on both devices | Implemented, unreleased | `wageroute-envelope` v1 — PBKDF2-HMAC-SHA256 at 600 000 rounds, AES-256-GCM; read by the desktop wizard and by Pocket |
| Sealed copy on the phone | Implemented, unreleased | `wageroute-vault` v1, non-extractable key in module scope; needs a secure origin, and has never run on a handset |
| CSV export | Always plaintext | The cipher is in the JSON envelope only. A CSV that leaves the machine carries no protection — see [ADR 0017](decisions/0017-the-csv-is-a-review-copy.md) for what the CSV is for |
| Multi-user | Not implemented | One local user row |
| Mobile or web build | Pocket: implemented | An installable offline web app in `src/pocket`, served by the owner. The desktop half stays Electron and there is no live connection between the two — the file is carried |

---

## Edge cases

| Situation | Behaviour |
| --- | --- |
| Paycheck smaller than the wall | Wall partially funded, all other buckets zero, `shortfall` health |
| Splits over 100% in the pure allocator | Scaled proportionally with largest remainders; UI blocks the state |
| No bills | Plan warns and routes the whole surplus |
| No goals | Goal share sweeps to savings with a `no_goals` warning |
| Goals fully funded | Remaining goal budget sweeps to savings with `goal_overflow` |
| Goal due today | One-month pace (never zero months) |
| Goal with no target date | Funded by priority; no pace chip |
| Bill due on the 31st in a short month | Clamped to the last day of the month |
| Bill due today | No prompt until tomorrow |
| Payment a few days early | Counts for the cycle if within five days of the due date |
| Payment dated after the due date but before the next cycle | Counts as confirmed |
| Unrelated expense in the same category | Does not silence a prompt |
| Impossible calendar date (`2026-02-31`) | Refused before it is written; the message asks for `YYYY-MM-DD` |
| Edit a paired transfer's account or kind | Rejected with an explanation |
| Delete one transfer leg | Both legs are soft-deleted |
| Delete an account with transactions | The dialog counts the rows that leave — its own entries plus any transfer twin or sweep leg in another account — and needs an explicit **Delete account and N entries**; **Archive instead** keeps everything |
| Delete an account that owns a rounded-up purchase | The sweep legs in the round-up account go too; none is left pointing at a retired purchase |
| Delete a bill with payments | The set-asides are retired, the payments stay as ordinary expenses, and the question names both counts |
| Pay, edit or delete a bill payment on the phone | Its bill's reservation settles, reopens or settles again in the same action, from the shared derivation — the phone's own wall is right before any backup travels |
| Archived account | Hidden from cash/credit totals and most pickers |
| Credit card overpaid | Displays zero owed; available credit is capped at the limit |
| Round-up destination is the source account | No sweep |
| Round-up on an exact dollar amount | No sweep |
| Round-up on a credit card | No sweep |
| Import duplicate transaction | Skipped by ID (JSON), by the bank's `FITID`/reference (statement), or by the fingerprint allowance (CSV without one) |
| Autopay bill whose account is archived or missing | Skipped, not guessed; the wall keeps showing it |
| Autopay bill with a part payment already logged | Posts only the remainder |
| Re-import a statement after a line was reworded | Skipped again, because the bank's id matches |
| Category deleted while entries reference it | Entries keep their text and lose the link; reports show the text |
| Card terms left blank | No amount due, no payoff estimate; nothing is invented |
| Import unknown CSV account | Row reported as an issue, other rows still import |
| Import transfer row from CSV | Reported as an issue; use a JSON backup to keep both legs |
| Import settings that already exist | Local value wins |
| Import a backup from a newer schema | Rejected with a version message |
| Open a database written by a newer build | Refused at launch with a dialog; the file is not opened or modified |
| Wrong passphrase at the unlock gate | The ledger stays locked and the prompt says it did not open. Nothing is throttled, counted down or locked out — anyone holding the file can test guesses offline anyway, so a delay here would cost the owner and stop nobody. How many phrases it took goes into the log; the phrase never does |
| Keychain cannot release the device wrap (locked login keychain, no keychain at all) | The device wrap is tried silently first; when it cannot answer and a passphrase wrap exists, the app asks for the phrase. With neither, it refuses and names which half is missing rather than reporting the ledger as damaged |
| Ciphertext ledger with no `ledger.key.json` | Refused before the file is opened, and the dialog names both paths: the ledger it would not touch and the key file it could not find. It also says what the two ways out are — put the pair back from a backup of the folder, or, if this ledger was never encrypted, treat the file as damaged and restore a backup. Nothing is rewritten and no key is invented |
| Encrypted ledger opened by a build without the cipher (for example the published 1.2.0) | `SQLITE_NOTADB` — refused, file untouched. There is no in-place downgrade path; a **plain JSON** export taken before the switch is the way a ledger travels backwards |
| A sealed export whose phrase is wrong | The wizard names the passphrase as the problem and stays on the same step; a file that is not an envelope at all is refused with the other sentence, because typing again cannot fix it |
| Pocket on a plain-HTTP origin | No cipher exists to offer: sealing, opening a sealed backup and unlocking a vault are all answered with one instruction, **Open it** and **Forget this phone's copy** stay disabled, and `crypto.getRandomValues` still works so nothing else breaks |
| JSON import with missing sync metadata | Filled with `now` and revision 1 |
| JSON import with a dangling foreign key | The whole import rolls back |
| Delete the database file | Packaged: next launch seeds a blank profile with the first-run prompt; development: next launch re-seeds the demo profile |
