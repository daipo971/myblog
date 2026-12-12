---
title: "How to Reconcile Accounts with AI: 5 Steps to Match Bank Statements and Your Ledger"
date: 2026-11-27T20:00:00+08:00
lastmod: 2026-12-07T12:00:00+08:00
draft: false
categories: ["AI Tools Hands-On"]
tags: ["Guide", "AI Office", "Reconciliation", "Excel"]
description: "The full AI reconciliation workflow: let AI clean your ledger and bank statement, match them line by line, and flag every difference — you only handle the four common kinds of difference. With three copy-paste prompt templates and three scenario playbooks."
summary: "Reconciliation is hard not because of the arithmetic, but because the two lists never match: timing gaps, fees, duplicates, and missed entries all mixed together. AI cleans both lists into one format, matches them line by line, and flags every difference; you only judge what each difference is. Five steps and three templates — half an hour once a month is enough."
showtoc: true
---

**The short version: reconciliation is hard not because of the arithmetic, but because the two lists never match.** You have one ledger — what you recorded as coming in and going out. The bank has one statement — what actually came in and went out. At the end of the month you compare them, and the totals are always off by a little: a few entries dated differently, a few fees you never recorded, one entry recorded twice, one entry missed entirely. Matching them by eye, line by line, takes a whole evening for a hundred entries, and it is easy to read the wrong row. This is exactly the step AI is best at: cleaning both lists into one format, matching them line by line, and flagging every difference. But there is one thing AI cannot do for you: judging what a difference is — a timing gap, or a real mistake — that is your call. Keep that division of labour in mind and this method will not go wrong.

This guide follows a simple path: first the right division of labour, then a five-step workflow, then three prompt templates you can copy directly and three scenario playbooks, and finally the most common pitfalls and questions. All you need is a chat AI you already have, plus Excel. No new software to learn. One boundary first: this article only covers **matching** — whether each entry was recorded, and recorded correctly. It does not cover bookkeeping itself or tax filing; for tax and formal accounts, follow your tax authority's rules or ask an accountant.

![Illustration: a person sitting at a desk, with a ledger spreadsheet and a bank statement shown side by side on the computer screen, a cup of coffee nearby, and a calculator on the desk](/images/ai-reconciliation/cover.webp)

## 1. The division of labour: what AI can do, and what it cannot

Most people are disappointed the first time they use AI for reconciliation, and the reason is not the tool — it is the wrong division of labour. Settle this table first; every step below follows it.

| Step | Who does it | Why |
| --- | --- | --- |
| Deciding which period and which accounts to reconcile | You | AI does not know whether you are reconciling November for the shop or the whole year for the household |
| Cleaning the statement and the ledger into one format | AI | Unifying dates and amounts, removing duplicates, and categorising are a machine's steadiest work |
| Matching line by line and flagging differences | AI | Matching hundreds of lines by eye, you will read the wrong row; a machine will not |
| Judging what a difference is | You | A timing gap, a fee, or a mistake — only you know what actually happened |
| Posting corrections and finalising the books | You | Changing your books is your decision; AI cannot change them for you |
| Deciding what must not be uploaded | You | Statements contain card numbers and names — strip them out before uploading, never paste a full statement into AI as it is |

## 2. The five-step workflow: from two lists to balanced books

### Step 1: Prepare the two lists — one ledger, one statement

Before reconciliation starts, get both original lists ready. With one missing, there is nothing to match.

1. **The ledger**: the record you normally keep — an Excel sheet, or a table exported from a bookkeeping app. It needs at least four columns: date, direction (in or out), amount, and what it was (for example, "Nov 5, income, $45, sold two sweaters"). Without the "what it was" column, you cannot judge a difference later — an amount alone will not remind you which transaction it was.
2. **The statement**: the transaction history exported from your bank, Alipay, or WeChat. Bank statements are usually exported as Excel or CSV from mobile banking or online banking. For the Alipay and WeChat export paths, follow our earlier [personal finance article](/posts/ai-personal-finance-management-2026/) (in Chinese) — app menus change with versions, so go by what your app actually shows.
3. **Align the period**: cut both lists to the same month, for example both from November 1 to November 30. If the periods do not line up, every difference you find will be fake. This step is the easiest to skip and the most likely to force a redo.
4. **Strip sensitive data before uploading**: if the statement contains full card numbers, ID numbers, or other people's full names, delete or mask them first, keeping only the four columns reconciliation needs: date, amount, direction, and what it was. Do the masking on your own computer, then send the file to AI. The statement is the original record — keep the original untouched and reconcile from the masked copy.

### Step 2: Let AI clean — both lists into one format

Two lists from different sources will never share a format: dates written as 11/5 in one and 2026-11-05 in the other; amounts with a currency symbol in one and a thousands comma in the other; the same purchase called "stock" in the ledger and "Some Trading Co." in the statement. Match them before cleaning and AI will count one transaction as two.

Send both lists together to a chat AI (ChatGPT, Claude, or Kimi can all read Excel and CSV files directly) and have it clean them — the exact prompt is Template 1 in Section 3:

- **Unify the dates**: all into a year-month-day format such as 2026-11-05.
- **Unify the amounts**: drop currency symbols and thousands commas; record income as positive and spending as negative, or split income and spending into two columns — pick one and keep the whole table consistent.
- **Remove duplicates**: where the same date, amount, and description appear twice, have AI flag them and ask you whether they are duplicates — do not let AI delete them by itself, because a wrongly deleted entry cannot be recovered.
- **Add categories**: have AI tag each entry by what it was — stock, shipping, platform fees, everyday spending. The categories do not need to be perfect the first time; a rough split is enough to see where the money went when you look at the differences.

Have AI send the cleaned result back as a new table, then check three things yourself before going on: whether any dates have slipped a row, whether any amount has lost a zero, and whether the flagged duplicates really are duplicates. If those three are fine, move to the next step.

### Step 3: Match line by line — formulas first, then AI for the differences

Matching runs in two rounds: first an Excel formula pass, then AI for what is left.

**Round one: Excel formula matching.** Next to the ledger, add a column that uses XLOOKUP or VLOOKUP to find each entry in the statement by "date + amount" — mark it "matched" when found and "to check" when not. If you do not know how to write the formula, ask AI to write it for you: tell it your actual column names and it will write the formula for those columns; copy it into Excel. The formula approach is covered in our earlier Excel guide, and the functions and the thinking behind them are the same.

**Round two: AI finds the differences.** Take the "to check" rows out on their own, send them to AI together with both lists, and have it judge each one: which entries are in the ledger but not in the statement; which are in the statement but not in the ledger; and which have the same amount but a date one or two days apart. The output should be one difference list in a fixed format: date, amount, description, difference type, likely cause. That list is the work order for Step 4.

### Step 4: Handle the differences — almost all of them are one of four kinds

With the difference list in hand, do not guess entry by entry. Classify first: almost every difference belongs to one of the four kinds below, and once you know which kind it is, you know what to do.

| Difference type | What it looks like | What to do |
| --- | --- | --- |
| Timing gap | The ledger records income on November 30, but the statement shows it arriving on December 1 | Not a mistake — it is in transit. Record it as "in transit" and it will match by itself at next month's reconciliation |
| Fees and deductions | The statement's spending is a few dollars more than the ledger's, or its income a little less | Post one fee entry, categorised properly, and it will stop showing up as a difference next month |
| Duplicate entry | The same transaction appears twice in the ledger | Delete the duplicate — but first confirm the statement really has it only once |
| Missed entry | It is in the statement but not in the ledger | Post the missing entry, and take a moment to think about why it was missed — did you forget to write it down on the spot, or did the other party use a different account? |

Once all four kinds are handled, the difference list should be down to a few entries you genuinely cannot place. Do not invent an explanation for those: mark them "to confirm", check the chat history or order screenshots from the time, and if you still cannot place them, leave them and look again at next month's reconciliation. A made-up entry is worse than a difference left open.

### Step 5: Produce the result — a reconciliation statement plus a month-end checklist, kept on file

Once the books balance, do not just remember "it matched" in your head. Keep one result sheet — you will rely on it next month and next year:

1. **Reconciliation statement**: one page is enough — opening balance, total income this month, total spending this month, closing balance, plus one line: "Matched X entries, Y differences, all handled." The closing balance must agree with the statement's month-end balance; if it does not, a difference is still unhandled.
2. **Month-end checklist**: one line per difference type handled this month, for example "timing gaps 2, fees 3, one missed entry posted". Read it before next month's reconciliation so the same mistake is not repeated.
3. **Keep the files**: the cleaned tables, the difference list, and the result sheet go into one folder named like "2026-11 reconciliation". Keep the original statement and ledger too — do not overwrite them. When anyone asks about a month's books later, the folder has the answer without reconciling all over again.

Walk through these five steps and reconciling once a month takes about half an hour once you are used to it: ten minutes to prepare and clean, ten minutes to match, ten minutes to handle differences and file the result. The first time will be slower, and almost all the extra time goes to Step 4 — working out what each difference is. Work it out once, and next month is faster.

## 3. Three prompt templates: copy and use as they are

Use the three templates in order: Template 1 for cleaning, Template 2 for matching, Template 3 for month-end. Replace the parts in brackets with your own details.

### Template 1: Clean the two lists

```
I have two lists to reconcile. Please clean them into one format.
List 1 is my ledger, List 2 is my bank statement, both for 1–30 November 2026.
Please do these things:
1. Unify all dates into YYYY-MM-DD format;
2. Remove currency symbols and thousands commas from amounts; record income as positive and spending as negative;
3. Where the same date, amount, and description appear twice, flag it and ask me — do not delete it directly;
4. Tag each entry with a category by what it was, for example stock, shipping, platform fees, everyday spending;
5. Output one cleaned comparison table, ledger and statement side by side, and list the format problems you found.
Do not invent any transaction. Do not change any amount.
```

### Template 2: Match line by line and output a difference list

```
Below are the cleaned ledger and statement. Please match them line by line and output a difference list.
Each row of the difference list must have exactly five columns: date, amount, description, difference type, likely cause.
Use only these four difference types: timing gap, fee, duplicate entry, missed entry. If you really cannot judge, write "to confirm".
Note: where the amount is the same but the date differs by one or two days, treat it as a timing gap first — do not count it as two different transactions.
Finally, count: how many entries matched, how many differences there are, and how many of each difference type.
```

### Template 3: Month-end, output the result statement

```
All differences are handled. Please output the November reconciliation result in this format:
1. Opening balance, total income this month, total spending this month, closing balance (the closing balance must agree with the statement's month-end balance);
2. How many entries of each of the four difference types were handled this month;
3. In three sentences, summarise where the money went this month: where income mainly came from, what the biggest spending was, and whether there was any unusually large spending.
No empty talk — every sentence must carry a number.
```

## 4. Three scenario playbooks

### Scenario 1: A small shop's month-end — stock, sales, and platform fees all mixed together

A small shop's books are the messiest: one stock purchase, dozens of sales, and the platform taking a cut, with the statement full of small in-and-out amounts. The playbook is to categorise before matching: when cleaning, have AI split the statement into stock, sales income, platform fees, and shipping, then match category by category — stock against the few large supplier payments, sales income against the total, platform fees on their own line. That way a difference is located fast: if the totals do not match, look at the fees line first — eight times out of ten, a fee was never recorded.

### Scenario 2: A freelancer paid from several platforms — money coming in from three places

A freelancer's income can arrive from three places at once: direct bank transfers from clients, platform payouts, and WeChat payments. The playbook is to merge before matching: combine the three sources' statements into one overall statement first, then match it against your own job records. Watch two things in particular: platform payouts are often delayed, so money earned at the end of the month may not appear until next month — record it as a timing gap; and platform service fees mean the amount received is less than the contract amount — post the shortfall as a fee, and do not treat it as the client underpaying.

### Scenario 3: Household monthly spending — two people keeping one set of books

When two people keep the household books together, the most common failure is "I thought you recorded it, you thought I recorded it." The playbook is to split the work before merging: at the start of the month, agree who records what — for example, one person records daily groceries and meals, the other records rent, utilities, and big purchases; at month-end, merge the two records into one ledger and match it against the bank, Alipay, and WeChat statements. Go through Step 4 together once the difference list is out — the missed entries can usually be placed on the spot. Household reconciliation is about knowing where the money went, not chasing every cent: small loose change that will not match can go in as one line of "miscellaneous spending" — do not spend half an hour hunting a few dollars.

## 5. Four pitfalls: hit one and the whole month is wasted

### Pitfall 1: AI mistakes two look-alike entries for one

Two transactions on the same day for the same amount are common — two $50 stock purchases, for example. Matching by amount alone, AI may count them as one entry, and the difference list comes up one short. The defence is to always match on "date + amount + description" together — a different description means a different entry. Rows in the difference list with the same amount and the same date deserve a second look by a human.

### Pitfall 2: Matching only the totals, not the details

Some people take a shortcut and only check "total income this month" — if the total matches, they assume everything is fine. But matching totals can hide two errors cancelling each other out: one entry overstated by $100 and another understated by $100 still leave the total balanced. The total is only a final check, never a substitute for line-by-line matching. The right order is to match line by line first, then check whether the total balances.

### Pitfall 3: Uploading the whole statement as it is, card numbers and names included

Statements often contain full card numbers, names, and sometimes ID numbers. Mask them before uploading: keep only the four columns — date, amount, direction, description — and delete the rest. Chat AI conversation records are outside your control, and masking is the only reliable protection. Company accounts and client payments need even more care: other people's information must never be uploaded in full.

### Pitfall 4: Treating money in transit as money lost

Income from the last day of the month often does not reach the statement until the 1st of next month — the most common timing gap of all. A beginner sees it in the ledger but not in the statement, assumes the money is lost, and hurriedly posts a spending entry to compensate — and the books get messier with every fix. Remember: check the date first. For differences within the last three days of the month, treat them as timing gaps; they will match by themselves at next month's reconciliation. If they still have not matched by then, treat them as missed entries.

## 6. Frequently asked questions

**Q1: How many entries a month make AI reconciliation worth it?**

Anything over twenty or thirty is worth it. Under ten, your eyes are faster; over fifty, AI's advantage is clear. The more entries, the more important the order: clean first, then match — never the other way round.

**Q2: I do not use Excel — can I use a bookkeeping app?**

Yes. Most bookkeeping apps can export Excel or CSV; export it and follow this workflow. What matters is that the export has date, amount, and description — without the description column, you cannot judge a difference.

**Q3: Could AI change one of my amounts while cleaning?**

It could, which is why Step 2 ends with a human check: have any dates slipped a row, has any amount lost a zero, and are the flagged duplicates really duplicates? Checking just those three things takes a minute. The final responsibility for amounts is yours — AI cleans the table, it does not keep your books.

**Q4: The ledger and the statement differ by a large amount — what do I do?**

Do not panic. Run it through the four types in Step 4 one by one: check for a timing gap first, then whether a large income or spending entry was missed, then whether something was recorded twice. If none of the four fits, search the chat history and order screenshots from the time. If you still cannot find the cause, mark it "to confirm" and keep it on file — never force the books to balance by inventing an entry.

**Q5: Can the reconciliation result be used directly for tax filing?**

No. This article only covers matching, not bookkeeping or tax filing. File taxes according to your tax authority's rules, and ask an accountant about formal accounts. The reconciliation statement is for your own reference, not a tax document.

---

**Verification note (2026-11-27):** This is a method guide and does not rest on any official policy document that needs checking line by line. The XLOOKUP/VLOOKUP matching approach follows our earlier Excel guide; uploading Excel/CSV files is a standard feature of ChatGPT, Claude, and Kimi; the Alipay and WeChat statement export paths are taken from our published personal finance article on this site, and app menus change with versions, so go by what your app actually shows. The article contains no invented transaction data — the figures in the templates are examples of format only. Category: "AI Tools Hands-On", four tags, internal links below.

**Internal links:** [How to Handle Excel with AI: Formulas, Cleaning, and Charts — the Complete Guide](/en/posts/ai-excel/), [AI Personal Finance: Alipay and WeChat Statement Export Paths](/posts/ai-personal-finance-management-2026/) (in Chinese), [How to Write a Weekly Report with AI: 5 Steps from a Diary to a Report You Can Submit](/en/posts/ai-weekly-report/).
