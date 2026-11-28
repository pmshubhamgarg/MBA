---
sidebar_position: 8
title: "Session 7: Special Orders, Floor Prices and the Goa Ice Cream Parlour"
---

# Session 7: Special Orders, Floor Prices and the Goa Ice Cream Parlour

*A one-time bulk order arrives for 25,000 pens. Then a 50 g ice cream cone, the cheapest item in the shop, is declared a loser by one set of numbers and the best earner by another. Both questions are really the same: what is the minimum we must recover, and what are we giving up if we walk away?*

## ⚡ TL;DR — The 5-Minute Version

:::tip[The whole session in one line]
**Special order:** price it from **incremental** cost only (floor **₹5.14**) — never charge fixed cost that's already covered. **Ice cream parlour:** two costing methods give **opposite** verdicts on the 50 g cone; the contribution view says **keep it**.
:::

### Part A — XYZ Pens: the one-time order of 25,000 pens

```mermaid
flowchart LR
  V["Normal variable cost<br/>₹4.98"] --> N["− commission and transport ₹0.48<br/>+ special packaging ₹0.12<br/>= ₹4.62"]
  X["Must also recover<br/>campaign ₹12,000<br/>+ base-case loss ₹1,000<br/>= ₹13,000 ÷ 25,000 = ₹0.52"] --> F
  N --> F["🟥 Floor price<br/>₹4.62 + ₹0.52 = ₹5.14"]
  F --> Q["Quote ≈ ₹5.40<br/>floor + 5%"]
```

- The existing **₹152,000 fixed cost is NOT added** — the base 50,000 pens already carry it. Adding it = double counting.
- **Floor ≠ quote.** Before quoting, check competitors' prices, whether existing customers will demand the same price, how to differentiate, and long-term effects.
- **Scenario 2 recap:** at 60,000 pens and a 5% profit target, only **₹5,200** of extra fixed spend is affordable.

### Part B — The Goa ice cream parlour 🍦

Frank sells 50 g to 1 kg packs. He feels broke; his accountant friend Banerjee says he's profitable — Frank just takes cash without recording it.

| | Frank (by weight) | Banerjee (ABC) |
|---|---|---|
| Cashier salary | by kg | by **number of orders** |
| Counter-boy salary | by kg | by **pieces sold** |
| Rent, electricity | by kg | by kg |
| 50 g cone full cost | ₹0.708 | ₹0.805 |
| 50 g price (cost + 10%, rounded) | ₹0.80 | ₹0.90 |
| **Verdict on 50 g** | Best earner | Loss-maker |

**Why ABC hits the 50 g cone so hard:** it's a small share of the ice cream but a big share of the work.

```mermaid
xychart-beta
  title "50 g cone's share of April activity (%)"
  x-axis ["Share of kg sold", "Share of pieces", "Share of orders (over 50%)"]
  y-axis "Percent" 0 --> 60
  bar [11.7, 42.6, 50]
```

### Should Frank drop the 50 g cone? No.

```mermaid
flowchart LR
  D{"Drop the<br/>50 g cone?"} --> S["Save variable cost<br/>₹0.705 per cone"]
  D --> L["Lose revenue<br/>₹0.80 per cone"]
  D --> K["Fixed costs<br/>stay the same"]
  S --> R["Net: lose ₹0.095 per cone<br/>≈ ₹445 a month ❌"]
  L --> R
```

Plus it's the **crowd-puller**: kids come for cones, parents buy family packs.

**April reconciliation:** total contribution ₹2,926 − fixed cost ₹1,980 = **₹946 profit before tax** (₹568 after tax).

### Key rules

- **Compare sizes per kg**, not per unit (1 kg = 20 cones of 50 g).
- **Short run floor = variable cost.** **Long run** = recover full cost.
- A product with positive contribution helps pay fixed cost — think hard before dropping it.
- Costing method matters most for **small, cheap packs**.

**Memory hook:** *Floor is variable cost plus the extras; contribution decides whether to drop.*

*Full notes start below.* ↓

---

:::info[Priority Map — What to Focus On]
**Must Know:** Scenario 2 (target profit gives an affordable extra fixed cost of ₹5,200); Scenario 3 (special order of 25,000 pens, incremental variable cost ₹4.62, floor price ₹5.14); why fixed cost is left out of the special-order floor; Frank's weight-based costing versus Banerjee's activity-based costing; the 50 g cone dropped at full cost but positive at contribution (₹0.095 per cone); contribution per kg for like-for-like comparison.

**Important:** Qualitative checks before quoting a special order (competitors, existing customers, differentiation); long-term versus short-term pricing; why the 50 g cone is a crowd-puller; actual versus projected volumes; why costing choice matters more for small packs.

**Context:** Price-war and market-share discussion; the three questions Frank wants answered; the quiz that followed the lecture; Scenario 4 (left as a practice question).
:::

:::note[Source Scope and Numerical Caveats]
The transcript is an auto-generated recording and many numbers are garbled. These notes recompute everything from stated inputs. Where a figure could not be recovered, it is **marked as unclear rather than guessed**. Specific points:

- The lecture's "₹5.4" quote is `₹5.14 × 1.05 = ₹5.397`; the intermediate steps were garbled.
- The ice cream parlour's variable costs for the 100 g to 1 kg sizes, the exact selling prices of those sizes, the counter-boy salary and the fifth order-count figure were not legible. They are not reconstructed.
- Where an inference is used (for example, ₹462 being Frank's own salary line), it is **checked against another figure in the lecture** and labelled as derived.
- Small amounts are called "paise" in the notes (100 paise = ₹1). The transcript writes "pes".
:::

---

## Part 1: Where We Left Off — A Quick Recap of XYZ Pens

The lecture opens by recapping the cost-volume-profit (CVP) work on XYZ Pens from [Session 6](session-06.md).

Three ideas were stressed:

1. **Variable cost per unit** and **total fixed cost** are the informative numbers. Total fixed cost per unit is not.
2. **Contribution** covers fixed costs first. If a target profit exists, whatever remains goes towards that target.
3. The two earlier scenarios were *what-if* views, not recommendations.

| Scenario | What it showed |
|---|---|
| 1A: cut price to ₹7, sell 75,000 | Moves from loss to profit, but contribution per unit falls and break-even is high, so upside is limited. Be careful about cutting price further. |
| 1B: raise price, higher advertising and commission | Looks good when volumes rise, but a 10% volume drop produces a large loss because fixed cost is large. The firm is highly leveraged. |

The 1B lesson was framed as a **fixed-cost hazard**. Fixed cost has to be paid whether volume falls by 5% or 10%. One alternative the class discussed is paying more sales commission instead of committing to large advertising, because commission is only incurred if the sale happens.

---

## Part 2: Scenario 2 — Start from the Promoter's Target Profit

The promoter's request is simpler than Scenarios 1A and 1B:

- Keep price stable at **₹8** (pens are a commodity; jumping to ₹10 is not easy).
- Sell **60,000 units**.
- Keep **5% of sales revenue** as profit.
- Whatever is left may be spent on extra advertising.

### The calculation, step by step

| Item | Calculation | Amount |
|---|---|---:|
| Sales | 60,000 × ₹8 | ₹480,000 |
| Target profit | 5% × ₹480,000 | ₹24,000 |
| Variable cost | 60,000 × ₹4.98 (same as base case) | ₹298,800 |
| **Contribution** | ₹480,000 − ₹298,800 | **₹181,200** |
| Contribution available for fixed cost | ₹181,200 − ₹24,000 | ₹157,200 |
| Existing fixed cost | Base case | ₹152,000 |
| **Extra fixed cost that can be afforded** | ₹157,200 − ₹152,000 | **₹5,200** |

At 60,000 pens and a 5% profit target, only **₹5,200 of additional fixed cost** (for example, extra advertising) can be incurred.

A student asked why the PDF said 5% while a displayed figure looked like 0.40. The professor clarified that the target is 5% of ₹480,000, which is ₹24,000.

:::tip[Method]
Work backwards: **contribution − target profit − existing fixed cost = room for additional fixed spending**. This reverses the usual direction (spend first, hope for profit).
:::

*Consistency note: this agrees with the Session 6 continuation, in which the total advertising budget was ₹35,200, that is ₹5,200 above the base ₹30,000.*

The lecture treats ₹5,200 as the *affordable* level if 60,000 units are actually sold. It does not show that a small advertising increase will produce the extra 10,000 units.

---

## Part 3: A Side Discussion — Price Wars and the Floor

A student asked whether Scenario 1A, where the price falls to ₹7 and the firm is still profitable, resembles dumping or a price war.

The professor welcomed the real-world link. Classmates offered these views:

- **Market share and subscribers:** firms may cut prices to gain share or acquire customers (for example, subscription businesses).
- **Scale and suppliers:** higher production volume may let a firm bargain with suppliers and reduce unit cost.
- **Funding:** one student argued that the floor depends on how much cash a firm can afford to burn. Another noted that some firms accept losses for a period (for instance, "bleed for seven months") and then raise prices.
- **Predatory outcome:** the aim may be a price so low that others cannot match it and must leave the market.

The professor's main push was an **internal** question rather than an external one:

> If we are in a price war, is there a floor we have in mind? Why stop at ₹7? Why not ₹6 or ₹5?

Break-even was the first answer offered. The professor asked students to think beyond it: **which cost** should the floor cover, full cost or something smaller? That question is answered by Scenario 3 and again, more fully, in the ice cream parlour case. The topic of short-term versus long-term pricing is flagged as continuing in later classes.

---

## Part 4: Scenario 3 — A One-Time Special Order of 25,000 Pens

### Setting up the situation

Capacity is **75,000 pens a year**. The base case sells **50,000**, leaving **25,000** idle. A bulk order arrives for exactly that spare 25,000, at a negotiated price. The professor suggests imagining it as a one-time government or institutional order.

This mirrors the earlier Colorscope idea of using idle capacity for new customers, now with a special order.

### Split the scenario into two parts

| Part | What it contains |
|---|---|
| **3A: base case** | The existing 50,000 pens at ₹8. Nothing changes. It already carries all of the ₹152,000 fixed cost and produces the **₹1,000 loss**. |
| **3B: the special order** | Only the incremental effects of the extra 25,000 pens. |

The professor deliberately separated the two so that the 25,000-pen order can be priced on its own, using incremental reasoning.

### What changes for the special order

Compared with the base-case variable cost of ₹4.98:

- **No sales commission** (the customer collects directly).
- **No transportation cost.**
- **Special packaging** is needed: **₹0.12 per pen**.

The lecture states that commission and transportation together save **₹0.48 per pen**. With commission at 5% of ₹8, that is ₹0.40, so the implied transportation saving is **₹0.08** (derived; the transcript does not state it separately).

`Variable cost per pen = ₹4.98 − ₹0.48 + ₹0.12 = ₹4.62`.

`Total variable cost = 25,000 × ₹4.62 = ₹115,500`.

### What must be recovered

- **₹12,000** for a special campaign (for example, an awareness campaign linked to the school or education order). This is an additional fixed cost caused by this order.
- **₹1,000** to remove the base-case loss, so that the whole business at least breaks even.

Total to recover **beyond variable cost = ₹13,000**.

Existing fixed cost of ₹152,000 is **not** added again. It is already counted in Scenario 3A. Placing it on the special order too would double-count it. One student checked this and the professor confirmed: *all fixed costs have been allocated to the earlier order; everything here is incremental*.

### Solve for the floor price

Let `P` be the price per pen.

`(P − ₹4.62) × 25,000 = ₹12,000 + ₹1,000 = ₹13,000`.

`P − ₹4.62 = ₹13,000 ÷ 25,000 = ₹0.52`.

`P = ₹4.62 + ₹0.52 = ₹5.14`.

**Check:** revenue `25,000 × ₹5.14 = ₹128,500`. Less variable cost ₹115,500 gives ₹13,000. Less campaign ₹12,000 gives ₹1,000, which exactly offsets the base-case loss. Overall profit is zero.

So ₹5.14 is the **minimum (floor) price** for this order under these assumptions. Below it, the firm remains in loss overall.

---

## Part 5: What Price Should We Actually Quote?

The floor is not the quote. Students suggested:

- A price **above ₹5.14**, because ₹5.14 only breaks even.
- A **5% mark-up** on the floor: `₹5.14 × 1.05 = ₹5.397` (the lecture's "about ₹5.4").
- A reason for 5%: it had been treated earlier as an acceptable profit level.

### Profit if quoted at ₹5.397 (recomputed)

| Item | Calculation | Amount |
|---|---|---:|
| Revenue | 25,000 × ₹5.397 | ₹134,925 |
| Variable cost | 25,000 × ₹4.62 | ₹115,500 |
| Campaign cost | Given | ₹12,000 |
| Base-case loss absorbed | Given | ₹1,000 |
| **Overall profit** | ₹134,925 − ₹115,500 − ₹12,000 − ₹1,000 | **₹6,425** |

This ₹6,425 is also `0.257 × 25,000`, the margin above the ₹5.14 floor (₹5.397 − ₹5.14 = ₹0.257).

A student asked whether the 5% profit applies to the whole company or just the extra units. The professor's answer in class was that, with the floor, the whole business only breaks even and anything above it gives overall profit. This is why the profit above is stated for the whole business.

### Qualitative factors the professor stressed

After the arithmetic, she asked: what else should we consider when pricing this order? The class discussion produced these points:

| Factor | Why it matters |
|---|---|
| **Competitors' prices** | The market is competitive. The special order must not make the firm uncompetitive or sell too cheaply. |
| **Existing customers (schools, offices)** | They may notice the same pen sold at different prices with no quality difference. They can come back and **renegotiate**. |
| **Differentiation** | One student argued that if the special price is not attractive, the buyer may go to another supplier, so something extra may be needed. The professor asked: how can the order be differentiated from regular sales? |
| **Long term versus short term** | The decision is not only an arithmetic floor. Bleeding the market has long-term implications. |

The lecture's conclusion: the **floor tells us what we must recover**. How far above the floor to price depends on the market, current deals and long-term effects. The decision is not easy.

**Scenario 4** was deliberately not covered. The professor asked students to solve it as a practice question.

### Closing view on CVP

CVP is described as a simple but powerful framework. It is used for unit economics, pricing floors, special orders and many other what-if analyses. **Contribution** is the number to keep returning to.

---

## Part 6: A New Case — The Goa Ice Cream Parlour

The second half moves to a short case about **Frank Duza** (spelling as transcribed), a successful professional who has started an ice cream parlour during a holiday in a small town in Goa. The professor liked the case for its small-town summer-holiday feel and because the numbers are provided in exhibits. A pre-session Excel with the exhibit calculations was uploaded to Moodle.

### What is Frank's problem?

Students identified these points from the case:

- After a month and after paying overheads (salaries, rent and so on), Frank feels he has **no money left** for himself.
- His friend **Banerjee** (an accountant, transcribed also as "Banner" or "Banji") says Frank does not understand costing and offers **activity-based costing (ABC)**.
- Frank's own costing looks like simple allocation, and his prices are close to competitors'.
- Banerjee's recommendations on prices of the smaller packs worry Frank.

Two qualifying observations came from the class:

1. Frank is not actually without money. He is **drawing money from the business** (he is himself the cashier), so record-keeping is loose.
2. Banerjee's income statement (Exhibit 4) shows a **profit** after the first month.

### Three questions for the case

1. **Which product line should be dropped or rethought?**
2. **Should prices be changed?**
3. **How can Frank make his target of about 2,000?** The currency and period are unclear in the transcript, so this note does not test any result against it.

### The business and the role of the 50 g cone

Frank buys ice cream and sells it in cones or containers of different sizes: **50 g, 100 g, 250 g, 500 g and 1 kg**. Customers range from kids to families.

The class discussed the 50 g cone:

- Kids buy the small cone.
- Their families then look at bigger packs and may buy a **family pack** for the evening.
- Sometimes a family converts part of a 1 kg pack into 50 g cones for the children.
- So the 50 g cone is a **crowd-puller** that creates footfall and cross-selling.

This matters later: raising the price of the 50 g cone may drive away the customers who bring everything else with them.

---

## Part 7: Exhibit 1 — Frank's Original Costing

Exhibit 1 holds Frank's **estimates before the business started**.

| Input | Value |
|---|---|
| Ice cream (raw material) | ₹12 per kg |
| Operating costs | Salary (cashier), counter-boy salary, rent, electricity, miscellaneous |
| Monthly operating costs | ₹1,960 |
| Expected monthly volume | 3,000 kg |
| Container cost per unit | Supplied by suppliers; for the 50 g unit it is ₹0.075 |

The operating costs are fixed and indirect: rent and electricity must be paid whether or not ice cream is sold.

### How Frank allocates

Frank spreads the operating costs by **weight**.

`Operating cost per kg = ₹1,960 ÷ 3,000 kg = ₹0.6533 per kg (about 65.3 paise)`.

Professor's description: this is "peanut butter" costing, spread evenly by weight. Banerjee wants a cause-and-effect basis instead.

### Frank's cost and price for the 50 g cone (recomputed)

| Component | Calculation | Amount (₹) |
|---|---|---:|
| Ice cream | 50 ÷ 1,000 × ₹12 | 0.600 |
| Operating cost | 50 ÷ 1,000 × ₹0.6533 | 0.033 |
| Container | Given | 0.075 |
| **Total cost** | | **0.708** |
| Price at 110% of cost | 0.708 × 1.10 = 0.778 | rounded up to **0.80** |

The 10% mark-up is meant to cover **melting loss** and some profit. Frank is not aggressive: he wants simple pricing and enough money in the cash box. After the mark-up he rounds the price up, giving **₹0.80** for the 50 g cone.

*Caveat:* the same method is said to give prices for the other sizes, but those price figures and container costs were garbled in the transcript, so they are not reproduced.

Frank's prices are close to competitors' prices.

---

## Part 8: Exhibit 2 — The April Actuals

Banerjee collects actual data, which Frank had not been keeping. The professor compares this with Colorscope: before Banerjee, Frank did not even record volume, price or cost.

Reading from the transcript:

| Size | Pieces sold | Orders | Kg sold |
|---|---:|---:|---:|
| 50 g | 4,687 | 3,640 | about 234 |
| 100 g | 3,130 | 2,200 | about 313 |
| 250 g | about 1,640 (garbled) | 720 | about 410 |
| 500 g | about 1,000 (garbled) | 340 | about 500 |
| 1 kg | 543 | unclear | 543 |

The kilogram figures follow from the pack sizes. Together they come to **2,000 kg**, consistent with the lecture's "buying 2,100 kg and selling 2,000 kg". The extra 100 kg is the **5% melting loss**: `2,000 × 1.05 = 2,100 kg`.

The garbled entries (250 g and 500 g pieces, 1 kg orders) were reconstructed only from the kg totals and the 2,000 kg sum. The professor's remarks provide a second check:

- The **50 g cone accounts for more than 50% of orders** (3,640 of a total under about 7,280).
- It also accounts for **more than 40% of units**. With about 11,000 pieces in total, `4,687 ÷ 11,000 ≈ 42.6%`.

The number of orders and the number of pieces give Banerjee his two cost drivers:

- **Cashier salary:** driven by **number of orders**.
- **Counter-boy salary:** driven by **number of pieces sold**.

---

## Part 9: Exhibit 3 — Banerjee's Activity-Based Allocation

Banerjee calls his method the "proper allocation" and Frank's the "improper" one.

| Cost | Frank's basis | Banerjee's basis |
|---|---|---|
| Cashier salary | Weight (kg) | Number of orders |
| Counter-boy salary | Weight (kg) | Number of pieces sold |
| Rent, electricity, miscellaneous | Weight | Weight (unchanged) |

Only the first two changes matter. The first two are the costs that depend on activity, not on how much ice cream is in the cone. A student explained it well: a 50 g order and a 1 kg order take about the same time at the counter.

**Effect:** the 50 g cone carries a much heavier share of overhead.

- By weight, the 50 g cone accounts for only `234 ÷ 2,000 = 11.7%` of kilograms.
- By orders, it receives **more than half** of the ₹462 cashier line.
- By pieces, it receives about **42.6%** of the counter-boy line (the counter-boy amount was not legible).

Banerjee's total pool of operating cost for April is **₹1,980** (Frank's estimate was ₹1,960). Dividing by 2,000 kg actually sold gives about ₹0.99 per kg on a weight basis (derived by me; the lecture does not state it).

### Banerjee's price for the 50 g cone

The ice cream (₹0.60) and the container (₹0.075) are unchanged. Banerjee's **total cost** for the 50 g cone is about **₹0.805**.

- Implied operating cost per 50 g cone: `₹0.805 − ₹0.60 − ₹0.075 = ₹0.130`, around four times Frank's ₹0.033 (derived).
- After a 10% mark-up: `₹0.805 × 1.10 = ₹0.8855`, about ₹0.886.
- Rounded up, Banerjee's price is **₹0.90**, against the current ₹0.80.

A student also read in Exhibit 3 that Banerjee suggests increasing the 50 g and 100 g prices and reducing the 1 kg price. The size of the changes (about 10 paise up and 20 paise down) is as read by the student and was not independently confirmed.

### Why Koshik's objection is useful

Koshik raised two points:

1. ABC uses last month's order counts. Future order counts will differ. That is true of any driver. Actual and projected volumes will usually differ, and how to handle that belongs to later classes on control.
2. For a ₹10 cone, the two methods can differ by a visible proportion. For a ₹1,000 pack, a similar absolute difference hardly matters. So **choosing the costing method matters most for small packs**, and the professor promised an apples-to-apples comparison and a way to decide which method is better.

---

## Part 10: Exhibit 4 — Banerjee's Income Statement

Banerjee's April income statement shows:

- Cost of ice cream on **2,100 kg** (the extra 100 kg is melting loss), at ₹12 per kg: `2,100 × ₹12 = ₹25,200`.
- Operating expenses: **₹1,980**.
- **Profit before tax: ₹946.**
- **Profit after tax: ₹568.**

Check: `₹946 × (1 − 0.40) = ₹567.6`, which rounds to ₹568. This implies a **40% tax rate** (derived; the rate is not stated in the transcript).

The revenue line (read as about ₹29,099) and the container-cost line are not fully legible, so they are not rebuilt here. The contribution table in Part 12 gives an independent check of the profit figure.

Banerjee's message: Frank **is profitable**, and money is left. Frank still feels short of cash because he withdraws money without recording it.

---

## Part 11: The Head-on Collision of Two Rankings

The professor reorganised the results of the two costing methods in one table, expressed **per kg**.

| | Frank (weight) | Banerjee (ABC) |
|---|---|---|
| 50 g cone | Highest profit per kg | **Not profitable** |

The rankings are **diagonally opposite**. Banerjee concludes the 50 g pack should be dropped or repriced.

**Why per kg?** A 50 g cone and a 1 kg pack cannot be compared by per-unit amounts. Everything must be scaled to the same base (per kg) before comparing profitability. This answers Koshik's apples-to-apples question.

### Why Frank is unhappy with raising the 50 g price

- Competitors (two other parlours, and street vendors) may **not** raise their prices, so children could go elsewhere.
- Kids and parents are sensitive to small differences: *five or ten paise matters because each such saving can buy another cone*.
- The 50 g cone **pulls footfall** and supports the sale of larger packs, so losing it can damage the 1 kg pack too.
- If children are forced to buy larger quantities, parents may stop buying altogether.

---

## Part 12: Drop the 50 g Cone? Switch from Full Cost to Contribution

### What do we save and lose by dropping it?

If the 50 g cone is dropped:

- **We save** its variable costs: ice cream, melting loss and the container, **₹0.705** per cone.
- **We lose** its revenue: **₹0.80** per cone.
- The fixed costs (rent, electricity, salaries) **remain**. They do not disappear because one product is dropped.

**Net loss per cone dropped: ₹0.80 − ₹0.705 = ₹0.095.**

The ₹0.705 is built from the transcript's inputs: ice cream ₹0.60 with 5% melting loss (`0.60 × 1.05 = ₹0.63`) plus container ₹0.075.

| Item | Calculation | Amount |
|---|---|---:|
| Price | Frank's current price | ₹0.800 |
| Variable cost | 0.60 × 1.05 + 0.075 | ₹0.705 |
| **Contribution per cone** | 0.800 − 0.705 | **₹0.095** |
| Contribution per kg | 0.095 × 20 cones | **₹1.90** |
| Total April contribution | 4,687 × ₹0.095 | **about ₹445** |

The same figure comes from `234 kg × ₹1.90 ≈ ₹445`. This matches the lecture's "₹445 out of ₹2,926".

So the 50 g cone is a **positive-contribution product**. Dropping it gives up money that would otherwise help cover fixed costs.

### The wider contribution view

Every size has a **positive contribution** (the lecture says so; individual variable costs for sizes other than the 50 g cone were not legible). Contribution per kg is the right basis for comparing sizes, and **the 50 g cone ranks highest per kg**.

Total contribution of all products is **₹2,926**.

### Reconciling the numbers

| Step | Calculation | ₹ |
|---|---|---:|
| Total operating cost (Banerjee) | Given | 1,980 |
| Less Frank's own (cashier) salary | Given as the ₹462 cashier line | 462 |
| **Fixed cost excluding Frank's pay** | 1,980 − 462 | **1,518** |
| Total contribution | Given | 2,926 |
| Profit before Frank's pay | 2,926 − 1,518 | 1,408 |
| Profit before tax after all costs | 2,926 − 1,980 | **946** |

Two checks hold: `₹2,926 − ₹1,980 = ₹946` (Banerjee's profit before tax), and `₹946 + ₹462 = ₹1,408`. The lecture explains the ₹1,518 as removing Frank's salary from fixed cost because Frank has already taken the money out. The ₹462 identification is an inference from these matching totals; the cashier salary line is stated as ₹462 in the exhibit discussion.

### The pricing lesson

The professor's progression:

1. Banerjee and Frank both asked: *do prices recover all costs, fixed plus variable?* That is a **long-term** question.
2. Before long-term pricing, ask a **short-term** question first: *do we at least recover variable costs?* Any money above variable cost helps cover fixed cost.
3. If a product has positive contribution, think carefully before dropping it.

This is the link back to the floor price. In the short term, the floor is the **variable cost**. In the long term, prices must move towards recovering **all costs**. If a competitor prices below even variable cost, it is worth understanding what that competitor is doing.

Deciding the exact short-term and long-term pricing policy continues in the next class.

---

## Q&A Gems

**Why is no extra fixed cost added to the ₹5.14 floor?** The base case already carries the full ₹152,000. Counting it again would double-count it.

**Is the floor price the price to quote?** No. It is the minimum that avoids a loss under stated assumptions. Competition, existing customers and long-term implications decide the final quote.

**What is the point of splitting Scenario 3 into 3A and 3B?** It separates the existing business from the incremental order, so only incremental costs and revenues are analysed.

**Why not allocate by weight, if ice cream weight is what is sold?** Some costs, such as order-taking time, are driven by activity rather than weight. This is the ABC argument, but the case shows it can lead to a very different answer.

**Is ABC always better?** The lecture does not say so. Two methods are being compared, and the discussion of which one is better, along with actual versus projected volumes, comes later.

**What was the inventory question?** A student asked about unsold stock. The professor said the case assumes ice cream is sold on the same day; melting loss is why 2,100 kg is bought to sell 2,000 kg.

---

## Revision Checklist

- [ ] Explain how a target profit gives an affordable extra fixed cost (₹5,200 in Scenario 2).
- [ ] Recompute the special-order variable cost: `4.98 − 0.48 + 0.12 = ₹4.62`.
- [ ] Derive the ₹5.14 floor from `(P − 4.62) × 25,000 = 13,000`.
- [ ] Explain why existing fixed cost is excluded and what ₹12,000 and ₹1,000 represent.
- [ ] State the qualitative checks before quoting a special order.
- [ ] Compute Frank's weight-based rate (₹0.6533 per kg) and the 50 g cone cost ₹0.708.
- [ ] Explain Banerjee's drivers: orders for cashier, pieces for counter boy.
- [ ] Show why per-kg comparison is needed.
- [ ] Calculate the ₹0.095 contribution lost per 50 g cone dropped and about ₹445 in April.
- [ ] Reconcile ₹2,926 − ₹1,980 = ₹946, and explain the ₹1,518 fixed-cost figure.
- [ ] Distinguish short-term (variable cost floor) from long-term (full cost) pricing.

## Practice Questions and Short Answers

*These are original practice questions, not examination predictions.*

**1. In Scenario 3, the packaging cost rose by ₹0.02 per pen, from ₹0.12 to ₹0.14. What is the new floor price?** Variable cost becomes `₹4.64`. The required margin of `₹13,000 ÷ 25,000 = ₹0.52` stays the same. Floor price is `₹5.16`. This is a hypothetical change for practice only.

**2. Why is the Scenario 3 floor only a minimum?** It breaks even for the whole business. Quoting higher depends on competition, current customers and long-term effects.

**3. A 50 g cone sells for ₹0.80 and has variable cost ₹0.705. What is its contribution per kg?** `₹0.095 × 20 = ₹1.90`.

**4. What does dropping the 50 g cone do to profit, other things equal?** It reduces profit by its contribution (about ₹445 in April), because fixed costs do not fall.

**5. Why might Banerjee's ABC show the 50 g cone as unprofitable, while contribution shows it positive?** ABC loads it with a large share of overhead, based on orders and pieces. Contribution excludes fixed overhead and asks whether the product covers its own variable cost.

**6. Why can the costing method matter more for a ₹0.80 cone than a ₹14 pack?** The same absolute difference in allocated overhead is a much larger share of a small price.

:::tip[Last-Minute Memory Hook]
**"Floor is variable plus the extras; contribution decides whether to drop."** Price a special order from incremental cost. Judge a product first by contribution, and only then by full cost.
:::

Previous: [Session 6](session-06.md) · Next: [Session 8](session-08.md) · [Subject overview](index.md)
