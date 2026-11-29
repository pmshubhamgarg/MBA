---
sidebar_position: 7
title: "Session 6: Contribution, Break-Even and the Fixed-Cost Hazard"
---

# Session 6: Contribution, Break-Even and the Fixed-Cost Hazard

*A price cut turns a loss into a profit. A price increase also turns a loss into a profit. Neither result is enough to make the decision: how much room remains before capacity runs out, and what happens if sales disappoint?*

## ⚡ TL;DR — The Session in Plain English

:::tip[In one line]
Every sale leaves a **contribution** (price minus variable cost) that first pays off fixed cost and only then becomes profit. A plan that shows a profit is not yet a good plan: check how close break-even sits to capacity, and what happens if sales fall short.
:::

### The story of this class

The class opens with a pen sold at **₹10** that costs **₹6** in variable cost, in a factory with **₹100,000** of fixed cost a month. Break-even is 25,000 pens a month. But the professor wants the intuition, not just the formula: each pen leaves **₹4**, and those ₹4s are slowly paying down a "**fixed-cost monster**". Once it is paid off, every extra pen's ₹4 is profit. That is **cost-volume-profit (CVP) analysis**.

Then comes XYZ Pens, making a small loss. Two proposals turn it into a profit — one cuts the price, the other raises it with heavy advertising. The professor then asks two uncomfortable questions: how much of the factory must you use just to break even, and what if sales come in 10% short?

### 1. New question, new way of classifying cost

In ColorScope and Midwest the question was "what does this order cost?", so costs were **direct or indirect**. Now it is "what happens to profit if price, volume or spending changes?", so costs are sorted by **behaviour**:

- **Variable cost:** the total moves with volume. Its **per-unit** amount stays constant (₹2 of material per pen, whether you make one pen or a million).
- **Fixed cost:** the **total** stays constant for the period and range. Its per-unit average changes as volume changes.

The trap: never scale total fixed cost with volume just because you once worked out a "fixed cost per unit". And direct/indirect is not variable/fixed — they answer different questions.

### 2. Recast the income statement around contribution

The contribution format is: **Revenue − variable costs = Contribution − fixed costs = Profit.**

```mermaid
flowchart LR
  R["Revenue"] --> C["Contribution<br/>after variable costs"]
  C --> F["First pays<br/>fixed costs"]
  F --> P["Whatever is left<br/>is profit"]
```

Three handy measures:

- Contribution per unit = price − variable cost per unit. Pen: `₹10 − ₹6 = ₹4`.
- Total contribution = contribution per unit × units.
- **Contribution margin ratio** = contribution ÷ price. Pen: `₹4 ÷ ₹10 = 40%`. It is a share of revenue, not of cost.

So the pen's whole profit story is one line: `profit = ₹4 × pens sold − ₹100,000`.

### 3. Break-even and margin of safety

**Break-even** is the volume where contribution exactly covers fixed cost.

- Break-even units = fixed cost ÷ contribution per unit: `₹100,000 ÷ ₹4 = 25,000 pens a month`.
- Break-even revenue = fixed cost ÷ contribution ratio: `₹100,000 ÷ 40% = ₹250,000 a month`.
- At 25,001 pens profit is ₹4; at 25,010 pens it is ₹40.
- **Margin of safety** = planned units − break-even units. At 25,010 pens it is 10 pens. A negative margin means you are already below break-even.
- Units for a target profit = (fixed cost + target) ÷ contribution per unit. For ₹20,000 profit: `₹120,000 ÷ ₹4 = 30,000 pens`.

Keep the period: monthly fixed cost gives a monthly break-even. And "every unit after break-even is profit" assumes price, unit cost and the fixed-cost range stay the same.

### 4. XYZ Pens: the base case

- Capacity: **75,000** pens a year.
- Sales: **50,000** pens at **₹8**.
- Variable cost: **₹4.98** per pen, which includes a **sales commission of 5% of revenue** (`5% × ₹8 = ₹0.40`). So the other variable costs are **₹4.58**.
- Fixed cost: **₹152,000**, including ₹30,000 of advertising.

Contribution per pen = `₹8 − ₹4.98 = ₹3.02`. Total = `50,000 × ₹3.02 = ₹151,000`. Minus ₹152,000 fixed = a **₹1,000 loss** (₹0.02 per pen, not ₹0.04 as sometimes said). Close to break-even, but close is not profitable.

The key detail is the commission. Most variable costs move with the **number** of pens; commission moves with the **sales value**. Change the price and commission per pen changes too. Both scenarios hinge on this.

### 5. Scenario 1A: cut the price to ₹7 and sell 75,000

Commission drops to `5% × ₹7 = ₹0.35`, so variable cost falls by ₹0.05 to **₹4.93**. Contribution falls to `₹7 − ₹4.93 = ₹2.07`. A ₹1 price cut reduces contribution by only **₹0.95**, because the commission falls too.

`75,000 × ₹2.07 = ₹155,250 − ₹152,000 = ₹3,250 profit.`

Most students prefer this — a loss becomes a profit. Then the capacity check:

| | Base | Scenario 1A |
|---|---:|---:|
| Contribution per pen | ₹3.02 | ₹2.07 |
| Break-even (whole pens) | 50,332 | 73,430 |
| Break-even as % of 75,000 capacity | 67.1% | **97.9%** |
| Margin of safety | −331 | about 1,570 |

1A needs almost **98% of the factory just to break even**, and the forecast already assumes full capacity. There is no room for error and no room to grow.

Two ideas not to mix up:

- **Margin of safety** = planned sales − break-even sales (how far sales can fall).
- **Capacity headroom** = capacity − planned sales (how far you can grow).

1A has a tiny safety margin and zero headroom. The base case has spare capacity but sits below break-even — an opportunity, not a profit.

### 6. Scenario 1B: raise price, advertise, pay more commission

The plan: price up 25% to **₹10**, volume up 15% to **57,500**, advertising up from ₹30,000 to **₹130,000**, commission up to **10%** of revenue. Note that higher price *and* higher volume together is an assumption, not proven demand.

- Commission = `10% × ₹10 = ₹1`, so variable cost = `₹4.58 + ₹1 = ₹5.58`.
- Contribution = `₹10 − ₹5.58 = ₹4.42` per pen.
- Fixed cost = `₹152,000 + ₹100,000 = ₹252,000`.
- Profit = `57,500 × ₹4.42 = ₹254,150 − ₹252,000 = ₹2,150`.

Break-even = `₹252,000 ÷ ₹4.42 ≈ 57,014 pens`, which is **76%** of capacity. Margin of safety is only about **486 pens**. Unlike 1A, there is room to produce more — but the forecast sits barely above break-even. More headroom does not mean more safety.

### 7. The fixed-cost hazard: what if sales fall 10%?

Stress-test 1B. Sales are 10% short: `57,500 × 90% = 51,750 pens`.

- Contribution = `51,750 × ₹4.42 = ₹228,735`.
- Profit = `₹228,735 − ₹252,000 = −₹23,265`.

A ₹2,150 profit becomes a **₹23,265 loss**. The quick way: 5,750 lost pens × ₹4.42 = ₹25,415 of lost contribution, and `₹2,150 − ₹25,415 = −₹23,265`.

Why so violent? Variable costs fall with sales, but the ₹252,000 of fixed cost stays. Fixed cost is a **double-edged sword**: it magnifies profit when volume grows and magnifies loss when volume shrinks. The professor links this to **operating leverage** (no formal calculation). If you test a price shortfall, remember the 10% commission falls with price too.

### 8. No universal winner — ask the right questions

| | Base | 1A | 1B |
|---|---|---|---|
| Result | ₹1,000 loss | ₹3,250 profit | ₹2,150 profit |
| Main risk | Sales below break-even | Break-even almost at capacity | Thin cushion, big fixed cost |

The lesson is a way of judging, not "1A wins". Ask: are the assumptions believable? Is the forecast safely above break-even? What happens under a plausible shortfall? Is there capacity for upside? Which costs are committed? Shifting money from advertising to commission moves risk from fixed to revenue-linked — but needs a fresh calculation, and cutting advertising may cut sales.

### 9. Scenario 2: work backwards from a target

The promoter's simpler idea: keep the price at **₹8**, sell **60,000** pens, keep **5% of sales** as profit, and spend the rest on advertising.

- Revenue = `60,000 × ₹8 = ₹480,000`; target profit = `5% × ₹480,000 = ₹24,000`.
- Contribution = `60,000 × ₹3.02 = ₹181,200`.
- Non-advertising fixed cost = `₹152,000 − ₹30,000 = ₹122,000`.
- Advertising budget = `₹181,200 − ₹122,000 − ₹24,000 = ₹35,200`, i.e. **₹5,200 more** than today's ₹30,000.

The direction is reversed: target profit → affordable spending. (This completes arithmetic the class left for next time.) A student asked whether a small ad increase can really lift sales to 60,000. Fair point: the maths shows what is *affordable if* the forecast happens, not that it will.

### How it connects

ColorScope and Midwest (up to [Session 5](session-05.md)) asked what a job or order costs. This session switches to cost **behaviour** and CVP to judge price and volume decisions. [Session 7](session-07.md) recaps Scenario 2 and moves to a one-off special order, where only incremental costs count — and asks what the true price floor is.

### If you remember only five things

1. Contribution = price − variable cost; it pays fixed cost first, then becomes profit.
2. Break-even units = fixed cost ÷ contribution per unit (pen: 25,000 a month).
3. Revenue-linked commission changes when price changes: a ₹1 cut in 1A reduces contribution only ₹0.95.
4. A profitable forecast is not enough: 1A needs 98% of capacity just to break even.
5. Fixed cost cuts both ways: a 10% sales miss turns 1B's ₹2,150 profit into a ₹23,265 loss.

**Memory hook:** *"Contribution covers; capacity constrains; shortfalls expose."*

*Full notes start below.* ↓

---

:::info[Priority Map — What to Focus On]
**Must Know:** Contribution and the contribution-format income statement; break-even; margin of safety; variable cost per unit versus total fixed cost; sales commission linked to revenue; the XYZ Pens comparisons; break-even as a percentage of capacity; the **10% sales-shortfall calculation**.

**Important:** Fixed-cost exposure and operating leverage; upside capacity versus downside safety; scenario assumptions; incremental reasoning; working backwards from a target profit.

**Context:** The “fixed-cost monster” image; the promoter's conservative proposal; manufacturing-cost black boxes; real-world pricing and capacity discussions.
:::

## The Opening Scene: Four Rupees Fighting a Fixed-Cost Monster

A pen manufacturer sells each pen for **₹10**.

Each pen requires **₹6 of variable cost**, and the factory incurs **₹100,000 of fixed cost per month**.

The class quickly calculates break-even at **25,000 pens per month**.

But the professor does not want only a formula. She asks what the four rupees left from each pen are doing.

They are paying down the **fixed-cost monster**.

Each sale pays its own variable cost and leaves ₹4 to cover the monthly fixed cost. Once enough of those ₹4 contributions have accumulated, additional sales generate profit under the same cost assumptions.

This intuition introduces **cost-volume-profit analysis (CVP)**.

:::note[Source Scope and Numerical Corrections]
The lecture moves from cost measurement to cost analysis and decision making. Scenario 1A and 1B are worked through; Scenario 2 is introduced and reserved for continuation, while Scenario 3 is not solved here.

These notes recompute results from the stated inputs. For XYZ's base case, a ₹1,000 loss over 50,000 units is **₹0.02 loss per unit**, not the occasionally stated ₹0.04. Break-even quantities shown to two decimals are theoretical thresholds; actual whole-unit production must round up to cover costs.
:::

---

## Part 1: Change the Classification When the Question Changes

In ColorScope and Midwest, the main question was: **what does a job or order cost?**

Direct and indirect classifications helped answer that question.

Now the question changes: **what happens to profit if volume, price or a planned expense changes?**

For that question, cost behaviour becomes central.

| Cost category | Behaviour used in CVP |
|---|---|
| Variable cost | Total changes with the relevant volume or activity |
| Fixed cost | Total remains unchanged for a given period and relevant range |

Direct/indirect and fixed/variable are not interchangeable labels. They classify costs for different purposes.

### The key pair to remember

- **Variable cost per unit** remains constant when its unit-cost assumption holds.
- **Total fixed cost** remains constant within the specified period and range.

If material costs ₹2 per pen, two pens use ₹4 of material in total. The unit cost remains ₹2.

If annual fixed cost is ₹152,000, increasing production changes its average per unit but does not automatically change the total.

**Must Know:** never scale total fixed cost by the new production quantity merely because a base-case fixed cost per unit has been calculated.

---

## Part 2: Recast the Income Statement Around Contribution

The lecture's preferred structure is:

| Stage | Calculation |
|---|---|
| Revenue | Selling price × units sold |
| Less variable costs | Variable cost per unit × units, with revenue-linked items treated appropriately |
| **Contribution** | Revenue − total variable costs |
| Less fixed costs | Total fixed cost for the period |
| **Profit or loss** | Contribution − fixed costs |

Contribution is not the final profit. It first covers fixed costs.

Three related measures are useful:

- `Contribution per unit = selling price − variable cost per unit`.
- `Total contribution = contribution per unit × units`.
- `Contribution margin ratio = contribution per unit ÷ selling price`.

The ratio expresses contribution as a share of revenue, not as a share of cost.

### Apply it to the opening pen example

`Contribution per pen = ₹10 − ₹6 = ₹4`.

`Contribution margin ratio = ₹4 ÷ ₹10 = 40%`.

The profit equation is `profit = ₹4 × monthly pens sold − ₹100,000`.

That one equation is the foundation of the calculations that follow.

---

## Part 3: Break-Even and Margin of Safety

Break-even is the volume at which contribution exactly covers fixed cost.

`Break-even units = fixed cost ÷ contribution per unit`.

For the opening example: `₹100,000 ÷ ₹4 = 25,000 pens per month`.

At 25,001 pens, profit is `25,001 × ₹4 − ₹100,000 = ₹4`.

At 25,010 pens, profit is ₹40 and the **unit margin of safety** is ten pens.

### Three ways to express the threshold

| Measure | Calculation |
|---|---|
| Break-even units | Fixed cost ÷ unit contribution |
| Break-even sales value | Fixed cost ÷ contribution margin ratio |
| Margin of safety in units | Actual or planned units − break-even units |

The opening example has break-even revenue of `₹100,000 ÷ 40% = ₹250,000 per month`.

Margin of safety describes how far sales can fall from a stated operating level before reaching break-even.

A negative margin of safety means that operating level is already below break-even.

:::danger[Must Know — Preserve the Period]
Monthly fixed costs produce a monthly break-even requirement. Annual fixed costs produce an annual requirement. “25,000 units” alone omits part of the answer.
:::

### A condition behind the intuition

“Every extra unit's contribution becomes profit after break-even” assumes the same selling price, unit variable cost and fixed-cost range continue to apply.

It is not a claim that additional units can always be sold, or that capacity can be exceeded without additional costs.

---

## Part 4: XYZ Pens — Establish the Base Case

The factory has capacity of **75,000 units per year**.

Its base year sells **50,000 units at ₹8 each**.

Total variable cost is **₹4.98 per unit**, including a sales commission of **5% of sales revenue**.

That commission is `5% × ₹8 = ₹0.40 per unit`.

Therefore the remaining variable-cost components total **₹4.58 per unit**.

Total fixed cost is **₹152,000**, including **₹30,000 advertising**.

The transcript does not clearly preserve every row label of the displayed income statement, so the reliable totals are used rather than inventing a detailed cost breakdown.

### Base contribution statement

| Item | Calculation | Annual amount |
|---|---|---:|
| Sales | 50,000 × ₹8 | ₹400,000 |
| Variable costs | 50,000 × ₹4.98 | ₹249,000 |
| **Contribution** | 50,000 × ₹3.02 | **₹151,000** |
| Fixed costs | Given | ₹152,000 |
| **Loss** | ₹151,000 − ₹152,000 | **₹1,000** |

`Unit contribution = ₹8 − ₹4.98 = ₹3.02`.

The company is close to break-even, but close does not mean profitable.

### Why the commission deserves special attention

Most variable costs in this case vary with unit quantity. Commission varies with **sales value**.

If price changes, commission per unit changes even when physical production requirements do not.

This distinction drives both scenario calculations.

---

## Part 5: Scenario 1A — Cut the Price and Sell at Capacity

The proposal is to reduce selling price from **₹8 to ₹7**, and sell **75,000 units**.

The commission rate stays at **5% of revenue**.

Other unit variable costs remain ₹4.58, and fixed cost remains ₹152,000.

### The quick incremental calculation

Commission falls from ₹0.40 to `5% × ₹7 = ₹0.35`.

Therefore unit variable cost falls by ₹0.05:

`₹4.98 − ₹0.05 = ₹4.93`.

Unit contribution falls by ₹0.95, not ₹1:

`₹7 − ₹4.93 = ₹2.07`.

The ₹1 price reduction is partly offset by the ₹0.05 commission saving.

### Scenario 1A result

| Item | Calculation | Amount |
|---|---|---:|
| Sales | 75,000 × ₹7 | ₹525,000 |
| Variable costs | 75,000 × ₹4.93 | ₹369,750 |
| **Contribution** | 75,000 × ₹2.07 | **₹155,250** |
| Fixed costs | Unchanged | ₹152,000 |
| **Profit** | ₹155,250 − ₹152,000 | **₹3,250** |

A lower selling price can therefore produce a higher total profit if the additional volume contributes enough.

But that is only the first layer of the decision.

---

## Part 6: The Capacity Check That Changes the Conversation

Most students initially prefer Scenario 1A because it replaces a loss with a profit.

Then the professor asks how much capacity is required just to break even.

### Base versus price-cut proposal

| Metric | Base case | Scenario 1A |
|---|---:|---:|
| Contribution per unit | ₹3.02 | ₹2.07 |
| Contribution margin ratio | 37.75% | 29.57% |
| Theoretical break-even units | 50,331.13 | 73,429.95 |
| Whole units needed to cover costs | 50,332 | 73,430 |
| Break-even sales value | ₹402,649.01 | ₹514,009.66 |
| Break-even ÷ 75,000 capacity | 67.11% | 97.91% |
| Planned sales units | 50,000 | 75,000 |
| Margin of safety, using theoretical threshold | −331.13 | 1,570.05 |

Scenario 1A must use almost **98% of capacity merely to break even**.

The forecast already assumes selling at full capacity. There is almost no remaining volume upside within the existing factory.

### Two different ideas: safety and headroom

- **Margin of safety:** planned sales minus break-even sales.
- **Capacity headroom:** capacity minus planned production/sales.

In Scenario 1A, the first is small and the second is zero.

In the base case, there is substantial unused capacity, but current sales are below break-even. Spare capacity is an opportunity, not a profit.

**Exam takeaway:** do not treat the ₹3,250 profit as sufficient evidence. Explain the demand assumption, thin safety cushion and capacity constraint.

---

## Part 7: Scenario 1B — Raise Price, Advertise and Incentivise Sales

The next proposal is more aggressive:

- Selling price rises **25%**, from ₹8 to **₹10**.
- Sales volume rises **15%**, to **57,500 units**.
- Advertising rises from ₹30,000 to **₹130,000**.
- Sales commission rises from 5% to **10% of revenue**.

The plan assumes higher price and higher volume together. Advertising and sales incentives are meant to support that outcome.

This is a scenario assumption, not a demonstrated demand response.

### Recalculate the moving components

Commission becomes `10% × ₹10 = ₹1 per unit`.

`Variable cost per unit = ₹4.58 + ₹1 = ₹5.58`.

`Contribution per unit = ₹10 − ₹5.58 = ₹4.42`.

Advertising adds ₹100,000 to fixed cost:

`Total fixed cost = ₹152,000 + ₹100,000 = ₹252,000`.

### Scenario 1B result

| Item | Calculation | Amount |
|---|---|---:|
| Sales | 57,500 × ₹10 | ₹575,000 |
| Variable costs | 57,500 × ₹5.58 | ₹320,850 |
| **Contribution** | 57,500 × ₹4.42 | **₹254,150** |
| Fixed costs | ₹152,000 + ₹100,000 | ₹252,000 |
| **Profit** | ₹254,150 − ₹252,000 | **₹2,150** |

The profit is positive, but small relative to the added spending and the ambitious commercial assumptions.

### Capacity and safety

`Break-even = ₹252,000 ÷ ₹4.42 = 57,013.57 units`.

Whole-unit break-even requires **57,014 units**.

`Break-even as percentage of capacity = 57,013.57 ÷ 75,000 = 76.02%`.

`Margin of safety = 57,500 − 57,013.57 = 486.43 units`.

The contribution margin ratio is **44.2%**, and theoretical break-even sales value is **₹570,135.75**.

The plan has room to produce more, unlike Scenario 1A. Yet its current forecast sits only slightly above break-even.

**Important:** more upside headroom does not automatically mean a larger downside safety cushion.

---

## Part 8: The Fixed-Cost Hazard — What If Volume Falls 10%?

The class now stress-tests Scenario 1B.

Suppose sales are **10% below the 57,500-unit target**, while price, unit variable cost and fixed cost remain as planned.

`Revised volume = 57,500 × 90% = 51,750 units`.

`Contribution = 51,750 × ₹4.42 = ₹228,735`.

`Profit = ₹228,735 − ₹252,000 = −₹23,265`.

The projected ₹2,150 profit becomes a **₹23,265 loss**.

### The incremental way to see the same result

Lost units are `57,500 − 51,750 = 5,750`.

Lost contribution is `5,750 × ₹4.42 = ₹25,415`.

`₹2,150 − ₹25,415 = −₹23,265`.

This makes the mechanism clear: variable costs fall with sales, but the committed fixed cost remains.

:::danger[Must Know — Fixed Cost Is a Double-Edged Sword]
Once fixed costs are covered, higher volume can strongly improve profit. If sales fall, the same fixed-cost burden remains and can turn a small profit into a large loss.

The lecture introduces this as the **fixed-cost hazard** and connects it to **operating leverage**. A formal operating-leverage calculation is not developed here.
:::

### What about a price shortfall?

The professor also proposes testing a 5% reduction from the target price, but does not complete that calculation in the session.

The general method is to recompute both price and revenue-linked commission, then assess the remaining contribution against fixed costs.

Do not reduce price while incorrectly leaving commission at ₹1 per pen when it is still defined as 10% of revenue.

---

## Part 9: Comparing the Proposals Without Declaring a Universal Winner

| Issue | Base case | Scenario 1A | Scenario 1B |
|---|---|---|---|
| Annual result | ₹1,000 loss | ₹3,250 profit | ₹2,150 profit |
| Unit contribution | ₹3.02 | ₹2.07 | ₹4.42 |
| Fixed cost | ₹152,000 | ₹152,000 | ₹252,000 |
| Capacity concern | Unused capacity; insufficient sales | Forecast requires full capacity | More production headroom remains |
| Main commercial assumption | Existing price and volume | Lower price supports much larger volume | Higher price and higher volume supported by promotion |
| Main risk revealed | Current sales below break-even | Break-even nearly at capacity | Thin sales cushion and high fixed-cost exposure |

The lecture's lesson is a decision framework, not “always choose 1A” or “always choose 1B”.

Ask:

1. Are the price and volume assumptions credible?
2. Is the forecast above break-even by a meaningful amount?
3. What happens under a plausible shortfall?
4. Is there usable capacity for upside?
5. Which costs are committed, and which vary with successful sales?

The class considers changing the mix between advertising and sales commission. This may shift some exposure from fixed spending to revenue-linked spending, but requires a fresh calculation and a realistic view of demand.

Reducing advertising is not guaranteed to leave the higher-volume forecast unchanged.

Similarly, outsourcing may change a cost structure, but [Session 4](session-04.md) cautions against assuming that outsourcing automatically removes the underlying work.

---

## Part 10: Scenario 2 — Work Backwards from the Promoter's Target

After the elaborate proposals, the promoter's idea is deliberately simpler:

- Keep price at **₹8**.
- Sell **60,000 units**.
- Retain **5% of sales revenue as profit**.
- Use the remaining room for advertising.

Revenue is `60,000 × ₹8 = ₹480,000`.

Target profit is `5% × ₹480,000 = ₹24,000`.

The approach reverses the earlier direction:

**Target profit → affordable spending**, rather than **new spending → hoped-for profit**.

### A transparent continuation calculation

*The following completes the implied budget arithmetic from the stated inputs; the lecture introduces the scenario and leaves detailed continuation to the next class.*

If other unit costs and the 5% commission remain unchanged:

`Contribution = 60,000 × ₹3.02 = ₹181,200`.

Non-advertising fixed costs are `₹152,000 − ₹30,000 = ₹122,000`.

Therefore the total advertising budget consistent with the target is:

`₹181,200 − ₹122,000 − ₹24,000 = ₹35,200`.

That is **₹5,200 more than the base advertising budget**, not ₹35,200 of extra advertising.

### Arithmetic is not evidence of feasibility

A student questions whether a modest advertising increase can really produce the assumed rise from 50,000 to 60,000 units.

That is a valid commercial question.

The budget calculation establishes what is affordable **if the forecast is achieved**. It does not establish that the forecast will be achieved.

The lecture uses the scenario to illustrate a way of thinking, not to promise the demand response.

---

## Q&A Gems: Carry the Logic into Real Work

**Are fixed costs always bad?** No. They can support capability and generate strong incremental profit at sufficient volume. The point is to evaluate both upside and downside.

**Is advertising always fixed?** No universal label applies. In this case it is a fixed amount within each scenario. Classify a real expense by its actual behaviour and the period considered.

**What did the manufacturing examples add?** Students describe pricing that depends on factory utilisation, procurement volumes, packaging, finance costs and inventory holding. The simple model has fewer rows, but the same discipline applies: identify what changes and why.

**What is the danger of a manufacturing-cost “black box”?** If a large allocated cost is supplied without its underlying components or drivers, managers cannot readily explain changes or identify improvement opportunities.

**Does this session solve special-order or target-pricing decisions?** No. Discounting, floor prices and later scenarios are mentioned as questions to examine, not fully worked decisions in this transcript.

---

## Recap and Revision Checklist

- [ ] Explain contribution as money available to cover fixed cost.
- [ ] Recast revenue minus variable costs minus fixed costs.
- [ ] Calculate the opening 25,000-pens-per-month break-even.
- [ ] Distinguish unit contribution, total contribution and contribution ratio.
- [ ] Use constant unit variable cost and constant total fixed cost correctly.
- [ ] Recalculate revenue-based commission when price or rate changes.
- [ ] Derive base loss ₹1,000, Scenario 1A profit ₹3,250 and 1B profit ₹2,150.
- [ ] Explain 1A's nearly 98% break-even capacity requirement.
- [ ] Distinguish margin of safety from unused production capacity.
- [ ] Reproduce 1B's 10% shortfall loss of ₹23,265.
- [ ] Explain the fixed-cost hazard without saying fixed costs are always undesirable.
- [ ] Separate Scenario 2's affordable budget from the feasibility of its sales forecast.

## Practice Questions and Short Answers

*These are original practice questions, not examination predictions.*

**1. Why is contribution not the same as profit?** Fixed costs must still be deducted from total contribution.

**2. In 1A, why does variable cost fall only ₹0.05 when price falls ₹1?** Only the 5% revenue-linked commission changes under the given unit-cost assumptions.

**3. Why does positive profit not settle the 1A decision?** It assumes full-capacity sales and leaves little cushion above break-even or room for further volume upside.

**4. What makes 1B sensitive to missed targets?** The additional fixed advertising burden remains even when sales and contribution fall.

**5. How many whole pens cover the opening monthly fixed cost and a ₹20,000 target profit?** `(₹100,000 + ₹20,000) ÷ ₹4 = 30,000 pens per month`, under unchanged cost assumptions.

**6. What is the main qualification to Scenario 2's ₹35,200 advertising budget?** It is conditional on selling 60,000 pens at ₹8 with the assumed cost structure.

:::tip[Last-Minute Memory Hook]
**“Contribution covers; capacity constrains; shortfalls expose.”** Find the contribution, cover fixed costs, check room to grow, and test what happens when the forecast is wrong.
:::

Return to [Session 5](session-05.md), continue to [Session 7](session-07.md), or see the [subject overview](index.md).
