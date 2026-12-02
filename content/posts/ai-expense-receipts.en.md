---
title: "How to Organize Expense Receipts with AI: From Invoice Photos to a Summary Table in 5 Steps"
date: 2026-12-02T08:15:00+08:00
lastmod: 2026-12-02T08:15:00+08:00
draft: false
categories: ["AI Tools Hands-On"]
tags: ["Guide", "AI Office", "ChatGPT", "Kimi"]
description: "Stop copying invoices by hand at month-end: photograph or upload your e-invoices, let AI extract the date, seller, and amount into a summary table, and keep only two jobs for yourself — checking the numbers and verifying authenticity. Five steps, three copy-paste prompt templates, three scenario playbooks."
summary: "The slow part of expense claims is not spending the money; it is copying a pile of invoices one by one at month-end. AI can take the middle two jobs — reading the fields off each invoice and arranging them into a summary table. It cannot take the last two: checking that no amount was misread, and verifying that each invoice is genuine. This guide covers that division of labour in five steps, using only the chat AI you already have plus Excel."
showtoc: true
---

**The short version: the most time-consuming part of an expense claim is not the spending — it is sitting in front of a pile of invoices at month-end, copying them one by one.** Paper invoices, e-invoice PDFs, itinerary screenshots on your phone, ride-hailing e-receipts: four kinds of documents mixed together, some existing only as photos. Copying one invoice by hand means checking five or six fields — code, number, date, amount, tax — so twenty invoices means well over a hundred checks. One wrong digit and Finance sends the whole claim back. AI can take over the middle two jobs: recognising the fields on each invoice and arranging them into a summary table. It cannot take over the last two: checking that no amount was misread, and verifying that each invoice is genuine. This guide is built on that division of labour: five steps, three prompt templates you can copy directly, and three scenario playbooks — using only the chat AI you already have plus Excel, with no new software to install.

One line to draw first: this guide covers *organising documents* — turning invoices into one clean summary table. Your company's reimbursement policy, approval flow, and receipt-sticking rules are set by your Finance department, and this guide does not replace them. For formal tax questions, ask the tax authority or an accountant. The workflow below is written around China's invoice (fapiao) system, including the official verification platform; the method itself — photograph, extract, summarise, verify — transfers to any country's receipts.

![Illustration: several invoices spread on a desk, a computer screen showing a finished expense summary table, a phone and calculator beside it](/images/ai-expense-receipts/cover.webp)

## 1. First, the division of labour: what AI can and cannot do

Organising an expense claim is really three jobs chained together. First, read the information off each invoice. Second, sort by expense type and summarise into a table. Third, confirm every invoice is genuine, valid, and acceptable under company rules. The first two are pure legwork and exactly what AI is good at: reading images, recognising text, filling tables, adding totals — today's chat AIs all do this. The third is beyond AI: whether an invoice is genuine has to be checked on the tax authority's verification platform, and whether it can be claimed depends on company policy — some companies require an itemised bill with meal invoices, some cap hotel rates per night. AI does not know your company's rules and cannot sign off on Finance's behalf.

Keep this division in mind and the workflow below will not go wrong: **AI reads and arranges; you check, verify, and submit under company policy.** Every amount, date, and invoice number AI outputs needs your eyes before submission — if a wrong number goes in, the responsibility sits with the person who submitted the table, not with the AI.

## 2. Tool comparison: which chat AI to use

You do not need dedicated expense software, and you do not need to learn an OCR tool. The chat AI already on your phone can do this job; the only question is which one feels smoothest. The four below are the ones most commonly used by readers in China. The comparison covers only what matters for expense work, and prices and quotas follow each provider's official pages — this guide deliberately avoids specific numbers, which change often.

| Dimension | ChatGPT | Kimi | Doubao | Qwen (Tongyi) |
| --- | --- | --- | --- | --- |
| Upload invoice images | Yes | Yes | Yes | Yes |
| Upload e-invoice PDFs | Yes | Yes | Yes | Yes |
| Upload many at once | Multi-file upload | Batch upload, up to 50 files at a time per its help centre | Multi-file upload | Multi-file upload |
| Output a summary table | Markdown table, pastes into Excel | Markdown table, pastes into Excel | Markdown table, pastes into Excel | Markdown table, pastes into Excel |
| Best for | People who already have an account and handle documents with it | People with many invoices who want one batch upload | People who already use the Doubao app daily | People who already use the Qwen app daily |
| Watch out | Free tier has usage limits; split large batches | Check the per-file size limit before a big batch | Results still need manual checking | Results still need manual checking |

The selection rule is simple: **use whichever one you already use; do not switch tools just for expense claims.** The four are not meaningfully different at this job. The real difference is habit: if you already read documents with Kimi, uploading invoices to Kimi feels natural; if you have thirty or forty invoices saved up, Kimi's batch upload saves effort; with only a handful of invoices, any of them works. Do not register a new account or buy a membership for this — the free tier handles a few dozen invoices comfortably.

One more option to keep separate: the AI built into Excel or WPS can also help summarise, but that belongs to step four. Let the chat AI read invoices into a table first, then let the spreadsheet do the totalling. Two different tools for two different steps — do not mix them up.

## 3. The five steps: from a pile of invoices to one summary table

### Step 1: Gather everything and sort into three piles

Before touching AI, collect every document and sort it into three groups:

1. **E-invoice source files**: PDFs or OFD files downloaded from email, SMS links, or invoicing platforms. These are the easiest — upload them directly, no photography needed.
2. **Paper invoices**: meals, taxis, hotels. Before photographing, sort them into piles by expense type — transport in one pile, lodging in another, meals in a third — and upload pile by pile so AI's categories do not get crossed.
3. **Itineraries and screenshots**: flight itineraries, train tickets, ride-hailing e-receipts. Note that an itinerary is not an invoice: some companies require both, some accept only one. Ask Finance before you submit, not after.

Photography has three requirements, all from experience: lay the invoice flat on a plain surface with all four corners in frame; keep the light even so your phone's shadow does not cover the text; zoom in afterwards and confirm the amount and date lines are readable before uploading. A blurry photo makes AI guess the digits, and guessed digits cost you more time later than a retake costs now. Batch size matters too: 5 to 10 invoices per batch works well. Beyond 10, AI starts mixing fields between invoices. With many invoices, run several batches and merge at the summary stage.

### Step 2: Redact before you upload

An invoice carries two kinds of information: what reimbursement needs, and what must not leave your hands. The buyer name and tax number are needed — keep them. Personal phone numbers, ID card numbers, and bank card numbers are not needed — mask or crop them out before uploading. Paper invoices rarely show these, but itinerary screenshots often contain full ID numbers, so check every screenshot before it goes up.

Your company's invoice header and tax number are sensitive too: upload them only to your own AI account, and never post a screenshot with a company header into a public group to ask a question. Chat AI conversations are not under your control, so redaction is the only reliable protection. Company accounts and claims you file for colleagues need even more care — other people's information should never be uploaded whole.

### Step 3: Extract into a table — copy this prompt

This is the core step. Upload one batch of invoices and attach this template; with the fields and format pinned down, AI has no room to improvise:

> "Please read the invoice images above and extract the information from each invoice into a Markdown table with these columns: No., Issue date, Seller, Expense type, Invoice number, Amount (tax included), Notes. Requirements: keep amounts to two decimal places; for any field that is illegible or uncertain, write 'unclear' — do not guess; do not list the same invoice twice; add a total row at the end."

Three points deserve emphasis. First, **the "write 'unclear', do not guess" line is mandatory**. Without it, AI confronted with an unreadable digit will invent a plausible one — and invented digits look exactly like real ones, which is how claims get rejected. Second, make AI use *your* expense categories — transport, lodging, meals, office — by naming them in the prompt, so it does not invent its own labels. Third, for e-invoice PDFs, upload the source file rather than a screenshot: the text layer is directly readable and recognition is far more accurate.

When the table comes back, run a quick check before summarising. Count the rows: 8 invoices uploaded means 8 rows — one more is a duplicate, one fewer is a miss. Scan the amount column, watching decimal points and the digits 1, 7, and 9, which are the easiest to misread. Scan the date column for issue dates confused with print dates. Three checks, one or two minutes, and most errors die here.

### Step 4: Merge and summarise into the claim table

Merge the batch tables into one master table grouped by expense type. Let AI do this step too:

> "Please merge the tables below into one expense summary table, grouped by expense type: transport, lodging, meals, office. List the details in each group, add a subtotal at the end of each group, and a grand total at the end. Output a Markdown table that I can paste into Excel."

After pasting into Excel, recalculate the grand total with a SUM formula and compare it with AI's total. If they disagree, look first for duplicate rows, then for amounts AI reformatted — for example 128.00 written as 128, which Excel may treat as text that formulas skip. Fix the summary table's shape once and reuse it every month: five columns — date, seller, expense type, invoice number, amount. Drop any one of them and future lookups become painful.

If you also need to reconcile the summary against your bank records, the method is the same as in our guide [How to Reconcile Accounts with AI (in Chinese)](/posts/ai-reconciliation/): the expense summary is a spending ledger, and matching it line by line against bank statements and bookkeeping apps surfaces both omissions and duplicates. For the spreadsheet mechanics — formulas, cleaning, charts — see [How to Handle Excel with AI: Formulas, Cleaning, and Charts — the Complete Guide](/en/posts/ai-excel/).

### Step 5: Verify authenticity, then submit under company policy

Verify first, submit second — never the reverse. Verification runs on the State Taxation Administration's national VAT invoice verification platform ([inv-veri.chinatax.gov.cn](https://inv-veri.chinatax.gov.cn)): enter the invoice code, invoice number, issue date, and the amount or the last 6 digits of the check code. Per guidance published by local tax bureaus under the State Taxation Administration: invoices issued within the last 5 years can be checked, invoices issued today are checkable today, and each invoice can be checked online 5 times per day — beyond that, wait until the next day.

Results come in four kinds, each handled differently:

| Result | Meaning | What to do |
| --- | --- | --- |
| **Normal** | The invoice matches the tax authority's record | Claimable; file it |
| **Voided** | The issuer has voided this invoice | Not valid evidence; ask the issuer to reissue |
| **Mismatch** | At least one item disagrees | First check you typed it correctly; if so, contact the issuer or its tax authority |
| **Not found** | No record of this invoice | Common causes: issued too recently for data to sync, issued offline and not yet uploaded, or a mistyped check item. Wait a day or two and retry; if still missing, contact the issuer |

After verification, file three things together in a folder named by month: the summary table, the invoice originals (keep paper originals; keep e-invoice source files), and screenshots of the verification results. Verification attempts are limited, so you do not need to check every invoice — check the large ones and the unfamiliar sources first, and spot-check invoices from regular channels like hotel chains and airlines. One final reminder: the summary table is not evidence. The evidence is always the invoice itself. What format Finance wants, how receipts must be stuck, and how approval flows are all set by company policy.

## 4. Three scenario playbooks

### Scenario 1: One business trip, dozens of mixed receipts

The classic post-trip folder: flights, hotels, taxis, and meals all mixed together. Play it by sorting before uploading — transport in one batch, lodging in another, meals in a third — producing one table per batch and merging at the end. Where itineraries and invoices come in pairs, have AI mark the Notes column "itinerary attached" or "no itinerary", so missing itineraries get fixed before Finance finds them. For hotel invoices, check whether an itemised bill is attached; some companies require it, so photograph the bill together with the invoice.

### Scenario 2: Small, frequent expenses saved up for a month

Ride-hailing, food delivery, office supplies — thirty or forty small invoices a month, none of them large. The play is to upload weekly instead of hoarding until month-end: ten minutes every Friday, one table per week, and at month-end you simply merge four weekly tables. Small invoices are the easiest to lose and the easiest to duplicate — the same ride-hailing receipt exported once from the app and screenshotted once more will arrive twice. The "do not list the same invoice twice" line in step 3 guards against this, and a final de-duplication by invoice number at merge time catches the rest.

### Scenario 3: Summarising for a team or department

When you collect colleagues' invoices, format chaos is the main enemy: one person sends a PDF, another a photo, a third a bare screenshot. Standardise first: ask everyone to rename files as "date-type-amount" before sending, or send originals for you to process uniformly. Add a "Claimant" column to the summary table and subtotal by person, so Finance can see at a glance whose money is whose. Redaction matters even more here: keep only the fields reimbursement needs, and never let colleagues' ID numbers or phone numbers into the summary table.

## 5. Pitfalls

### Pitfall 1: AI misreads a digit and you submit without checking

The most common failure: a handwritten 7 read as 1, a blurry 9 read as 3, an amount off by one digit, and Finance bounces the claim. The only defence is the manual check — amounts, dates, and invoice numbers, line by line. The quick check at the end of step 3 is not optional. For the largest invoices, compare against the paper one more time, separately.

### Pitfall 2: The same invoice claimed twice

E-invoices can be printed endlessly, and duplicate claims are hard to spot in a system — but duplicate reimbursement is a clear violation, punished by clawback at best and a mark on your record at worst. De-duplicate by invoice number: highlight duplicate values in that column with Excel conditional formatting and keep one row per number. Move claimed invoices' source files into a "claimed" folder so they never mix with pending ones.

### Pitfall 3: Treating the summary table as evidence

The summary table is your own statistic, not reimbursement evidence. Finance wants invoice originals and verification results; the table just helps them read faster. Submit all three — originals, summary, verification screenshots. Without originals, the prettiest table is worthless.

### Pitfall 4: Remembering an invoice after it expires

Many companies require claims within three months of the invoice date; beyond that, no reimbursement — the exact window is set by company policy. Sort by issue date in step 1 and process the oldest invoices first; the weekly-upload habit also prevents expiry. If an invoice has already expired, ask Finance whether a remedy exists instead of quietly attaching it and hoping.

### Pitfall 5: Uploading itineraries with full ID numbers

Itineraries and train-ticket screenshots often show complete ID card numbers. Mask them before uploading to AI. If you already uploaded one, delete that conversation from the AI's history. Be doubly careful with documents you handle for other people.

### Pitfall 6: Believing AI's version of the reimbursement rules

AI will tell you with total confidence that "meal invoices need an itemised bill" or "the hotel cap is 500 yuan a night" — rules it has stitched together from elsewhere. Every company differs. Company policy has exactly one source: your company's finance policy document and your Finance colleagues' confirmation. When in doubt, ask Finance before submitting, not after.

## 6. Frequently asked questions

**Q1: I only have three to five invoices a month. Is AI worth it?**
Yes, with a shorter flow: photograph, upload, get the table, check it — four steps, ten minutes, still faster than copying by hand. With few invoices the checking step matters more, not less: in a small sample, one error stands out.

**Q2: Is the free tier of these AIs enough for invoice work?**
In common cases, yes. A few dozen invoices in batches fit within free limits. A hundred-plus invoices saved up, or a scanned PDF dozens of pages long, may fail to upload or stall midway on a free tier — splitting into batches solves it. Quotas and file-size limits vary by plan and version; check each provider's official pages, as this guide avoids specific numbers.

**Q3: My paper-invoice photos keep coming out blurry. What now?**
Change the setup first: lay it flat, use the flash, shoot closer, then zoom in to check. If it is still unclear, run it through a scanning app before uploading. For fields that remain unreadable, have AI write "unclear" and fill them in by hand from the paper — never let AI guess.

**Q4: My e-invoice is an OFD file and AI cannot open it. What now?**
OFD is the fixed-layout format commonly used for Chinese e-invoices. Convert it to PDF first: invoicing platforms usually offer a PDF download, or use your system's print-to-PDF. After converting, check that the amount and date survived unchanged, then upload.

**Q5: Verification says "not found". Is it a fake invoice?**
Not necessarily. Rule out three common causes first: the invoice was issued recently and its data has not synced to the platform yet (wait a day or two); the issuer invoiced offline and has not uploaded the data; or a check item was mistyped, such as the last 6 digits of the check code. If all three are excluded and it still cannot be found, contact the issuer — do not jump straight to "fake".

**Q6: Can I use the summary table for tax filing?**
No. This guide covers organising documents, not bookkeeping or tax returns. Tax filing follows the tax authority's rules, and formal accounting questions belong to an accountant. The summary table is an internal working document for you and Finance, not a tax voucher.

## 7. Summary

The right division of labour for expense claims: AI reads and arranges, you check, verify, and submit under policy. Run the five steps — gather and sort, redact, extract with the prompt template, merge and summarise, verify and file — and a month of invoices takes about half an hour. Three habits are worth keeping: upload weekly instead of hoarding until month-end; always check the amount, date, and invoice-number columns; de-duplicate by invoice number and file the verification screenshots. Next month, the prompt templates and table format carry straight over, and the job gets faster each time.

Once the receipts are organised, two follow-ups pair naturally: reconcile the summary against your bank statement using [How to Reconcile Accounts with AI (in Chinese)](/posts/ai-reconciliation/), and fold the month's spending into a report using [How to Write a Weekly Report with AI](/en/posts/ai-weekly-report/). More AI office workflows live in the [AI Tools Hands-On](/en/categories/ai-tools-hands-on/) category.

---

**Verification record (2 December 2026):** Official information in this guide was checked against primary sources: the national VAT invoice verification platform's address and method follow guidance published by local tax bureaus under the State Taxation Administration (invoices from the last 5 years checkable, same-day invoices checkable the same day, 5 online checks per invoice per day, voided invoices invalid as claim evidence); ChatGPT's file-upload capability follows OpenAI's official documentation; Kimi's batch upload (up to 50 files at a time) follows Kimi's help centre; the four verification outcomes and their handling follow the verification guide published by the Guangxi tax bureau under the State Taxation Administration. This guide contains no fabricated invoice data or reimbursement cases; numbers in the templates are format examples. Practices such as "upload weekly" and "5 to 10 invoices per batch" are labelled as experience-based. Company claim windows, hotel caps, and similar rules are left to each company's finance policy, with no specific figures stated. One category, four tags.

**Internal links:** [How to Reconcile Accounts with AI (in Chinese)](/posts/ai-reconciliation/), [How to Handle Excel with AI: Formulas, Cleaning, and Charts — the Complete Guide](/en/posts/ai-excel/), [How to Write a Weekly Report with AI](/en/posts/ai-weekly-report/), [AI Tools Hands-On](/en/categories/ai-tools-hands-on/).

## References

- [National VAT Invoice Verification Platform (State Taxation Administration)](https://inv-veri.chinatax.gov.cn)
- [What invoice verification results mean and what to do next (Guangxi tax bureau, State Taxation Administration)](https://guangxi.chinatax.gov.cn/xwdt/ztzl/lszt/qsbsysjh/fp/202107/t20210728_342988.html)
- [Working with files in ChatGPT (OpenAI official documentation)](https://openai.com/academy/working-with-files/)
- [Kimi official site](https://kimi.moonshot.cn)

## Changelog

- 2026-12-02: English edition published (Chinese original first published 2026-12-01).
