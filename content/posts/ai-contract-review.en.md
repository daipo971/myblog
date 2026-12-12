---
title: "How to Review a Contract with AI: 5 Steps to Understand the Key Clauses Before You Sign"
date: 2026-12-02T08:30:00+08:00
lastmod: 2026-12-07T12:00:00+08:00
draft: false
categories: ["AI Tools Hands-On"]
tags: ["Guide", "AI Office", "Contracts", "ChatGPT"]
description: "A complete method for reviewing contracts with AI: redact sensitive numbers before uploading, let AI break the contract down clause by clause against an 8-point checklist from China's Civil Code, check the specific points for employment, rental, and service contracts, and finish with a risk list. Includes three copy-paste prompt templates."
summary: "The danger in a contract is rarely that it has too many clauses — it is that you cannot tell which lines decide your rights. AI is good at the mechanical part: breaking a whole contract down against a checklist, flagging missing clauses, mismatched numbers, and vague wording. It cannot judge the facts: whether the salary, rent, or delivery date in the document matches what you actually agreed. This guide covers that division of labour in five steps, with an 8-point checklist drawn from China's Civil Code and three prompt templates you can copy directly."
showtoc: true
---

**The short version: the biggest risk in a contract is not that it has too many clauses — it is that you cannot see, or cannot understand, the few lines that decide your rights.** An employment contract, a rental contract, a service agreement: a dozen pages each, and the lines that matter are things like how long the probation period is, when the deposit comes back, how much breach of contract costs, and where a dispute gets resolved. Reading the whole thing word by word takes an hour or two, and you still may not spot the problem. That mechanical pass is exactly what AI does well: it breaks the entire contract down against a checklist and tells you which clauses are missing, which numbers do not match, and which wording is vague. But there is one thing AI cannot do for you: judge the facts. Whether the salary, the rent, or the delivery date written in the contract matches what you actually negotiated is something only you can check. Keep that division of labour in mind and this method will not go wrong.

This guide follows a simple path: first the right division of labour, then a general checklist drawn from China's Civil Code, then a five-step workflow, then what to watch for in the three most common contract types — employment, rental, and service contracts — and finally three prompt templates you can copy directly and the five easiest traps to fall into. One line to draw first: this guide is about *understanding* a contract, not legal advice. AI analysis only translates clauses into plain language. For clauses involving large amounts, heavy liability, or anything you still cannot understand, consult a lawyer before signing, or call China's legal services hotline, 12348. The checklists below are written around Chinese law, because that is where these contract types are most often signed by our readers; the workflow itself — redact, break down, check, list the risks — works for a contract in any country.

![Illustration: a person sitting at a desk reading a contract document while an AI assistant on the computer screen marks the key clauses one by one, with a cup of coffee and a pen on the desk](/images/ai-contract-review/cover.webp)

## 1. Get the division of labour right: what AI can review, and what it cannot

Many people are disappointed the first time they use AI to review a contract. The problem is usually not the tool — it is the division of labour. Settle this table first, and every step after it follows from it.

| Task | Who does it | Why |
| --- | --- | --- |
| Decide which contract to review and what matters most | You | AI does not know whether you care most about salary, the deposit, or breach liability |
| Break the contract down clause by clause and check it against a list | AI | Comparing dozens of clauses against a checklist is steadier work for a machine than for tired eyes |
| Flag vague wording and numbers that contradict each other | AI | Phrases like "as soon as possible" or "within a reasonable period" can be swept up in one pass |
| Check whether what the contract says matches what you negotiated | You | Only you know whether the conditions agreed out loud made it into the document |
| Judge whether a risk is acceptable and whether to ask for changes | You | Accepting a risk is your decision, not the AI's |
| Decide what must never be uploaded | You | ID numbers and bank card numbers in a contract must be redacted before upload — never paste the original in full |

## 2. The general checklist: 8 points to verify in any contract

Whatever the contract, run these 8 points first. The list comes from Article 470 of the Civil Code of the People's Republic of China: the content of a contract is agreed by the parties and generally includes the parties' names and addresses, the subject matter, quantity, quality, price or remuneration, the time, place, and manner of performance, liability for breach, and the method of dispute resolution. Parties may use model texts for each contract type as a reference.

| Checkpoint | What to look at | What happens if it is missing |
| --- | --- | --- |
| Party information | Both sides' full names, ID numbers or unified social credit codes, and addresses — all complete | If the other party is not fully identified, a dispute leaves you unsure whom you can even claim against |
| Subject matter | Exactly what is being bought, rented, or serviced — the more specific, the better | A vague subject matter means both sides tell a different story at delivery |
| Quantity | Amounts, units, and specifications; whether figures are written out | "A batch" or "several" is effectively no agreement at all |
| Quality | What quality standard applies, which standard governs acceptance, and who decides | Without an acceptance standard, delivery disputes cannot be settled |
| Price or remuneration | Amount, currency, payment method, payment timing, and who issues the invoice | A total price with no payment schedule invites delayed payment |
| Time, place, and manner of performance | When it is delivered, where, how, and what happens if it is late | With no deadline, the other side can drag things out indefinitely |
| Liability for breach | How much a breach costs, how it is calculated, and whether there is a cap | No breach liability means no real constraint |
| Dispute resolution | Where you go if negotiation fails: arbitration or litigation, and in which city | A dispute venue in the other party's city can double your cost of defending your rights |

These 8 points are not suggestions. They are the checklist you tick off on the first pass through any contract. Whatever is missing goes into your risk list first; then you decide whether to ask for it to be added or to accept things as they are. The original text of the article is in the Civil Code's Book Three on contracts, linked in the references at the end.

## 3. The five-step workflow: from receiving the contract to signing it

### Step 1: Redact — remove ID and bank card numbers before uploading

Contracts often contain ID numbers, bank card numbers, home addresses, and phone numbers. Handle those before anything is uploaded: delete or mask ID numbers, bank card numbers, and full addresses, and keep only what the review needs — the parties' names, amounts, deadlines, and the rights-and-obligations clauses. Do the redaction on your own computer, then send the file to the AI. Chat records with a chat AI are not under your control, so redaction is the only reliable protection. Be extra careful with company contracts and anything involving a third party: other people's information should never be uploaded whole.

### Step 2: Upload — send the PDF or Word file directly to the AI

ChatGPT, Claude, Kimi, and Doubao all accept direct file uploads. According to OpenAI's official documentation, ChatGPT can upload PDF, DOCX, and similar files and work with them inside the conversation; the entry point is the add-file button next to the input box, and button names may differ slightly by platform — go by what your app actually shows. Two cautions before uploading. First, make sure the file is a text-based PDF or Word document: with phone photos and blurry scans, AI can misread digits, so key amounts need a manual re-check. Second, a long contract can be uploaded in sections — review the most critical pages first, then add the rest.

### Step 3: Break it down — have AI produce a table against the 8-point checklist

Send the redacted contract to a chat AI and use the first template in Section 5 to have it break the contract down clause by clause. The output should be a fixed-format comparison table: clause number, a summary of the original wording, which checklist point it maps to, whether there is a problem, and what the problem is. When the breakdown comes back, check three things first: whether any numbers were misread (amounts, dates, and deadlines are the easiest to get wrong), whether any clauses were skipped (key content is sometimes hidden in appendices), and whether vague wording was actually flagged. Only when those three look right do you move on.

### Step 4: Check the type-specific points

With the general checklist done, check the points specific to your contract type. Employment contracts are covered in the first part of Section 4, rental contracts in the second, and service and cooperation contracts in the third. Once the type-specific points are checked, your risk list is essentially complete.

### Step 5: Produce the risk list, then re-check it before signing

Have the AI rank the problems by severity into a risk list with three tiers: must fix, should fix, and acceptable. "Must fix" usually means a missing essential clause, numbers that contradict each other, or one-sided breach liability. "Should fix" covers vague wording and unclear deadlines — things worth negotiating. "Acceptable" covers minor issues that do not touch your core rights. With the list in hand, go back to the original contract and verify it once more: every problem the AI flagged should correspond to an actual sentence in the document. If you cannot find the sentence, treat it as an AI error for now. After that re-check, take the list into the negotiation — or decide to sign as is.

Run these five steps and a typical contract of a dozen pages takes about half an hour: 10 minutes to redact and upload, 10 minutes for the breakdown and checks, 10 minutes for the risk list and re-check. The first time will be slower, and the extra time mostly goes into Step 4 — working out what a clause actually means. Understand it once, and the next contract goes much faster.

## 4. How to review the three most common contract types

### Employment contracts: all 9 mandatory clauses, no exceptions

Article 17 of China's Labor Contract Law requires an employment contract to include: the employer's name, address, and legal representative or principal person in charge; the employee's name, address, and ID number or other valid ID document number; the term of the contract; the work content and work location; working hours and rest and leave; labour remuneration; social insurance; labour protection, working conditions, and protection against occupational hazards; and any other matters that laws and regulations require to be included. Beyond the mandatory clauses, the parties may also agree on a probation period, training, confidentiality, supplementary insurance, and benefits. The original text is linked in the references.

With an employment contract in hand, watch three places:

1. **Is the probation period over the legal limit?** Article 19 of the Labor Contract Law sets the caps: for a contract term of three months or more but less than one year, probation may not exceed one month; for one year or more but less than three years, not more than two months; for a fixed term of three years or more, or an open-ended term, not more than six months. The same employer and the same employee may agree on a probation period only once. A contract with a term under three months, or one tied to completing a specific task, may not include a probation period at all. Probation counts inside the contract term. If only a probation period is agreed with no contract term, the probation does not stand and that period is simply the contract term. A one-year contract with a three-month probation period is over the limit.

2. **Is probation pay pushed too low?** Pay during probation may not fall below 80% of the lowest pay grade for the same position at the employer, nor below 80% of the salary agreed in the contract, nor below the local minimum wage where the employer is located. All three floors apply at the same time; missing any one of them is a violation.

3. **Is the pay written clearly?** "Handled under the company's compensation system" is not enough. The monthly salary, the payday, the performance-pay share, and how overtime is calculated all need to be on paper. The social insurance clause cannot be left blank either: whether the five insurances and housing fund are paid, and on what contribution base, must be stated in the contract.

### Rental contracts: the deposit, maintenance, and term trio

Article 704 of the Civil Code says a lease contract generally includes the name, quantity, and use of the leased property, the lease term, the rent and its payment period and method, and maintenance of the property, among other clauses. For a rental contract, watch four places:

1. **Term and form.** Under Article 707 of the Civil Code, a lease with a term of six months or more must be in written form; if the parties have not used written form and the term cannot be determined, the lease is treated as open-ended. A rental of half a year or more agreed only verbally hands the initiative to the other side: with an open-ended lease, either party can terminate at any time, needing only to notify the other a reasonable time in advance.

2. **The deposit.** How much it is, when it comes back, and under what conditions deductions are made all need to be in black and white. A contract that states only "deposit: X" with no return conditions is where move-out arguments start. Before moving out, photograph the condition of the home and keep the photos, so you can check the handover against the standard written in the contract.

3. **Maintenance responsibility.** Maintenance of the property itself generally falls to the landlord; damage caused by the tenant's improper use falls to the tenant. If the contract says "all maintenance is the tenant's responsibility," ask one more question: does that include ageing pipes and appliances that break down on their own?

4. **Rent and fees.** The monthly rent, the deposit-and-prepayment pattern (how many months of deposit, how many months paid at a time), who pays property management fees, utilities, gas, and internet, and whether the rent can rise mid-term — all of it belongs on paper. A verbal "management fees included" or "I'll cover the internet" that never made it into the contract effectively was never said.

### Service and cooperation contracts: money, delivery standards, breach liability

Freelance work, side jobs, and partnerships usually run on service contracts and cooperation agreements. Watch four things: money, delivery standards, breach liability, and intellectual property. For money, check three points: the total amount, the instalment milestones, and when the final payment lands — a large final payment paired with a vague acceptance standard is the classic recipe for being paid late. For delivery standards, check two: what the deliverable actually is, and by what standard it is accepted — including whether revisions are allowed if acceptance fails, and how many rounds. For breach liability, check two: what the other side pays if they deliver late, and what you pay if you deliver late — and whether the two sides are even. For intellectual property, check one: who owns what gets produced. If ownership is not written down, it defaults to the law and whatever was actually agreed, so asking beforehand saves far more trouble than arguing afterwards.

## 5. Three prompt templates: copy, paste, use

Use the three templates in order: the general template sweeps the whole contract first, then the type-specific template digs deeper. Replace the parts in parentheses with your own details.

### Template 1: General review against the 8-point checklist

```
Below is a contract (employment contract / rental contract / service contract). Please review it for me.

Check it against the following 8 points, one conclusion per point:

1. Is the party information complete?
2. Is the subject matter clear?
3. Are quantity and specifications written out?
4. What is the quality standard and acceptance method?
5. The price or remuneration: amount, payment method, and payment timing.
6. The time, place, and manner of performance.
7. How is liability for breach calculated?
8. Is dispute resolution arbitration or litigation, and in which city?

Output a comparison table: clause number, summary of the original wording, which checklist point it maps to, whether there is a problem, and what the problem is.

Then list three things separately: sentences with vague wording, numbers that contradict each other, and clauses that are missing.

Do not invent any legal provisions. When citing law, only state provisions whose source you are sure of; for anything uncertain, write "needs manual verification against the original text."
```

### Template 2: Employment contract deep-dive

```
Below is an employment contract. Please focus on four things:

1. Are all 9 mandatory clauses present? Which one is missing?
2. Does the probation period exceed the legal cap (3 months to under 1 year: max 1 month; 1 year to under 3 years: max 2 months; 3 years or more or open-ended: max 6 months; the same employer and employee may agree on probation only once)?
3. Is probation pay below the legal floor?
4. Are labour remuneration, social insurance, and working hours written clearly?

Give a conclusion for each item — no problem / problem found / needs manual verification — and quote the relevant sentence from the contract as evidence.
```

### Template 3: Rental contract deep-dive

```
Below is a residential lease contract. Please focus on five things:

1. Are the lease term, rent, deposit, and payment method written clearly?
2. Are the deposit return conditions and deduction situations stated?
3. How is maintenance responsibility divided — what does the landlord repair, what does the tenant repair?
4. What are the early-termination conditions and the penalty, and are they even on both sides?
5. If the lease term is six months or more, is the contract in written form?

Give a conclusion for each item, and quote the original wording of any problematic clause. Finish with a risk list in three tiers: must fix / should fix / acceptable.
```

## 6. Five traps: fall into one, and signing day becomes regret day

### Trap 1: AI invents legal provisions, article numbers and all

Legal text is where AI most easily fabricates with a straight face: article numbers and clause content that look real and turn out not to exist when checked. The defence is to verify every legal provision the AI cites against the original text yourself. The provisions cited in this guide — Articles 470, 704, and 707 of the Civil Code and Articles 17 and 19 of the Labor Contract Law — can all be checked in the official sources linked at the end. The line in the template, "for anything uncertain, write needs manual verification," is not politeness. It exists specifically to block this trap.

### Trap 2: Uploading the whole contract as-is, ID numbers included

A contract carries ID numbers, bank card numbers, and home addresses. Uploading it unredacted hands your personal information to a conversation you do not control. The defence comes before Step 3: redact first, upload second, keeping only what the review needs. The redacted copy is for reviewing; the original stays in your hands, untouched.

### Trap 3: Treating AI analysis as legal advice

AI can help you understand clauses and flag risks. It cannot give you a lawyer's conclusion. "Can I sign this contract?" is a question AI cannot answer responsibly. For large amounts, heavy liability, or clauses you cannot understand, consult a lawyer before signing, or call the 12348 legal services hotline. AI analysis is a reference, not a basis for a legal decision.

### Trap 4: Reading the main text but not the appendices, supplementary agreements, or verbal promises

Many contracts hide the key content in appendices: price lists, delivery checklists, and acceptance standards all live there, while the main text says only "see appendix." Review the main text and the appendices together — and if you have not received the appendices, do not sign yet. Verbal promises work the same way: a condition agreed in conversation that appears in neither the contract nor a supplementary agreement effectively was never agreed. Before signing, write every verbal promise into supplementary clauses, then sign.

### Trap 5: Staring at the price and ignoring breach liability and dispute resolution

First-time reviewers fixate on the money: the salary, the rent, the fee. But when something actually goes wrong, the clauses that decide the outcome are breach liability and dispute resolution: how much a breach costs, how it is calculated, whether there is a cap; and where a disagreement goes — arbitration or litigation, in which city. A dispute venue in the other party's city can double your cost of defending your rights. Only when those two clauses have been reviewed is the contract really reviewed.

## 7. Frequently asked questions

**Q1: My contract is a phone photo or a scan. Can AI still review it?**

Yes, with one extra manual check. Chat AI can read text in images, but with skewed photos and blurry handwriting, digits are the first thing to be misread. After the review, compare three kinds of numbers against the original: amounts, dates, and deadlines. If you can, ask the other party for a text-based contract file and review that instead.

**Q2: AI says a clause is a problem. Can I take that straight into a negotiation?**

Verify first, then negotiate. Find the sentence in the original contract that the AI flagged, and check any legal conclusion against the official text. Only then take it to the table — and when you do, stick to the clause itself: quote the original wording, explain the risk, and propose a fix. Do not say "the AI said so."

**Q3: I already signed. Is a review still worth it?**

Yes, and it is worth doing. After signing, what you are reviewing is the risk map: which clauses work against you, what to watch during performance, and which clause governs if something goes wrong. Keep the risk list on file and preserve evidence during performance according to it. Note that changing a signed contract requires both parties to agree; a one-sided change does not count.

**Q4: Is a free AI tier enough for contract review?**

For common contracts, yes. A dozen-page employment or rental contract fits in one free-tier pass. If a contract is too long to upload at once, split it into sections and review the most critical pages first. Upload counts and file-size limits vary by plan and version; go by each provider's official page — this guide does not quote specific numbers.

**Q5: AI found no problems. Can I sign with confidence?**

Not on that alone. AI reviews what is on paper: whether the clauses are complete, the numbers consistent, and the wording clear. Everything off paper — whether the other party is who they claim to be, whether the home actually belongs to the person renting it out, whether the conditions you negotiated made it into the document — is invisible to AI and entirely yours to check. "AI found no problems" means "no problems were found on paper." The final check before signing is always you.

---

**Verification record (2026-12-02):** Every legal provision cited in this guide was checked against the official text: Articles 470, 704, and 707 of the Civil Code against the officially published Book Three on contracts; Articles 17, 19, and 20 of the Labor Contract Law against the officially published full text; and ChatGPT's support for uploading PDF, DOCX, and similar files against OpenAI's official documentation. This guide contains no invented contract cases or data; numbers inside the templates are format examples. Category: AI Tools Hands-On (single selection), 4 tags, internal links below.

**Internal links:** [How to Write a Resume with AI: From Your Experience to a Version You Can Send (in Chinese)](/posts/ai-resume-interview-tools-2026/), [How to Reconcile Accounts with AI: 5 Steps to Match Bank Statements and Your Ledger (in Chinese)](/posts/ai-reconciliation/), [How to Write Meeting Notes with AI](/en/posts/ai-meeting-notes/), [AI Tools Hands-On](/en/categories/ai-tools-hands-on/).

## References

- Civil Code of the People's Republic of China, Book Three: Contracts (official text, lw.gov.cn)
- Labor Contract Law of the People's Republic of China (official text, sfj.beijing.gov.cn)
- Working with files in ChatGPT (OpenAI official documentation, openai.com)
