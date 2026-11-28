---
sidebar_position: 3
title: "Session 2: Cost Behaviour, Allocation Choices and the Colorscope Diagnosis"
---

# Session 2: Cost Behaviour, Allocation Choices and the Colorscope Diagnosis

*Two jobs can contain the same number of pages and still consume very different amounts of time. If you charge them alike, the difference does not disappear—it hides in your margin.*

## ⚡ TL;DR — The 5-Minute Version

:::tip[The whole session in one line]
**Fixed/variable** describes how a cost *moves with volume*. **Changing the allocation base moves overhead between products — it never changes total profit.** Pick the base that explains *why* the cost happens.
:::

### 1. Fixed vs variable (always "in total")

| | Fixed cost | Variable cost |
|---|---|---|
| **Total** when volume rises | Stays the same | Rises in proportion |
| **Per unit** when volume rises | Falls (spread thinner) | Stays the same |
| Pizza example | Rent 20,000 a month | 100 g flour per pizza |

Rent per pizza: 1 pizza → 20,000; 2 pizzas → 10,000. Total rent didn't fall — it just spread.

⚠️ Fixed/variable (*behaviour*) and direct/indirect (*traceability*) are **separate lenses**.

### 2. How to find a product's cost

```mermaid
flowchart LR
  A["1 Choose the<br/>cost object"] --> B["2 Assign<br/>direct costs"] --> C["3 Pool the<br/>overheads"] --> D["4 Pick a<br/>defensible driver"] --> E["5 Allocate and<br/>interpret"]
```

### 3. One overhead pool, three different answers

Products A and B share **10,000** of overhead. Watch what the allocation base does:

| Allocation base | A's profit | B's profit | **Total** |
|---|---:|---:|---:|
| Sales value | 1,667 | 7,333 | **9,000** |
| Direct labour | 0 | 9,000 | **9,000** |
| Direct materials | 3,571 | 5,429 | **9,000** |

```mermaid
xychart-beta
  title "Product A's profit depends only on the allocation rule"
  x-axis ["By sales value", "By direct labour", "By direct materials"]
  y-axis "A's profit" 0 --> 4000
  bar [1667, 0, 3571]
```

**Lesson:** the rule changes *where* cost appears, not the firm's total. Easy-to-calculate (sales value) is not proof of cause.

### 4. Load-bearing capacity

A strong product can "carry" more overhead while a new one grows (e.g., cigarettes funding new FMCG brands). That is a **strategic subsidy**, not real consumption. Fine short term — but long term **all costs must be recovered**, and managers paid on product profit may push back.

### 5. Colorscope — the case setup

```mermaid
flowchart LR
  O["Customer order"] --> P["Job prep"] --> S["Scanning"] --> A["Assembly"] --> OU["Output"] --> Q["Quality control"] --> C["Customer"]
  Q -. "error → redo" .-> A
```

| Clue | Number | Why it matters |
|---|---|---|
| Firm margin | 15,200 ÷ 315,200 = **4.82%** | Very thin |
| Job 605 | 50,000 ÷ 128 pages = **390.6/page** | Lowest price, very high hours |
| Idle labour | **249 hrs ≈ 10%** of capacity | Paid but unused |
| Rework | 99 hrs customer + 74 hrs in-house | Already **inside** job hours — never add twice |

**Plan for Session 3:** Resources → 5 workstations → jobs (materials go straight to jobs).

**Memory hook:** *Allocation moves cost around; it doesn't make it disappear.*

*Full notes start below.* ↓

---

:::info[Priority Map — What to Focus On]
**Must Know:** Fixed versus variable cost **in total**; why this differs from direct versus indirect; the cost-determination sequence; allocation bases and cause-effect logic; the two-stage **resources → activities → jobs** map.

**Important:** The two-product allocation example; load-bearing capacity versus resource consumption; over/undercosting and pricing; Colorscope's firm-level margin, comparable job measures, rework and idle capacity.

**Context:** Samosas and bread pakoras, a student's ITC allocation example, service-project cross-subsidy, equipment and aftermarket economics, and the limits of a small firm's data systems.

Priorities support revision, not predictions about the examination.
:::

## The Opening Scene: One Pizza, Two Pizzas, the Same Rent

The class resumes the three classification lenses from [Session 1](session-01.md).

Functionality helps locate responsibility. Traceability helps determine the cost of a particular object. Now the question becomes:

**What changes when the level of activity changes?**

One pizza uses 100 grams of flour in the instructor's illustration. Two pizzas use 200 grams.

But a monthly shop rent of 20,000 remains 20,000 whether the shop produces one pizza or two.

The examples are deliberately simple. They establish a shared vocabulary before the class starts allocating more complicated costs.

---

## Part 1: Fixed and Variable Are Statements About Cost Behaviour

:::danger[Must Know — Fixed Versus Variable Cost]
| Type | Meaning in the session | Pizza illustration |
|---|---|---|
| **Fixed cost** | Remains unchanged **in total**, for a given period, despite changes in the related activity level | Monthly rent of 20,000 |
| **Variable cost** | Changes **in total** in proportion to the related activity level | Flour used as the number of pizzas increases |

Always identify the **time period** and the **activity** being discussed.
:::

### Total cost versus cost per unit

The instructor's wording “in total” matters.

In the rent illustration:

- At one pizza, allocating the whole month's rent to that single unit gives 20,000 per pizza.
- At two pizzas, the same total rent gives 10,000 per pizza.

The total fixed cost has not fallen. It has been spread across more units.

For the flour example, doubling production doubles total flour consumption while the assumed flour requirement **per pizza** remains unchanged.

These are arithmetic implications of the lecture's illustration, not realistic operating volumes for a pizza business.

### Do not merge two separate classifications

**Direct/indirect asks:** Can I trace the cost to this object?

**Fixed/variable asks:** How does the cost behave when this activity changes?

Rent can be fixed with respect to production volume yet indirect to an individual pizza. Calling it fixed does not settle how it should be allocated across products.

### Why managers care

The instructor connects this distinction to:

- **Unit economics:** what producing a unit requires.
- **Operating leverage:** the firm's fixed-versus-variable cost structure and its implications.
- **Break-even:** whether revenue covers the costs.
- **Cost-volume-profit analysis:** how volume, cost and profit interact.

These concepts are introduced here; detailed operating-leverage and CVP calculations are not worked in this recording.

**Exam takeaway:** Do not invent a break-even quantity when selling price and variable cost per unit have not been supplied.

---

## Part 2: Cost Determination Is a Sequence, Not a Guess

The instructor lays out the process:

1. **Choose the cost object** whose cost is needed.
2. **Assign the direct costs** that can be traced to it.
3. **Identify the remaining relevant cost pools**, including overheads.
4. **Choose defensible drivers or allocation bases** for those pools.
5. **Allocate the costs** and interpret what the result means.

Larger organisations may require several allocation layers: head office, region, department and then product or project.

Today's case uses two stages to make the underlying logic manageable.

### The samosa and bread-pakora problem

If a business sells only samosas, that single product ultimately has to support the business's costs.

Add bread pakoras made in the same frying arrangement, and allocation becomes less obvious.

Now the manager may need to consider frying time, oil consumption and other differences in how the products use resources.

**Important:** Adding another product changes the information needed to understand each product's economics.

### Why determine full costs?

The instructor links costing to pricing and long-term cost recovery.

This does not mean price is mechanically equal to cost plus a fixed markup. The class explicitly discusses a relationship between cost and price without assuming one universal linear rule.

Cost information informs pricing; customers, competition and strategy also influence the decision.

---

## Part 3: Two Products, One Overhead Pool, Several Possible Answers

The instructor gives a small numerical example.

| Item | Product A | Product B |
|---|---:|---:|
| Production volume | 1,000 units | 1,000 units |
| Selling price per unit | 10 | 20 |
| Sales value | 10,000 | 20,000 |
| Total direct materials | 1,000 | 6,000 |
| Total direct labour | 4,000 | 4,000 |

There is also a **common overhead pool of 10,000** to allocate.

The class considers sales value, direct labour and direct materials as possible bases.

### Worked comparison

*The following arithmetic is calculated from the lecture inputs to make the alternatives explicit.*

**Allocation rule:** Product's overhead = 10,000 × product's share of the chosen base.

| Basis | A's share | A's overhead | B's overhead |
|---|---:|---:|---:|
| Sales value | 10,000 / 30,000 = 1/3 | 3,333.33 | 6,666.67 |
| Direct labour | 4,000 / 8,000 = 1/2 | 5,000.00 | 5,000.00 |
| Direct materials | 1,000 / 7,000 = 1/7 | 1,428.57 | 8,571.43 |

A's direct costs are 5,000. B's direct costs are 10,000.

| Basis | A's profit after allocated overhead | B's profit after allocated overhead | Combined profit |
|---|---:|---:|---:|
| Sales value | 1,666.67 | 7,333.33 | 9,000 |
| Direct labour | 0.00 | 9,000.00 | 9,000 |
| Direct materials | 3,571.43 | 5,428.57 | 9,000 |

**Check:** Total sales 30,000 − direct costs 15,000 − overhead 10,000 = **9,000**.

:::tip[Must Know — Allocation Changes the Picture, Not the Total]
Changing the allocation basis changes **where the common cost appears**.

It does not, by itself, change the firm's total cost or total profit.

A product can look more or less profitable because of the allocation rule, even before anything changes operationally.
:::

### The real question is not “which column looks nicest?”

The class asks what the overhead represents and which product actually drives it.

Direct labour may be defensible for a labour-related pool. Direct material value may be useful for a pool linked to material handling or consumption. Without knowing the pool's composition, neither is automatically the correct answer.

Sales value is easy to obtain, but ease of calculation is not proof that revenue causes the expense.

---

## Part 4: Load-Bearing Capacity Is a Strategic Argument

Students argue that a successful product may be able to absorb more overhead while a new product is being established.

The instructor calls this **load-bearing capacity**.

It is an argument about the product's ability to support the portfolio, not necessarily a measurement of the resources it physically consumes.

### Examples offered in class

- A student describes ITC allocating substantial overhead to its established cigarette business while developing newer FMCG brands.
- Another describes low-margin support work that creates opportunities for higher-margin implementation or enhancement projects.
- An equipment-industry participant describes competitive initial equipment sales followed by service and aftermarket business.

These are **participants' illustrations**, not independently verified company accounting policies.

### Tactical and strategic perspectives

The instructor emphasises both:

- **Short-term:** establish business, win a customer or support a new product.
- **Long-term:** ensure the organisation's costs are recovered and its portfolio remains sustainable.

The important constraint is that the firm is **not forgetting the costs**. It is deciding where they appear internally and how to use that information.

### A student's objection is worth retaining

If overhead is moved away from a new product, does management lose sight of its true economics?

The instructor does not reject this concern. She recommends comparing scenarios rather than treating one allocation as the only possible answer.

**Exam takeaway:** Distinguish a transparent strategic subsidy from an unsupported claim that the subsidised product consumes fewer resources.

---

## Part 5: Why Allocation Becomes a People Problem

Suppose a product manager's incentive depends on reported product profit.

The successful product is then charged more common overhead because it can “bear” the load.

That manager may object: the allocation lowers the measured result and the team's reward.

This links costing to:

- Performance measurement.
- Responsibility and controllability.
- Incentive design.
- Communication and agreement inside the firm.

**Important:** An allocation can be numerically tidy but behaviourally problematic.

Overcosting or undercosting may also contribute to inappropriate pricing when management relies on the distorted cost figure.

---

## Part 6: Colorscope — A Strong Craft Business Meets a Changed Market

The case protagonist is **Andrew Cha**, founder of Colorscope, a pre-press and graphic-arts business.

Its work occurs before a catalogue or similar item goes to final printing.

Cha's strengths include technical craftsmanship, customer relationships, industry reputation, skilled cross-trained workers and historically specialised equipment.

### The new reality

The class identifies:

- Greater competition.
- Easier and cheaper access to technology.
- Software reducing some of the earlier craft advantage.
- Customers finding cheaper alternatives or bringing work in-house.
- Dependence on large customers.
- Pressure on prices and margins.

The instructor asks the class to help Cha with **pricing, operating efficiency and employee incentives**, within the larger question of survival and strategy.

*Source caution: the spoken founding dates, anniversary and later historical dates do not align cleanly. The operational analysis below uses the June data discussed in class without attempting to repair the case's chronology.*

### The workflow

**Customer order → job preparation → scanning → assembly → output → quality control → customer.**

An error can send work back through earlier stages.

Each order is treated as a **job** because its requirements and resource consumption can differ.

The five operating workstations become the activity-level cost pools.

### Small-business realism matters

The workers are cross-trained and know the processes, but the documentation is not highly formalised.

The business does not have unlimited resources for sophisticated data capture.

Labour hours are especially useful because payroll already requires recording them.

**Practical takeaway:** Propose a costing system this firm can actually operate, not an ideal system that ignores its constraints.

---

## Part 7: Read the Exhibits Before Allocating Anything

### Exhibit 1: pages and revenue

Jobs range from **8 to 128 pages**. Revenue per page ranges approximately from **390 to 750**.

Job **605** has 128 pages and revenue of 50,000:

**Revenue per page = 50,000 / 128 = 390.625.**

It sits near the bottom of the observed per-page revenue range.

The discussion quotes an average of approximately 578.34 per page, but does not clearly establish whether it is an unweighted mean of job rates or an aggregate revenue-to-pages ratio. Do not assume the two measures are interchangeable.

Repeated 32-page jobs, and two eight-page jobs, give the class useful comparisons. Similar page counts do not guarantee similar prices or costs.

### Firm-level profitability

| Item | Amount |
|---|---:|
| Revenue | 315,200 |
| Direct materials | 75,000 |
| Other costs | 225,000 |
| Profit | **15,200** |

**Profit margin = 15,200 / 315,200 × 100 ≈ 4.82%.**

The class describes the margin as thin. The instructor also asks for an industry benchmark before making a definitive relative-performance judgement.

### Exhibits 2 and 3: time, rework and slack

- Job labour hours vary substantially, approximately **40 to 457 hours**.
- Job 605 combines low revenue per page with particularly high time consumption.
- Assembly is the most time-consuming activity and has substantial idle time.
- Total idle labour is **249 hours**, about 10% of the 2,440 available hours used later.
- Customer-initiated rework totals **99 hours**; in-house-error rework totals **74 hours**.
- Not every job requires rework, so the class asks for root-cause comparisons.

**Must Know:** Exhibit 2's job hours already **include rework**. The material figures also include rework materials. Separate rework analysis explains part of existing cost; it must not be added again.

### Exhibits 4 and 5: prepare the allocation

The 225,000 non-material pool contains wages, depreciation, rent and other expenses.

Wages and depreciation are already traced to workstations in the case. Rent and other expenses still need allocation.

The planned map is:

**Stage 1: resources → workstations/activities.**  
**Stage 2: workstations/activities → jobs.**

Materials are separately traced to jobs.

The session ends with this structure ready; [Session 3](session-03.md) performs the allocation and interprets the resulting costs.

---

## Recap and Revision Checklist

- [ ] Define fixed and variable costs in total, with an activity and time period.
- [ ] Distinguish cost behaviour from traceability.
- [ ] Reproduce the two-product allocation comparison and reconcile total profit.
- [ ] Explain why load-bearing capacity differs from causal consumption.
- [ ] Discuss short-term strategy without losing sight of long-term cost recovery.
- [ ] Connect overhead allocation to incentives and pricing.
- [ ] Explain Colorscope's business, workflow and competitive pressures.
- [ ] Calculate the 4.82% firm margin and job 605's revenue per page.
- [ ] Explain why equal page counts are not equal resource consumption.
- [ ] Avoid double-counting rework.
- [ ] Draw resources → activities → jobs.

## Short Practice Q&A

*Original practice prompts based on the lecture.*

**1. Does a fall in fixed cost per unit mean total fixed cost fell?**  
No. More units can spread an unchanged period cost more widely.

**2. Which allocation in the toy example produces the greatest total profit?**  
None. Each distributes the same overhead pool and leaves combined profit at 9,000.

**3. Is revenue share necessarily a causal cost driver?**  
No. It may be convenient or reflect ability to bear cost, but its relationship to resource consumption needs justification.

**4. Why examine job 605 first?**  
It has low revenue per page, high labour consumption and both kinds of rework, making it a useful starting point for diagnosis.

**5. Why not add exhibit 3's rework hours to exhibit 2?**  
They are already included. Adding them again would overstate the job's resource consumption.

**6. What is the next calculation?**  
Allocate resource costs to workstations, calculate workstation rates and apply those rates to each job's workstation hours.

**Previous:** [Session 1](session-01.md) · **Next:** [Session 3](session-03.md) · [Subject overview](index.md)
