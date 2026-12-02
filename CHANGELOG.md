<!-- https://developers.home-assistant.io/docs/add-ons/presentation#keeping-a-changelog -->

## 1.34.1 — 2026-11-29

- **Category filter shows the category's share**: opening Transactions from a
  category (e.g. Household on the dashboard) now shows only the part of a
  split slip in that category, with the full amount under it, and the totals
  add up those parts. Before, a R1 200 slip with R800 of Household showed
  as R1 200 under Household.
- **Where the week went**: tap a week on the dashboard (or *Where it went* under
  this week) to see each category's plan, spending and what's left for that
  week, with subcategories under their parent and what earlier weeks carried
  in. Each category links to that week's transactions; Transactions takes a
  from/to date filter for it.
- The weekly table fits a phone again (the Left column was cut off).

## 1.34.0 — 2026-11-23

- **Debt balances keep up between statements**: what's owed starts from the
  last statement's balance and now moves on with later lines that have no
  balance of their own (phone alerts, entries by hand). Before, a card paid
  through alerts kept showing its last statement's figure.
- **Update balance** on each Debt page card: set what's owed on a day, e.g.
  from the banking app. The newest of that and the statement balance wins;
  *Clear* goes back to the statement. A line under the figure says where it
  comes from. Claude connector: new set_debt_balance tool.
- Savings accounts tracked from their statements roll forward the same way.

## 1.33.0 — 2026-11-22

- **Week notes**: in the Plan page's *Day-to-day by week* grid, 📝 beside a
  category's week adds a note on what's planned ("school trip R350",
  "birthday party"). Notes are listed under the category's name, shown under
  each week on the dashboard's weekly card (phones too), and on the
  sensor.budgetpro_week_left sensor as a notes attribute. They save with
  *Save weeks*; *All automatic* clears amounts but keeps notes.

## 1.32.0 — 2026-11-22

- **Day-to-day by week** on the Plan page (tablet and computer): plan each
  day-to-day category per week, with what it spent each week underneath.
  A category's blank weeks share what's left of its plan by days;
  subcategories without their own plan fold into their parent. The
  dashboard's weekly card shows the totals and links here (**Plan weeks**);
  editing whole-week amounts on the card is replaced by this.
- Whole-week amounts set in 1.31.0 are carried over: each set week is split
  over the categories in proportion to their plans, so its total doesn't
  change.

## 1.31.0 — 2026-11-22

- **Edit weeks** on the weekly plan: set your own amount for any week (a
  holiday week, a week away). Blank weeks share what's left of the
  day-to-day budget by days, and the card warns when the set weeks come to
  more than the budget. Hand-set weeks are kept per period and included in
  backups.
- Phones get a tab bar along the bottom: Home, Transactions (with the
  to-sort count), Slips, Plan and More (every other page). It steps aside
  while you type so the keyboard doesn't push it over the form.
- Phone layout: the weekly table fits the screen (dates under the week
  number, the transfer amount under the dates); Savings first puts each note
  under its line; the Plan and payment plan tables fit without scrolling
  sideways.

## 1.30.0 — 2026-11-21

- **Weekly spending plan.** The dashboard's *This week* card spreads the
  day-to-day budget (everything not fixed and not a debt repayment) over
  7-day weeks from payday. It shows what's left this week, with unspent
  money carried into the next week and overspending taken off it, and lists
  every week with what to transfer to your spending account and when. A new
  sensor, `sensor.budgetpro_week_left`, has this week's figure.
- **Savings first.** The Plan page now opens with income − savings &
  investments = to live on; − fixed − day-to-day − debt = surplus or
  shortfall, updating as you type. Savings is listed right after income.
- **Investment to income and debt to income** on the dashboard, with the
  last 6 periods on hover.

## 1.29.1 — 2026-10-12

- **Connector behind a path.** Settings → *Claude app & mobile* has a
  **Public URL** (e.g. `https://ha.example.com/budget`) for proxies that
  serve BudgetPro under a path on another app's domain. The OAuth discovery
  and the connector URL use it, and the sign-in details are also published
  at `<public URL>/.well-known/openid-configuration`, since the domain root
  isn't BudgetPro's. Requests that still carry the path are routed too.

## 1.29.0 — 2026-10-12

- **Claude app & mobile connector.** BudgetPro's MCP endpoint can now be
  added to Claude as a custom connector (claude.ai, Desktop, and the
  iOS/Android apps). Claude signs in with OAuth: you approve it once with
  your API token, and it renews its own short-lived tokens. You need a
  reverse proxy that serves `/mcp`, `/oauth/` and `/.well-known/` over
  HTTPS (see Documentation). Settings → *Claude app & mobile* lists the
  connected apps and can sign them out. Regenerating the API token signs
  them all out. The existing Bearer token still works for Claude Code.
- Requests forwarded by a proxy are no longer trusted just because they
  arrive from loopback.

## 1.28.0 — 2026-10-04

- **NPU slip reading.** Slips can be read by the new *BudgetPro OCR*
  add-on, which runs PaddleOCR on the Rock 5B's NPU: offline, about 3 s a
  slip, and on 12 real slips it got 26 of 36 line prices and 7 of 9
  totals right, against 15 and 5 for the built-in OCR. *Automatic* uses it
  whenever it's running (after Claude, if a key is set) and falls back to
  the built-in OCR otherwise. Settings → Slip reading has its address and
  shows whether it's reachable.

## 1.27.1 — 2026-10-12

- **Slip waivers survive a statement import.** When a statement line
  replaced a provisional (phone/email alert) transaction, a "no slip —
  lost / one category" mark on it was dropped and it went back to *needs
  slip*. It's now carried over with the category, slip and notes.
- **Account balance on same-day lines.** A savings goal tracking an account
  and the Accounts list could show the balance after the wrong line when
  several lines from one import share a date (interest + reward on the
  same day). They now pick the day's closing line the way debts do.

## 1.27.0 — 2026-10-03

- **Fixed categories.** Tick *Fixed* on a category (Setup → Categories)
  for a debit order or other set amount that goes off once a period. It is
  no longer flagged "Ahead of pace" the day it goes off: the dashboard
  shows *✓ Paid*, *Due* or what's still due, with no pace tick, and its
  group's pace counts it as paid rather than spread over the period. Going
  over its amount is still flagged. Categories in the *Fixed* group start
  out ticked; untick any that are really spent through the period.

## 1.26.1 — 2026-10-01

- **Remember merchant** no longer repoints a transfer rule. Giving one
  "Inter account transfer" line a spending category (it was really a
  debit order) used to make every later transfer that category; now only
  that line changes.

## 1.26.0 — 2026-10-01

- **Counts in the budget on.** A transaction can count in a different
  period than its bank date, e.g. a debit order that failed and was
  collected weeks later counts in the period it was for. Set it in the
  transaction's details; the list shows "→ date" under the bank date. The
  budget, dashboard, accounts and settle-up pages follow it, and it is kept
  when the statement replaces a provisional line.

## 1.25.1 — 2026-10-01

- **Discovery debit orders** from notifications and emails are recorded as
  "Debit order <reference>" (money out, category from the reference)
  instead of a transfer to an unknown account.
- A transaction entered without a time (typed in, or a notification with no
  clock) is no longer recorded a second time when the same one arrives
  later with a time, e.g. from the bank email.

## 1.25.0 — 2026-09-26

- **Compact menu.** Inside Home Assistant the BudgetPro title row is
  hidden, because HA shows its own. On a phone the menu is one slim bar:
  the page you're on, the to-sort count, and ☰, which opens the pages,
  grouped, from the right. On a wide screen the everyday pages are shown
  and the rest are in *Money* and *Manage* dropdowns.
- Stat tiles sit two to a row on phones.

## 1.24.2 — 2026-09-25

- A slip logged before its purchase arrives now attaches itself when the
  bank email or phone notification comes in, not only when the statement
  is imported.

## 1.24.1 — 2026-09-25

- Discovery "Incoming payment" messages (a salary paid in) are recorded
  as money in, worded like the statement line ("EFT SALARY …"), instead of
  being read as a transfer.

## 1.24.0 — 2026-09-25

- **Discovery Bank transaction emails** ("Transaction update — …"),
  whether sent to the mailbox directly or forwarded, become provisional
  transactions, just like the phone notifications. They carry the same
  message, and one arriving both ways is recorded once. This is more
  reliable than the phone notifications.

## 1.23.1 — 2026-09-25

- Notifications from a banking app that aren't recognised are now logged
  as *unparsed* with their wording, not dropped as "not a bank
  notification". This shows why a purchase didn't come through.

## 1.23.0 — 2026-09-25

- **Accounts page**: each account's spending for the period by category
  and by how it was paid: card, debit order, EFT / app payment, cash, or
  bank charges and interest.
- **Settle up**: mark each account with whose it is (Setup → Accounts →
  *Whose account*). The page shows who paid the shared costs, each
  person's share (by income or equally), and who should transfer how much
  to whom. It works on what's been paid so far, and in an open period
  also gives an estimate for the full budget. Untick a category to mark
  it as one person's own cost. Money sent between you is taken into
  account: between two tracked accounts it's found automatically. From an
  untracked account, name the reference it arrives with ("THANKS LOVE" is
  from …). Someone else's spending money paid from your account counts as
  money sent to them.
- MCP: `account_breakdown` and `settle_up`.

## 1.22.0 — 2026-09-24

- **FNB transaction alerts** by email, auto-forwarded one at a time or
  attached as a batch of .eml files, and as FNB phone notifications:
  card purchases, withdrawals, payments in and out, and transfers between
  accounts become provisional transactions. The statement replaces them;
  alerts already on a statement (within 4 days) are skipped.
- An account's match hint can list several numbers (comma-separated),
  for when alerts and statements use different numbers.

## 1.21.0 — 2026-09-24

- **Spending cards**: tick *Cleared in full every month* on a card that's
  paid off each payday and used for day-to-day spending. It's no longer
  treated as debt: no Debt repayments line or paydown, its fees stay in
  Bank fees, and the Debt page shows whether it was cleared this period.

## 1.20.0 — 2026-09-24

- **Debts on the Plan page**: every tracked card and loan is its own line
  under Debt repayments. Planned = the repayment (the same number on the
  Debt page). Actual = the debt's interest, fees and cover plus how much
  the balance came down. The separate "debt paydown" outflow is gone,
  because it now sits inside Debt repayments.
- Payment plans due in the period are listed as lines under their
  category, instead of the "+R… payment plans" note.
- *Re-check repayments* moves earlier debt costs from Bank fees and
  Insurance to each debt's line.

## 1.19.0 — 2026-09-24

- **Debt page**: every credit card and loan with owed, limit and
  utilisation, a planned repayment and interest rate, this period's
  payments, cost of debt and purchases, how much the balance moved, a
  payoff estimate and a six-period history.
- Repayments into tracked cards and loans are paired with the paying
  account's line and counted as transfers. Only interest, fees and cover
  are spending, and the rest is **debt paydown**, planned alongside
  savings on the Plan page and included in Net.
- The **Plan page** has a *This period* column next to *Last period* and
  *Planned*.
- Fix: FNB card statements list lines out of date order, so the running
  balances (and the owed amount) were wrong. Rows are now dated in order,
  and existing card imports are rebuilt by *Re-check repayments*.
  Statement lines are also inserted in file order.

## 1.18.0 — 2026-09-24

- **Borrowed money**: a new category kind (a *Borrowed* category is
  created) for loan money coming in. It's not counted as income, is shown
  on its own dashboard tile and counts toward Net. **Set up repayment** on
  the transaction creates a payment plan that puts the repayment in the
  budget of the period it's due, and shows what the borrowing cost. The
  dashboard flags borrowing that has no repayment plan. FNB "Short Term Loan
  Credit" lines are recognised automatically.
- Fix: the built-in BP, Pick n Pay, Woolworths and MTN rules matched inside
  other words ("Abp …" was filed as fuel). They now match whole words only.

## 1.17.1 — 2026-09-24

- Fix: since 1.16.0, when a period had uncategorised spending, the
  dashboard's Uncategorised row added every category's figures to its own
  (it has no id, and was matched as the "parent" of all top-level
  categories). That inflated Spent, Planned and Left to spend.

## 1.17.0 — 2026-09-24

- **FNB PDF statements**, as emailed, for cheque accounts, credit cards
  and personal loans, from upload, the inbox folder or the receipts
  mailbox. They were imported as slips before. Each statement is checked
  against its opening and closing balance, and cheque lines take their
  in/out direction from the running balance.
- New account type **Loan**: its lines count as transfers, so a repayment
  isn't counted twice.
- Merchant rules for FNB card repayments (transfers), personal loan debit
  orders (debt repayments) and debit-balance interest (bank fees).

## 1.16.0 — 2026-09-24

- **Subcategories**, one level deep (Groceries → Meat, Starch, Fruit &
  Veg, Kitchen, Snacks & Sweets). A parent's planned and actual include
  its subcategories; the dashboard nests their bars under the parent, and
  the Plan page lists them indented, budgetable at either level. Category
  pickers show them under their parent, and filtering by a parent
  includes them.
- Those five subcategory names come with starter slip keywords, and
  **Re-sort slip lines** moves already-logged slip lines into them and
  re-splits the transactions. Every keyword competes, so toilet rolls
  stay in Household.

## 1.15.0 — 2026-09-24

- **Savings goals** (new Savings page): target, target date and a planned
  top-up per period, with progress, amount still needed per period and
  On track / Behind.
  - Virtual pots share one account (medical R1,000 + holiday R500 in one
    savings account). Top up or withdraw by hand, share a transfer over
    pots from its transaction, or link lines automatically with statement
    text. The page shows how much of the account isn't in a pot yet.
  - Physical goals own an account and follow its imported balance.
  - Planned top-ups are added to the chosen savings category's budget
    until the target is reached.
  - The dashboard shows each goal's progress. MCP tools
    list_savings_goals, add_savings_goal, add_savings_movement and
    allocate_to_savings_goals.

## 1.14.0 — 2026-09-24

- **Payment plans** (Plan page): PayJustNow, PayFlex, a medical account —
  a number of instalments, monthly / every 2 weeks / weekly. Each
  instalment is added to its category's budget in the period it's due and
  drops off once the plan is done. With statement text, matching bank
  lines (instalment amount ±2%) are linked and categorised automatically;
  link or unlink by hand in a transaction's details. Shows paid so far,
  remaining and next due; End a plan settled early. MCP tools
  list_payment_plans, add_payment_plan and link_payment_plan.
- **Spending money** (Setup → Spending money): each household member gets
  a personal category with their allowance as its budget; allocate a
  transaction or a single slip line to them. The dashboard shows what each
  person has left.

## 1.13.0 — 2026-09-24

- **WhatsApp slips** through the NeuraCore WhatsApp platform's callbacks:
  a photo or PDF sent to your business number from one of your allowed
  numbers becomes a slip (a statement PDF is imported). Import → WhatsApp
  has the callback URL, the X-Api-Key and the allowed-numbers list, plus a
  log. Other senders are ignored without downloading anything; other event
  types are acknowledged and dropped; retries are de-duplicated by message
  ID; media is fetched only from the configured platform address.
- Email and WhatsApp now share one path for incoming files, so both treat
  statements and slips the same way.

## 1.12.1 — 2026-09-24

- Fix: Delete, Undo import, Regenerate token and Restore did nothing in
  the Home Assistant companion app, whose view silently refuses the
  browser's "Are you sure?" pop-up. They now ask on the page itself.
- The app page is no longer cached by the browser, so an add-on update
  shows the new version straight away instead of an old copy.

## 1.12.0 — 2026-09-24

- Slip keywords: the built-in **BABY → Kids** keyword also caught Baby
  Marrows, Baby Corn and Baby Gem Squash, so it is replaced by specific
  baby products (baby wipes, food, powder, oil, lotion, shampoo, formula).
  New: growth milk → Kids; toilet rolls, fabric conditioner/softener,
  washing powder → Household; hair spray → Personal care. Applied once to
  existing databases; keywords you already have are left alone.

## 1.11.0 — 2026-09-24

- **Imported emails leave the inbox**: moved to a `BudgetPro` folder by
  default (`imap_move_to`), or deleted with `imap_after_import: delete`
  (`keep` leaves them). Only successfully imported emails are touched —
  skipped and failed ones stay — and each is re-checked by Message-ID
  before it is moved or deleted. Emails imported before this version are
  tidied on the next check.
- The MCP email tools take a `folder`, to read emails that were moved.

## 1.10.0 — 2026-09-24

- **Checkers Sixty60 invoice emails** are read exactly: every product with
  quantity (weighed items too), deals such as "Buy 2 For R75" shared across
  the products they cover, delivery fees, and the Sixty60 wallet — the
  card charge on the invoice is what's matched to the bank, and a wallet
  payment or credit is its own line, so the split always equals what the
  bank took.
- Fix: images embedded in a forwarded email (letterheads, logos) were
  imported as slips. Only attached photos are now.

## 1.9.0 — 2026-09-24

- **Email inbox**: BudgetPro checks a receipts mailbox over IMAP every 5
  minutes (set `imap_host`, `imap_user`, `imap_password` in the add-on's
  Configuration). Statement attachments are imported, slip photos and PDF
  e-slips are read, and order/receipt emails without an attachment (e.g.
  Checkers Sixty60) are read from the email itself and matched to the bank
  transaction. Read-only: nothing in the mailbox is changed. Import → Email
  inbox shows each email and what became of it, with *Check email now*.
- MCP tools `list_emails`, `read_email` and `reprocess_email`, so an AI
  client can look at the emails that arrive and help add a parser for a
  shop's order-email layout.
- Backups include the email log, so a restored install doesn't import the
  same emails twice.

## 1.8.0 — 2026-09-24

- **Better reading of e-slip screenshots** (e.g. Checkers/Shoprite app
  slips, ~420px wide), where the built-in OCR misreads digits — 9 as 5, 8
  or "%", 6 as "€":
  - Small images are upscaled 2× instead of 3×, which read about twice as
    many prices right in testing.
  - The date is agreed over every "Date Time Store" row printed, and
    impossible dates (in the future, years ago) are rejected.
  - Prices with lookalike characters ("R27.8%") are kept rather than
    dropped. Barcodes are repaired with their check digit, and a product
    bought before gets its known price when the reading is close to it —
    so repeat purchases come out right.
  - The total is taken from what TOTAL, APPROVED AMOUNT and Electronic
    Payment agree on. When it's still misread, a slip is linked to the one
    bank transaction nearby that matches a plausible reading of the total,
    and takes the bank's exact amount.
- Fix: long slip screenshots uploaded from a phone were squashed to an
  unreadable ~250px width. Uploads are now limited by width, and images
  that are already small enough are sent unchanged.

## 1.7.0 — 2026-09-24

- **Skip the slip**: a transaction in a slip-required category can be
  reconciled without one — *Slip lost*, or *All <category>* when everything
  bought was that one category so there's nothing to split. Use *Skip slip…*
  on the row in the *Needs slip* tab, or the buttons in the transaction's
  details (with *Undo*). Attaching a slip later still works as normal.
  Skipped transactions don't count against slip coverage.
- The `categorize_transaction` MCP tool takes an optional `no_slip_reason`.

## 1.6.0 — 2026-09-24

- **Discovery transaction-history PDFs**: one file covering any date range
  and all accounts. Each account's section is imported into the matching
  BudgetPro account; accounts that aren't set up are skipped with a note.
  Debit and credit are read by column position and every row is checked
  against the running balance.
- **Overlapping exports are recognised**: when a file repeats transactions
  already imported from a different kind of export (e.g. a history over
  monthly statements — different wording, posting instead of transaction
  date), they're paired by account, amount and date, and the existing
  categorised copy is kept. Only genuinely new transactions are added.

## 1.5.0 — 2026-09-24

- **Category groups** (Setup → Groups): bundle spending categories into
  groups such as *Fixed*, *Living* and *Lifestyle*. The dashboard shows a
  subtotal bar per group with its categories underneath, the Plan page
  subtotals by group, and each group gets a Home Assistant sensor
  (`sensor.budgetpro_group_<name>_remaining`). Groups are for display only —
  budgets and reconciling stay per category. Fixed / Living / Lifestyle are
  created with the built-in categories placed in them; categories you added
  yourself start ungrouped (shown under *Other*) until you pick a group on
  the Categories tab.

## 1.4.0 — 2026-09-24

- **Backup & move** (Settings): download everything (accounts,
  transactions, categories, rules, budgets, slips with their images,
  products) as one file, and restore it into another BudgetPro — e.g. from
  a trial on a PC to the Home Assistant add-on. A restore replaces all data
  in one step (a bad file changes nothing) and keeps the install's own API
  token, so Home Assistant automations and AI clients keep working.
- Phone notifications: the dash between shop and amount is matched more
  loosely, in case it arrives mis-encoded.

## 1.3.0 — 2026-09-24

- **Phone notifications**: Discovery Bank card payments and transfers
  arrive from the Android Companion app's notification sensor as
  provisional transactions, and are replaced by the statement line on import
  (keeping categories, slips and notes). Only accounts set up in BudgetPro
  are used; other accounts' notifications are ignored and their text not
  kept. Declines are ignored. Import → Phone notifications has the Home
  Assistant YAML and a log of what arrived.
- **`log_receipt` MCP tool**: Claude Desktop / Claude Code can read slip
  photos and log them — lines, barcodes and categories — using your Claude
  plan instead of an API key. The slip is matched to its transaction and
  split as usual.

## 1.2.0 — 2026-09-24

- Products are now recognised by **barcode** when the slip prints one
  (Checkers/Shoprite `Item/GTIN` lines), so the same product on the next
  slip is found even when OCR garbles its name.
- Small slip images (e.g. e-slip screenshots) are upscaled before OCR, which
  makes totals readable where they weren't.
- The slip reader skips "Electronic Payment" and VAT-summary rows, reads
  "4 @ R3.89" as a quantity, uses "APPROVED AMOUNT" when there's no TOTAL
  line, and prefers the date in the slip's "Date Time Store" row.
- The Claude slip reader now also returns each line's barcode.

## 1.1.0 — 2026-09-24

- **Discovery Bank PDF statements** can now be imported directly, both
  transaction account and credit card, by upload or via the inbox folder.
  Each statement is checked against its own opening and closing balance,
  and a warning is shown if anything doesn't add up. Handles both
  `R1,234.56` and older `R1 234.56` amounts, and details that wrap onto
  a second line.
- The running balance is filled in from the statement, so account balances
  show on Setup → Accounts.
- New built-in rules: transfers between your own accounts (→ Transfers,
  excluded from spending), Discovery fees, interest earned, Vitality Miles
  cash, home loans, medical aid and life cover. Added once to existing
  databases, too.
- Fix: an account number seen inside a statement (e.g. a transfer to
  "account...5555") could match the wrong account's hint.
- Running outside Home Assistant, the inbox folder now defaults to
  `data/inbox` instead of `/share`.

## 1.0.0 — 2026-09-24

- First release.
- Budget periods run from a configurable payday (default the 25th), moved
  to the Friday before (or Monday after) when payday falls on a weekend.
- Statement import from FNB / Discovery Bank CSV and OFX: upload, or drop
  files in `/share/budgetpro/inbox` for automatic import. Overlapping
  statements are de-duplicated, and any import can be undone.
- Reconciliation: merchant rules (about 30 SA shops pre-loaded) that learn
  when you categorise with "Remember merchant", split transactions, cash
  entries, ignore, and "slip required" categories.
- Slips: photo or PDF, read by built-in Tesseract OCR (offline) or Claude
  (optional API key). Lines are categorised from the product database,
  keywords, then the shop default. Slips auto-match to the bank transaction
  and split it by category.
- Dashboard: spent / left / daily allowance / income / saved / net /
  reconciled tiles, planned vs actual bars with pace marker, and a
  6-period trend.
- Home Assistant sensors for the current period and each category.
- Token-protected REST API and MCP endpoint on port 8097 for AI access.
