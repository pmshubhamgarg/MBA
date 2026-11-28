---
sidebar_position: 4
title: "Session 3: Colorscope — Costing Jobs, Exposing Rework and Choosing Better Actions"
---

# Session 3: Colorscope — Costing Jobs, Exposing Rework and Choosing Better Actions

*A job brings in 50,000 and still loses money. The answer is not automatically “drop the customer”: first discover where the job spends its time and what those hours represent.*

## ⚡ TL;DR — The 5-Minute Version

:::tip[The whole session in one line]
Job 605 brings in **50,000** but costs **52,551** → loses **2,551**. Its rework alone costs **4,740**. Across the firm, rework and idle capacity add up to far more than the **15,200** profit. Cost numbers **show where to look** — they don't make the decision for you.
:::

### 1. The two-stage allocation map

```mermaid
flowchart LR
  W["Wages + depreciation<br/>already traced"] --> P["5 workstation pools<br/>total 212,000"]
  R["Rent 30,000<br/>÷ 15,000 sq ft = 2 per sq ft"] --> P
  R --> IS["Idle space 13,000<br/>kept separate"]
  O["Other expenses 20,000<br/>÷ 2,440 hrs ≈ 8.20 per hr"] --> P
  P --> RT["Rate per labour hour<br/>for each workstation"]
  RT --> J["Job cost =<br/>materials + Σ rate × job hours"]
```

- **Rent by floor space** — that's what rent actually pays for.
- **Other expenses by labour hours** — labour-intensive firm, and the data already exists.

### 2. Each workstation has its own rate — don't use one average

```mermaid
xychart-beta
  title "Cost per labour hour by workstation"
  x-axis ["Job prep", "Scanning", "Assembly", "Output", "Quality control"]
  y-axis "Cost per hour" 0 --> 160
  bar [73.82, 100.38, 72.25, 148.20, 86.32]
```

A job heavy on Output costs more than one with the same hours in Assembly.

### 3. Job 605 in one line

**50,000 revenue − 13,000 materials − 39,551 workstation cost = −2,551 loss**

| Rework inside that cost | Amount |
|---|---:|
| Customer-requested changes | 2,841 |
| Colorscope's own errors | 1,898 |
| **Total rework** | **4,740** (bigger than the loss!) |

⚠️ Rework is a **breakdown** of the 52,551, not an extra charge.
⚠️ "Without rework it earns 2,188" is a **diagnosis**, not guaranteed cash saved — much of the cost is fixed.

### 4. Hidden costs vs the firm's profit

```mermaid
xychart-beta
  title "What the 15,200 profit was hiding"
  x-axis ["Customer rework", "In-house rework", "Idle labour", "Idle space", "Firm profit"]
  y-axis "Amount" 0 --> 25000
  bar [17453, 10000, 21840, 13000, 15200]
```

7 jobs make money, 5 lose. Idle labour = 249 hrs ≈ **10%** — partly normal in off-peak June, so not all waste.

### 5. What Andrew Cha should do

```mermaid
flowchart LR
  D["Diagnosis"] --> C["Customer changes<br/>→ understand why, talk first,<br/>set included revisions, charge beyond"]
  D --> E["Internal errors<br/>→ move quality checks earlier"]
  D --> I["Hourly pay rewards rework<br/>→ explain, train, reward quality"]
  D --> S["Idle time<br/>→ training, win new customers"]
  D --> T["Tech disruption<br/>→ invest and upgrade"]
```

🍽️ **Dinner-bill lesson:** splitting equally is easy but ignores who ate what — allocation rules affect people's behaviour.

**Memory hook:** *Map → Rate → Job → Ask why.*

*Full notes start below.* ↓

---

:::info[Priority Map — What to Focus On]
**Must Know:** Two-stage allocation; rent by floor space; other costs by labour hours; departmental rates applied to job hours; job 605's loss and rework calculation; separate identification of idle space and idle labour.

**Important:** Cost information as **attention-directing**, not an automatic strategy; distinguishing customer changes from internal errors; earlier quality checks; pricing dialogue and incentives; allocated cost versus immediately avoidable expenditure.

**Context:** The dinner-bill illustration, the participant's onsite-laptop example, software problem-report metrics, shared functions and limits on collecting more detailed data.

Priorities are revision aids, not examination predictions.
:::

## The Opening Scene: From a Cost Map to a Job's Profit

[Session 2](session-02.md) established the business problem and collected the inputs.

Now the class follows the map:

**Resources → activities/workstations → jobs.**

The cost object is a **job**, not the whole business and not an individual machine.

The five workstation pools are:

1. Job preparation.
2. Scanning.
3. Assembly.
4. Output.
5. Quality control.

Materials are traced to jobs separately. The remaining **225,000** must be accounted for through the workstation system and the separately identified idle space.

---

## Part 1: Stage One — Put Resource Costs into Workstation Pools

Wages of **125,000** and depreciation are already traced to workstations in the case.

The instructor explains why depreciation can be traced here: the workstations have their own machines.

That would be less straightforward if the same machine served several cost objects without separate usage information.

The two pools still requiring discussion are:

- **Rent: 30,000.**
- **Other expenses: 20,000.**

### Rent: why floor space rather than labour hours?

The class suggests labour hours, floor space and equal division.

Floor space is preferred because it has the clearest connection to renting the premises.

Equal division remains an easy fallback, but the instructor asks why the firm should ignore useful information it already possesses.

:::danger[Must Know — Rent Allocation]
**Rent rate = Total rent / Total rented floor space.**

**30,000 / 15,000 square feet = 2 per square foot.**

The denominator includes the rented space lying idle. That keeps the idle-space cost visible instead of loading it onto the operating workstations.
:::

| Space use | Square feet | Rent at 2 per square foot |
|---|---:|---:|
| Job preparation | 1,000 | 2,000 |
| Scanning | 1,000 | 2,000 |
| Assembly | 4,000 | 8,000 |
| Output | 2,000 | 4,000 |
| Quality control | 500 | 1,000 |
| **Idle space** | **6,500** | **13,000** |
| **Total** | **15,000** | **30,000** |

**Check:** Active-workstation rent of 17,000 plus idle-space rent of 13,000 reconciles to the full 30,000.

### Other expenses: a reasonable proxy, not perfect knowledge

The “other” pool may contain utilities, cleaning, maintenance and similar expenses. The case does not provide a fully disaggregated breakdown.

The class considers equal division, labour dollars and labour hours.

It adopts **labour hours** because the business is labour-intensive and the data are already available through payroll and job records.

**Other-expense rate = 20,000 / 2,440 labour hours ≈ 8.1967 per labour hour.**

The spoken discussion briefly offers inconsistent rounded values. The division above resolves the arithmetic without changing the method.

**Important:** This is a practical proxy for the pooled expenses, not a claim that every component varies causally and proportionately with labour hours.

---

## Part 2: Stage Two — Turn Each Workstation Pool into a Rate

Once wages, depreciation, allocated rent and allocated other expenses are pooled at a workstation:

**Workstation rate = Workstation cost pool / Workstation labour hours.**

Then:

**Cost allocated to a job = Workstation rate × job hours at that workstation.**

The class uses the following rounded rates:

| Workstation | Available labour hours | Rounded cost per labour hour |
|---|---:|---:|
| Job preparation | 160 | 73.82 |
| Scanning | 640 | 100.38 |
| Assembly | 1,280 | 72.25 |
| Output | 200 | 148.20 |
| Quality control | 160 | 86.32 |
| **Total hours** | **2,440** | — |

The active-workstation pools together account for **212,000**. The remaining **13,000** is the separately identified idle-space rent:

**212,000 + 13,000 = 225,000.**

### Why five rates instead of one average rate?

The workstations have different resource costs per hour.

A job using much more scanning or output time may have a different cost from another job with the same total hours concentrated elsewhere.

**Exam takeaway:** “Total hours × one average rate” discards the job's pattern of workstation usage.

### Two different idle concepts

- **Idle floor space** is kept outside the active-workstation pools.
- **Idle labour hours** remain identifiable within the available-hours data and are valued separately later.

Do not confuse the 212,000 workstation total with the cost of completed jobs alone.

*Rounding note: the displayed rates are the rounded rates used in the lecture. Multiplying them back by all available hours can differ slightly from the unrounded pool totals.*

---

## Part 3: Worked Job Cost — Why Job 605 Loses Money

The job earns **50,000** and uses materials costing **13,000**.

Its recorded workstation hours already include rework.

| Workstation | Job hours | Rounded rate | Allocated cost |
|---|---:|---:|---:|
| Job preparation | 15 | 73.82 | 1,107.30 |
| Scanning | 130 | 100.38 | 13,049.40 |
| Assembly | 250 | 72.25 | 18,062.50 |
| Output | 32 | 148.20 | 4,742.40 |
| Quality control | 30 | 86.32 | 2,589.60 |
| **Total workstation cost** | **457** | — | **39,551.20** |

**Total job cost = 13,000 + 39,551.20 = 52,551.20.**

**Job profit = 50,000 − 52,551.20 = −2,551.20.**

:::danger[Must Know — Revenue Is Not Profit]
Job 605 generates substantial revenue but has an **allocated loss of about 2,551**.

The diagnostic question becomes: **what is consuming its resources, and what can be changed?**
:::

The instructor reports that, across the 12 completed jobs, **seven make money and five lose money** under the costing approach.

This is job-level information that the overall firm profit of 15,200 conceals.

---

## Part 4: Rework Explains a Large Part of the Loss

The class separates two causes:

- **Customer-initiated rework:** changes requested by the customer.
- **In-house-error rework:** correction of errors originating inside Colorscope.

The same department rates apply to the separately recorded rework hours.

### Job 605: a reproducible calculation

| Workstation | Customer-change hours | Customer-change cost | Internal-error hours | Internal-error cost |
|---|---:|---:|---:|---:|
| Job preparation | 2 | 147.64 | 1 | 73.82 |
| Scanning | 5 | 501.90 | 3 | 301.14 |
| Assembly | 10 | 722.50 | 4 | 289.00 |
| Output | 2 | 296.40 | 1 | 148.20 |
| Quality control | 2 | 172.64 | 1 | 86.32 |
| Workstation subtotal | 21 | 1,841.08 | 10 | 898.48 |
| Rework materials | — | 1,000.00 | — | 1,000.00 |
| **Total rework cost** | — | **2,841.08** | — | **1,898.48** |

**Combined rework cost = 2,841.08 + 1,898.48 = 4,739.56.**

The rework cost is greater than the job's loss.

**Illustrative profit excluding those rework costs = −2,551.20 + 4,739.56 = 2,188.36.**

### Do not add rework twice

The 52,551.20 total job cost already includes rework labour and materials.

The table above is a **breakdown of that existing cost**, not an extra charge to add to it.

### What the “without rework” result does and does not mean

It shows why rework is worth investigating.

It does not prove that eliminating it would immediately release 4,739.56 of cash. Some assigned costs are fixed or capacity-related, and actual savings depend on whether expenditure can be avoided or released capacity can be used productively.

**Exam takeaway:** Separate an allocated-cost diagnosis from a claim about incremental cash savings.

---

## Part 5: Four Numbers That Deserve Management Attention

The class moves from one job to the whole firm.

| Attention area | Approximate cost identified |
|---|---:|
| Customer-initiated rework | 17,453 |
| In-house-error rework | About 10,000 |
| Idle labour capacity | 21,840 |
| Idle floor space | 13,000 |

These are meaningful alongside the firm's reported **15,200** profit.

*Source caution: the aggregate in-house rework calculation is not fully intelligible in the transcript. The lecture's approximate 10,000 is retained; an exact exhibit-level total is not reconstructed from garbled speech.*

### Customer-initiated rework: check the aggregate

The class gives customer-rework materials of 8,300 and workstation hours of **4, 35, 41, 12 and 7**, respectively.

Using the displayed rates:

**8,300 + (4 × 73.82) + (35 × 100.38) + (41 × 72.25) + (12 × 148.20) + (7 × 86.32) = 17,453.47.**

This supports the lecture's rounded 17,453.

### Idle labour: check the cost

Idle hours are **43, 28, 128, 37 and 13**, respectively.

They sum to **249 hours**:

**249 / 2,440 × 100 ≈ 10.20% of available labour hours.**

Applying the same departmental rates gives:

**(43 × 73.82) + (28 × 100.38) + (128 × 72.25) + (37 × 148.20) + (13 × 86.32) = 21,838.46.**

This is approximately 21,840, as reported in class; the small difference reflects the use of the displayed rounded rates.

### Is 10% idle time automatically bad?

No. The class discusses June as an off-peak period for this business and recognises that some spare capacity is normal.

The number directs attention to capacity use; it does not establish that every idle hour should be eliminated.

Similarly, the 13,000 idle-space rent is not automatically recoverable without changes to the premises arrangement.

---

## Part 6: Turn the Diagnosis into Context-Sensitive Actions

The instructor repeatedly pushes the class beyond “reduce rework” and “cut cost”.

### 1. Understand customer rework before restricting it

Pre-press output becomes the basis for final printing. Wrong colours, product information or prices can have consequences beyond Colorscope's own bill.

Some revisions are essential to delivering a correct result.

The first questions are therefore:

- Which customers and jobs request changes?
- Why do they request them?
- Are requirements unclear, or do preferences change after seeing the output?
- How often do changes occur, and at what stage?

### 2. Start with dialogue, then consider differentiated pricing

Cha's customer relationships are a central asset.

The instructor cautions against jumping straight to “no more rework”.

Options discussed include explaining the cost of repeated changes, defining included revision scope, charging for changes beyond an agreed point, and distinguishing prices for jobs with different revision requirements.

**Important:** Customer-requested scope changes and correction of the firm's own errors require different treatment.

### 3. Catch internal errors earlier

Many errors arise around assembly but are discovered at the later quality-control stage.

The class considers moving checks earlier—for example, after scanning or assembly—so errors do not travel through the full process before being discovered.

This is **workflow redesign**, not merely asking people to be more careful.

### 4. Rethink incentives without damaging the team

Hourly pay can create an awkward association: more rework means more paid hours.

Students propose penalties, reduced payment for rework, project-based pay and fixed pay with quality incentives.

The instructor's preferred starting point is softer:

- Explain the firm's rework costs to employees.
- Investigate errors and provide training.
- Consider positive rewards for better quality.
- Review the salary structure where appropriate.

These are alternatives discussed, not a confirmed policy implemented at Colorscope. Do not present punitive withholding of pay as the lecture's recommendation.

### 5. Use slack constructively

Suggestions include employee training, supporting busy workstations, acquiring new customers and taking suitable additional work.

The instructor specifically encourages using some available time for **customer acquisition**, given the firm's loss of business.

### 6. Revisit technology and investment

Cost cutting alone cannot answer a technology-driven competitive problem.

The class returns to the possibility of upgrading equipment and spending now to improve future capability or cost.

**Exam takeaway:** Link the recommendation to the original business challenge, not just the easiest expense line to reduce.

---

## Part 7: The Dinner Bill Explains the Human Side

The instructor uses a scene from *Friends* in which people with very different orders and budgets disagree about splitting a restaurant bill equally.

The lesson is not the dialogue. It is the allocation problem:

- An equal split is easy.
- It may ignore differences in consumption.
- People with different resources or interests may resist it.
- Deciding who can “afford” more is different from deciding who consumed more.

The same tension appears when common costs affect managers' reported profits and incentives.

**Must Know:** Allocation has behavioural consequences. Being able to calculate a rule is not the same as being able to justify it.

---

## Q&A Gems: More Detail Is Not Always Better

**Shared functions:** HR, administration and other shared resources may need allocation across programmes, projects or departments. The same framework can extend through more layers, but the drivers and data requirements must be reconsidered.

**A costly administrative workaround:** A participant describes staff returning offshore laptops before moving onsite, then losing productive time while requesting new hardware and software. The example shows how internal accounting arrangements can create operational inefficiency. It is a participant's account, not a universal policy.

**Software quality metrics:** Another participant describes problem reports per person-month and a target of identifying 90% of reports within ten days of a build reaching testing. The instructor uses this as an example of context-specific measurement and corrective action, not a general benchmark for all firms.

**Confidentiality and audit:** Internal pricing and costing detail may be confidential. That does not mean the underlying transactions are exempt from audit. The instructor distinguishes internal managerial analysis from transfer-pricing questions and leaves broader legal questions open.

**Cost-benefit of data:** More precise marker usage or nearly identical project usage may add little decision value. If a sophisticated method does not materially change the conclusion, a simpler allocation may be appropriate.

The historical follow-up about Colorscope is anecdotal and includes uncertain dates. The central takeaway does not depend on that chronology.

**The main lesson:** Cost numbers direct attention and support discussion. They do not, by themselves, choose the strategy.

---

## Recap and Revision Checklist

- [ ] Draw the two-stage resources → workstations → jobs map.
- [ ] Reproduce rent at 2 per square foot and identify 13,000 idle-space rent.
- [ ] Calculate other expenses at approximately 8.1967 per labour hour.
- [ ] Explain why department rates differ and why job hours matter.
- [ ] Reproduce job 605's cost of 52,551.20 and loss of 2,551.20.
- [ ] Calculate its rework cost of 4,739.56 without double-counting.
- [ ] Distinguish allocated savings potential from immediately avoidable cash cost.
- [ ] Calculate 249 idle hours, approximately 10.20%, and their allocated cost.
- [ ] Separate customer changes from internal mistakes.
- [ ] Recommend earlier quality checks, dialogue, suitable incentives and productive slack use.
- [ ] Include technology and strategy, not just expense reduction.
- [ ] Explain why people may object to an apparently simple allocation.

## Short Practice Q&A

*Original practice prompts based on the session.*

**1. Why keep idle-space rent separate?**  
It reveals unused premises cost instead of hiding it inside active-workstation or job costs.

**2. Why does job 605 lose money despite revenue of 50,000?**  
Its materials and allocated workstation costs total 52,551.20, exceeding revenue by 2,551.20.

**3. Would it be profitable without its recorded rework costs?**  
The illustrative allocated result becomes a profit of 2,188.36. Actual improvement depends on avoidable expenditure and productive use of released capacity.

**4. What should Cha do before charging for every revision?**  
Understand causes, distinguish scope changes from internal errors, explain costs and protect valuable customer relationships through a clear dialogue.

**5. Why move quality checks earlier?**  
Earlier detection can prevent an error from consuming later-stage time and requiring a larger repeat of the workflow.

**6. What is wrong with “eliminate all idle capacity”?**  
Some slack is normal, especially off peak. Management should examine timing, capacity needs and productive alternative uses rather than assume all spare capacity is waste.

**Previous:** [Session 2](session-02.md) · **Next:** [Session 4](session-04.md) · [Subject overview](index.md)
