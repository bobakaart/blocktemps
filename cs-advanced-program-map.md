# Customer Service Advanced — Program Map

Living reference for all 6 courses. Check it before building or editing any course so the courses stay consistent and can refer to each other. Update it whenever a decision changes.

Voice/tone/structure model: Customer Service Basics (see `customer-service-style-guide.md`).
Outline and SME notes: project doc `Outline and brainstorm`.

---

## 1. Courses

| # | Course title | System focus | Area on the Program Map Banner | Status | Storyboard |
|---|---|---|---|---|---|
| 1 | Lifecycle of an Invoice | NBS + Oracle – Billing | Work order to invoice | Draft v2 storyboard (after SME review Dec 2); first pass in Rise due Dec 11 | https://claude.ai/artifact/XTTwT1SShS5JfBq7mivGgS · local: `ID Helper/CS Advanced/01-lifecycle-of-an-invoice-storyboard.html` |
| 2 | Billtrust (title TBD) | Billtrust | Client pays online | Not started | — |
| 3 | Oracle – Receipts (title TBD) | Oracle – Receipts | Payment recorded | Not started | — |
| 4 | Power BI (title TBD) | Power BI | Reports | Not started | — |
| 5 | Commercial Accounts: Why It Matters | — | Also in the program: Commercial accounts | Not started (SME: Jennifer Serrano) | — |
| 6 | Commercial Accounts: Getting the Details Right | NBS/ELM | Also in the program: Commercial accounts | Not started | — |

Program rules:
- **Learners take the courses in order** (1 → 6). That's the norm, so write every course assuming learners finished the ones before it. Never mention taking courses out of order or "if you're taking the program in order." Later courses can build on earlier ones directly (e.g., "In Lifecycle of an Invoice, you learned…").
- No intro course. Each course opens with its own "where it fits" intro and the Program Map Banner (library block `cs-you-are-here`) on the Learning outcomes page, between the Welcome text and the outcomes list.
- The money does NOT always move in one order (Bryan): Billtrust is one of ~10 ways to pay, checks skip Billtrust and go straight to Receipts, deposits are paid before an invoice exists, and Power BI looks over everything a day behind. The course order is a learning order, not the order money moves. Never describe the program as a straight line.
- **Regions: one program for everyone (US, Canada, UK/Ireland).** No separate country versions (decided Dec 2).
  - **Canada:** only Billtrust differs (of the 3 main ways to take a payment, Canada lacks one, one is the same with a toggle to switch to Canada, and the website login is somewhat different). In the Billtrust course use clearly labeled sections: "For US users… / For Canada users…". Erin to list the differences.
  - **UK/Ireland:** not on Billtrust yet (it's on the roadmap); everything else is the same. The Billtrust course opens with a UK/IRE note ("not available yet, good to know, you can scroll through"). Other courses add a short UK/IRE note where Billtrust first comes up (Basics pattern: "UK/IRE-only content … End of region-specific information"). Remove the notes if UK/IRE adopts Billtrust.
- **SMEs:** Erin leads going forward; Bryan stays on for timing and Oracle (he confirms exact times with Dave and Vishal).
- No Program Acknowledgement.
- "Getting started" lesson = copy/paste from an existing course. Don't draft it.
- Each course lists its own outcomes. The Welcome text carries the program goal: "Together, they help you answer client billing and payment questions quickly and accurately."

## 2. The story thread

- The program tells the story of **an invoice in general**: "Every invoice has a story." There's no named recurring client and no fixed invoice number.
- **Invoice numbers are 3 digits** (e.g., 314, 582).
- **Client names are short and easy to pronounce** (e.g., Ms. Carter, Mr. Lee). They may be read aloud in narration.
- **Scenario clients are one-offs per course.** Give each course its own clients and invoice numbers, and log them below so the next course doesn't reuse them by accident.

| Course | Scenario clients / records used |
|---|---|
| C1 | Ms. Carter: invoice 314, paid by check 1088 (asks if it's paid, wants a copy). Mr. Lee: dropped off a check for invoice 582, which NBS shows as open, so check Oracle first. |

## 3. Shared facts (single source of truth)

Use the same wording and numbers in every course.

- **Billing is highly automated.** LACs don't do anything in Oracle to create or send an invoice. Their part is completing the work order in NBS.
- **Statuses:** Work Order Review → Billing Review → Completed → Pending Invoice → Invoiced.
- **Say "NBS Billing Review"** (Erin). The LAC's last step is **Complete** (confirmed Dec 2, not Save).
- **Work orders arrive whenever Arborist Reps sync** (any time: 5 AM, 2 PM, several times a day, or days later). Admins must check Billing Review **at least once a day**. No notifications for admins (Erin "99.9% sure"; TBC).
- **Don't mention that Arborist Reps or Division Admins can also complete work orders** (SMEs: learners might think someone else will do it).
- **No completion, no invoice.**
- **Day 0–2 timeline:** Day 0 complete in NBS · Day 1 ~2–4 AM (TBC) to Oracle, invoice created during the day, ~6 PM sneak peek in NBS · Day 2 early AM to print vendor, ~2 PM PDFs back to Oracle, by 4:30 PM in Billtrust (last stop). Write times as when it's reliably there ("by 4:30 PM"), matching the Road Trip Timeline; all are placeholders until Bryan confirms. **These are scheduled Oracle jobs with exact times; Bryan will confirm them. Use exact times once known, since admins notice 6:01.**
- **Delays:** rare; describe them as "system maintenance." If the schedule is affected, **Customer Service** alerts offices. Otherwise, trust the system.
- **NBS updates from Oracle once a day at 6 PM.** Payment files load into Oracle starting around 7 AM, so Oracle is up to date during the day and NBS isn't.
- **"Open in NBS, but the client says they paid?"** Paid on the website → **check Billtrust** (Billtrust payments show there first; Oracle may not show them yet). Paid by check → **check Oracle** (it posts in Oracle; NBS and Billtrust still show the invoice open until NBS updates).
- **Power BI is a day behind Oracle and two days behind Billtrust.** Not for client lookups. Use Oracle and Billtrust for those (real-time).
- **Billing vs. Receipts:** same coin, one tab apart. Billing = start from the invoice. Receipts = start from the payment.
- **Copies and reprints MUST come from Oracle** (bold, must-know). NBS has older versions, and its invoice number ends in "-0," legally a different invoice number. Use cases: the original invoice, or an updated one after a discount or payment. View Image = live, up-to-date copy; Reprint = one already generated.
- **Billtrust** accepts credit card, debit card and bank account only. It's one of about 10 ways clients pay.
- **LACs don't move or refund money.** They submit a Customer Service request, and Customer Service processes it.
- Team that monitors the system and alerts offices: **Customer Service**.

## 4. Cross-references between courses

| From | Points to | Wording / spot |
|---|---|---|
| Course 1 · Billing vs. Receipts coin | Course 3 | "This course covers Billing. You'll learn how to research payments in Oracle – Receipts, later in this program." (swap in Course 3's fun title) |
| Course 1 · "Open in NBS, but the client says they paid?" | Courses 2 and 3 | Website → Billtrust, check → Oracle. Billtrust and Receipts courses should repeat the same rule in the same words. |
| Course 1 · Moving on | Course 2 | "The invoice is in the client's mailbox and in Billtrust. The next part of the story: how the client pays it." |
| Course 2 · bridge (brainstorm) | Course 3 | "To research what happened in Billtrust, or payments made other ways, use Oracle – Receipts and Billing." |
| Course 3 | Course 1 | Billing vs. Receipts coin (reuse the same graphic) |
| Course 4 | Courses 1–3 | "Power BI vs. Oracle and Billtrust" and the data-flow timing |
| All courses | All | Program Map Banner (`cs-you-are-here`) with `youAreHere` set for that course |

Rule: when another course covers something, point to it in one line instead of re-teaching it.

## 5. Shared building blocks

- **Program Map Banner** (library block `cs-you-are-here`, built by Bob 2026-11-20; replaces the earlier "Follow the Money" / "Where the Money Goes" specs). A view-only banner (nothing to click): Work order to invoice → fork: Client pays online (Billtrust) or Client pays another way (Check, EFT, ACH; greyed out and dashed because it's not covered in the program) → Payment recorded (Oracle – Receipts) → Reports (Power BI). Below the map, a Commercial accounts box holds two boxes, one per course (Why It Matters, Getting the Details Right), so either can be highlighted. Each box: line 1 = what happens, line 2 = course name. Pick the highlighted box from the dropdown on the block's card in the library (saved in the copied code as `CONFIG.youAreHere`): `invoice` (C1) · `billtrust` (C2) · `recorded` (C3) · `reports` (C4) · `commercialWhy` (C5) · `commercialDetails` (C6). The graphic has no heading or caption inside it; the per-course caption is a Rise body text block above it. Placement: Learning outcomes page, after the Welcome text. Deposits aren't on the banner; cover them in the Billtrust course. **Pending rename (Bryan, Dec 2; do when building Module 2):** "Client pays online / Billtrust" → "Billtrust payments / Online payments, office calls"; "Client pays another way / Check, EFT, ACH" → "Non-Billtrust payments / Check, EFT, ACH, etc." Course names in the boxes switch to the fun course titles once set.
- **Learning outcomes page template (same in every course):**
  1. H1 "Learning outcomes" · H2 "Welcome!" · Body: "[Course] is the [Xth] of 6 courses in the Customer Service Advanced program designed for Local and Division Administrative Coordinators. Together, these courses help you answer client billing and payment questions quickly and accurately."
  2. H2 "The story of an invoice" + tagline "Here's where this course fits." (identical in all courses)
  3. A Rise body text caption (changes per course), then the Program Map Banner (`cs-you-are-here`) with `youAreHere` set. C1 caption: "Each course covers one part of the map. This course is where the story starts: how a work order becomes an invoice."
  4. "By the end of this course, you should demonstrate these learning outcomes:" + list (no extra header; add a divider only if it feels crowded).
- **Headings on every block (storyboard rule):** every block's code starts with its own learner-facing heading, even if it ends up unused. Mark skippable ones `(optional)`. Levels: lesson title = Rise lesson name, `H2` = block heading, `Tagline` = optional line under it.
  - Practice interactions with right/wrong answers → heading **Knowledge Check** (same as the Company Introduction Course), then an optional one-line lead-in, then the instruction line.
  - Practice client scenarios → heading **Practice client scenarios** (Basics wording).
  - Explore interactions (nothing to get right) → a short descriptive heading, often a question ("What can I see on the Billing screen?").
  - Bridge lines → optional heading **Up next**.
  - Storyboard card titles are labels for Bob only and are never shown to learners; only code-block text goes into Rise.
- **Concept blurb on every block (storyboard rule):** each block also gets a short plain-language "Concept note - for review" (1–3 sentences: what the block is, what learners do, what it needs from SMEs). Bob can paste it into Rise in place of the full block so reviewers can comment on the direction before it's built.
- **Moving on template:** a story hand-off line about "the invoice," then "In the next course, [course], learn how to [focus]." (Course 6 ends the program instead.) Then "Course complete" + "Nice job! You have completed the course." + a one-line joke + Get Credit.
- **Course-complete jokes used:** C1 "Now go check Billing Review. We'll wait." (Don't reuse a joke in another course.)
- **Library blocks used:** C1 native Rise Sorting "Myth or fact?" check + a short "Here's the scoop" recap, since Rise Sorting has no per-card feedback (replaced Reorder Steps on Dec 9; ordering 3 obvious steps tested nothing), Chat Scenario Simulator (practice calls; sender label = client name), Two-Sided Coin (`coin-sides`, Billing vs. Receipts; reuse it in C3 Receipts), Tap Toggle Compare ("paid on the website / paid by check"), Road Trip Timeline (`cs-road-trip`, Tier 3, Day 0–2 invoice timeline in Lesson 5; built by Bob Dec 9, replaced the native Rise Timeline; times are placeholders until Bryan confirms), suggested Choice Branch Tap for the second scenario so two phone chats aren't back to back.
- **SME review changes (storyboard rule):** after each SME review, mark every changed block in the storyboard (colored border + action chip: Edit text / New / Delete / Move / Swap / Image / Rise-only fix / Waiting on SME / Your call, with before → after and the SME quote), and add a "Review changes" tab listing every Rise edit with jump links and tick boxes.
- **New blocks to add to the ID Helper library** are tracked in `ID-HELPER-NEW-BLOCKS.md` (project doc `claude/ID-HELPER-NEW-BLOCKS.md`, and in the ID Helper folder root).

## 6. Visual system

- **Tag motif:** a price tag hanging on a branch (a pruning job waiting to become an invoice), Bob's idea, liked by Erin. The same tag rides along on the invoice envelope in the "overnight road trip" image. Carry it into later courses.
- **Course thumbnail series:** same style, one object per course: envelope (C1), phone with a pay button (C2), check stamped PAID (C3), bar chart (C4), commercial TBD (C5–6).
- **Character avatars:** one consistent illustrated style for all scenario clients plus a "You" LAC avatar. Each course gets its own clients (C1: Ms. Carter, Mr. Lee).
- **Icon set** (from the Program Map Banner; reuse the same SVGs elsewhere for consistency): clipboard (work order to invoice), phone (pays online), bank plus check (pays another way), check with a PAID tick (payment recorded), bar chart with a clock (reports), office building (commercial).
- **Two clients, two paths:** in later courses, show one client paying online in Billtrust and another paying by check that skips Billtrust and goes straight to Receipts. Use this to show the order isn't fixed.
- **Screenshots:** Erin sends a clean version plus a marked-up version (arrows showing what to click) for each screen. NBS: the dummy account (Nick's) or a real work order with the client's name and address changed. Oracle has no test version (it's tied to payroll and ADP), so Oracle screens come from a local office with client details blurred or replaced. Bob turns them into graphics with one highlight box and a number badge, cropped for phones.
- Every storyboard block gets a graphic idea (dashed line in the storyboard).

## 7. Open decisions

- Final course titles for 2–6 (Course 1 = "Lifecycle of an Invoice").
- Narrator for the Course 1 video (voice only): Erin doesn't want to; ask her who should. The video is built last, after the Billtrust and Receipts courses, and the script goes to the SMEs first.
- Power BI report list (Sonal, Jesse Fitzgerald, DACs).
- Commercial content scope (Jennifer Serrano, D9 COMM Admin Overview).

## 8. Schedule
- Tue–Wed, Dec 8–9: Erin and Bryan send screenshots (clean + marked up), exact timing, and Canada/UK notes.
- Fri, Dec 11 (EOD): first pass of all Course 1 content in Rise (except the video). Send the video script, then the Rise link. (Bob off Thu, Dec 10.)
- Wed, Dec 16: SME review meeting (time may shift for Bob's Home Office Services office hours with Nikki Ford). Bob off Dec 17; Erin off Dec 18; Erin out Dec 25 – Jan 1.
- Module 2 (Billtrust): Bob sends a text outline in Teams, with the US/Canada/UK differences flagged.
- Commercial: Jennifer added a second SME; they have existing presentations for local admins.
