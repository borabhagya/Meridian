# MERIDIAN
Sponsorship-growth operating dashboard for CampusFest 2025 (RISA Growth APM, Challenge B). Author: Bhagyashree Bora.

## 1. Read this first: data provenance
The supplied sponsor workbook reached me as its **Read-me tab only** (`Sponsor_Dataset_xlsx_-_Read_me.csv`); no record tables (brands, contacts, outreach, opportunities, payments) were included. I therefore built on a **simulated dataset** (21 opportunities plus one deliberate duplicate row, 5 campaigns, 3 tasks, 3 experiments). Everything simulated is labeled `sim` in the data and called out in the app's *Data & Assumptions* screen. Rules taken from the Read-me and implemented: stable-ID deduplication, planned vs completed interactions, Signed is not cash, one brand can have many opportunities, all dates Asia/Kolkata, post-event records must not leak into the pre-event objective. When the real tables are available, replace `opps` in the seed and everything recomputes.

## 2. Verified facts vs assumptions
- **From the assignment/Read-me:** event 12-13 Apr 2025; records 15 Jan-20 Apr 2025; objective = sponsorship cash collected before the festival; five required deliverable areas.
- **General knowledge (not sourced from the dataset):** Bengaluru is a major tech/startup/consumer-brand hub. No market statistics are claimed.
- **Assumptions:** every deal value, probability, date, owner, budget, planned campaign incremental, experiment observation. Cutoff = end of 11 Apr 2025 (day before the festival). Default as-of date = 10 Mar 2025 (editable).

## 3. Calculations
**Signal** (expected pre-event cash per opportunity):
`Signal = Outstanding x min(rep probability, stage ceiling) x CashByCutoff x Freshness`
- Outstanding = deal value minus all recorded payments. CashByCutoff = 1 if expected cash date <= 11 Apr, else 0. On Hold gets a further x0.5; Lost and fully paid = 0.
- Stage ceilings (cap on rep optimism): Prospect 10%, Contacted 15%, Conversation 25%, Qualified 40%, Proposal 55%, Negotiation 70%, Signed 95%.
- Freshness by days since last meaningful interaction: <=7 d 1.0, <=14 d 0.85, <=30 d 0.7, older 0.5.

**Headline numbers (default data):** actual Rs 5,40,000; signed unpaid Rs 12,90,000; forecast additional cash Rs 27,28,750; base = Rs 32,68,750; target Rs 40,00,000 (gap Rs 7,31,250 beyond base); stretch = base + Rs 9,00,000 assumed campaign incrementals = Rs 41,68,750.
Worked example: Nimbus Cloud = Rs 12,00,000 x min(55%, 70%) x 1 x 1.0 = Rs 6,60,000. Quanta AI (Rs 9,00,000) = 0 because cash is expected 12 Apr.

**Funnel (opportunities that reached stage):** Prospect 21, Contacted 20, Conversation 18, Qualified 16, Proposal 11, Negotiation 7, Signed 5, Fully paid 1.

## 4. Prioritisation framework
Campaign score = expected cash of linked opportunities / (budget + effort days x Rs 2,000). Ranking: Cash Collection Sprint 47.4, Warm Introductions 28.9, Category Exclusivity 10.0, Local Brand Partnerships 6.8, Reactivation 2.6. The Sprint overlaps the others (it works on deals they sign), so contributions are not additive.
Decision rule: **Scale** if cash per Rs spent >= 8x and >= 3 qualified; **Stop** if < 2x after half the budget is spent; **Modify** if < 5x; else **Continue**. Experiments: observed >= success threshold = Scale; <= failure = Stop; between = Modify. The rule gives a recommendation; the owner's decision is stored separately.

## 5. What the product does
Five sections follow the sponsorship workflow:
- **Overview:** target, remaining to target, qualified-to-signed conversion; revenue split by certainty (confirmed, committed unpaid, weighted forecast, unweighted pipeline); "Do next" priorities with the reason for each; large deals needing attention; upcoming follow-ups.
- **Sponsors:** ranked by expected pre-event revenue, with strategic fit (an assumed, editable rating that does not enter the revenue maths) and a plain-language reason why each sponsor is or is not worth pursuing. Add, edit, search, filter, record payments, view history.
- **Outreach:** who to contact, days since last completed interaction, next action, owner, blocker; follow-up tasks (create, edit, complete) linked to sponsors or campaigns.
- **Pipeline:** stage totals; change a stage inline. Signed never creates cash; "Cash Collected" is blocked until payments cover the deal.
- **Insights:** forecast ladder and conversion by stage; Campaigns (five ranked hypotheses, budgets, thresholds, decision rule vs owner decision); Experiments (thresholds and Scale/Modify/Stop result).
- **Data and assumptions:** supplied vs simulated, formulas, rules, reset.

**Assistant (honest scope):** a built-in, rule-based analysis engine over this dashboard's data only. It has no internet access, no outside data, no external integrations and is not a connected AI. It answers: weekly priorities, cash forecast, signed-unpaid deals, deals that cannot pay before the cutoff, campaign ranking, funnel bottlenecks, open follow-ups, target what-ifs, recent changes and any sponsor by name. It declines anything else (e.g. a sponsor's CEO, market research, conversion trends over time) and says why. Task creation is two-step: it proposes, you confirm, then tasks are saved.

## 6. Demo workflow
1. Overview: read "Do next" (e.g. Nimbus Cloud, with the reason and arithmetic).
2. Sponsors: open Nimbus Cloud, review its details, change the stage or probability, set the next action, save.
3. Overview/Insights: expected revenue changes; confirmed revenue does not.
4. Record a payment in the sponsor dialog: only now do confirmed revenue and outstanding change.
5. Assistant: "What should I prioritise this week?" then "Create follow-up tasks for the top three opportunities." then confirm; tasks appear in Outreach.
6. Ask "Who is the CEO of PixelPay?" to see an honest refusal.

## 7. Testing performed
Headless logic tests on the shipped code: duplicates removed (1); moving DataLoom to Signed leaves collected cash unchanged; lowering probability reduces forecast (27.29L to 25.34L); pushing a cash date past 11 Apr removes it from the forecast; a payment dated after cutoff is stored but excluded (Rs 6.5L post-event stays out of actual); a payment before cutoff raises actual; changing the target changes the gap; Assistant output verified against app numbers; task proposal creates nothing until confirmed. Main journey re-tested after the redesign: moving Lumio Drinks to Negotiation at 80% raised forecast (27.29L to 28.04L) with confirmed cash unchanged; Signed raised committed (12.90L to 17.90L) but not confirmed; Cash Collected was refused without payment; a Rs 5L payment raised confirmed revenue (5.40L to 10.40L). All views rendered without errors. Not run: a full browser E2E pass or a real-user session on the published link.

## 8. Tools and setup
HTML/CSS/vanilla JavaScript in one file, no build step. Published as a Claude artifact. Python (ReportLab) generated the PDF. To run locally, open `meridian.html` in a browser. Reviewer reset: *Data & Assumptions > Reset demo data*.

## 9. Known limitations
- Data is simulated; real tables were not supplied.
- Persistence is browser `localStorage`: survives refresh, but is per-browser, not a shared database (no Supabase).
- Probabilities are judgement inputs, not fitted to history; campaign incrementals and experiment results are assumptions.
- No dated stage history, so no trend analysis.
- The assistant is rule-based: it covers the listed question types and declines others. It is not a language model.
- Slides use default-data figures; edits in the app will diverge from them.

## 10. Interview summary
Meridian treats sponsorship as a cash problem, not a pipeline-size problem. One transparent formula (Signal) separates big, likely, urgent and collectible deals, so a Rs 9L deal that pays after the event ranks last. Five campaigns are ranked by cash per rupee, with explicit scale/modify/stop rules, and the Analyst turns the same data into confirmed tasks.
