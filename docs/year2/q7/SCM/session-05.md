---
sidebar_position: 6
title: "Session 5: Midwest's ABC Rates, Order Profits and Service Menu"
---

# Session 5: Midwest's ABC Rates, Order Profits and Service Menu

*Two customers buy $500 of office supplies. One leaves Midwest with a profit; the other buys a premium service and leaves it with a large loss. The merchandise is similar. The cost of serving the order is not.*

## ⚡ TL;DR — The 5-Minute Version

:::tip[The whole session in one line]
Two orders, both **$500** of merchandise. EDI + commercial shipping + quick payment earns **+$40**. Manual entry + desk delivery + slow payment loses **−$253**. Gross margin misleads — **cost-to-serve** tells the truth.
:::

### 1. The rate card (remember "54 · 35 · 75")

| Activity | Rate | How it's built |
|---|---|---|
| Warehouse | **$54 / carton** | $4.32M ÷ 80,000 cartons |
| Order entry | **$35 / operator-hour** | $840,000 ÷ 24,000 hrs |
| → Manual setup | $5.25 / order | 9 min = 0.15 hr |
| → Manual line item | $2.625 / line | 4.5 min = 0.075 hr |
| → EDI validation | $3.50 / order | 6 min = 0.10 hr |
| Commercial shipping | **$6 / carton** | $450,000 ÷ 75,000 |
| Desktop delivery | **$75 / driver-hour** | $450,000 ÷ 6,000 hrs |
| Credit financing | 1% of price / month | Borrowed to fund receivables |

⚠️ Minutes are not decimal hours: **9 min = 0.15 hr**, not 0.09.

### 2. Order 1 vs Order 2

| | Order 1 | Order 2 |
|---|---|---|
| Service | EDI + commercial, 1-month credit | Manual + 4-hr desk delivery, 4-month credit |
| Gross margin | $110 | **$134** (looks better) |
| Cost-to-serve | $69.60 | **$387.24** |
| **Order result** | **+$40.40** | **−$253.24** |

```mermaid
pie showData
  title "Where Order 2's $387 cost-to-serve goes"
  "Desktop delivery (4 hrs × $75)" : 300
  "Warehouse (1 carton)" : 54
  "Credit financing (4 months)" : 25.36
  "Manual order entry" : 7.88
```

The desk-delivery price premium is only **$24**, but delivery costs **$300**.

### 3. Pick the driver that captures the difference

- Desktop delivery by **time**, not cartons ($90 avg) or deliveries ($225 avg) — a far site takes longer than a near one.
- **Bigger orders help** when cost is per trip: 10 cartons in the same 4 hrs = $30/carton.
- **Credit cost does not shrink** with size — it grows with order value × months.

### 4. What Midwest should do — menu pricing 🍕

```mermaid
flowchart LR
  B["Base price<br/>product + standard service"] --> P1["+ Desktop delivery"]
  B --> P2["+ Expedited order"]
  B --> P3["+ Longer credit"]
  B --> M1["− Self-pickup"]
  B --> M2["− EDI ordering"]
```

Like pizza toppings: the customer picks services and pays for what they use. Also: club nearby deliveries, set minimum order sizes, negotiate supplier credit.

### 5. Three honesty checks on ABC

1. **Freed capacity ≠ cash saved** — salaried operators are still paid unless redeployed.
2. **General and selling costs weren't allocated** — the order result isn't full net profit.
3. **Costing has a cost** — use ABC when variety is high, overhead is large and decisions depend on it.

*Activity-based costing is not inventory "ABC analysis".*

**Memory hook:** *Which activity? How much? How long until payment?*

*Full notes start below.* ↓

---

:::info[Priority Map — What to Focus On]
**Must Know:** Activity rates with units; manual setup versus line-item entry versus EDI validation; commercial freight versus time-driven desktop delivery; the complete calculations for **Orders 1 and 2**; financing receivables; gross margin versus order-level profitability.

**Important:** Scaling and fixed-per-order activities; realistic warehouse drivers; menu-based pricing; customer and supplier credit terms; freed capacity versus actual savings; when ABC is worth its cost.

**Context:** Campus delivery locations; clubbing nearby deliveries; self-pickup; the distinction between activity-based costing and inventory ABC analysis; limits of the five-order snapshot.
:::

## The Opening Scene: The Premium Order That Loses Money

[Session 4](session-04.md) established Midwest's problem: revenue increases, but profits do not.

The firm introduced electronic ordering and desktop delivery to differentiate itself. Its higher desktop-delivery markup looks attractive at the merchandise gross-margin stage.

Today's question is whether that extra revenue covers the extra activities.

The team gathers information from warehouse employees, order-entry operators and delivery drivers. That matters: a cost model becomes useful when it reflects what people actually do.

The analysis is **order-level activity-based costing**, not simply an allocation of the whole income statement by sales.

:::note[Source and Calculation Boundaries]
The transcript sometimes attaches an extra “1” to currency figures. The consistent rates are **$54/carton, $35/hour for order entry, and $75/hour for desktop delivery**, not $154, $135 or $1.75. Calculations below use the stated resource costs and capacity.

Orders 1 and 2 are fully described verbally. The full spreadsheet for Orders 3–5 is displayed in class but not reproduced in the transcript, so their conclusions are explained without inventing a complete numerical table.
:::

---

## Part 1: Start with the Process, Not the Percentage

Midwest has three main processes:

| Process | Service variants | Natural starting point for a driver |
|---|---|---|
| Warehouse handling | Comparable cartons in the case | Cartons |
| Order entry | Manual or EDI | Operator time |
| Shipping | Commercial or desktop | Cartons for commercial; driver time for desktop |

For each process:

1. Identify the cost of supplying the resources.
2. Identify the practical capacity supplied.
3. Divide cost by capacity to obtain a rate.
4. Multiply that rate by an order's consumption.

**Must Know:** choosing a cost driver requires a cause-and-effect argument. A readily available number is not necessarily the best number.

### Warehouse recap

`($2,570,000 − $250,000 + $2,000,000) ÷ 80,000 = $54 per carton`.

The $250,000 removed is driver compensation, which belongs to desktop delivery.

This warehouse rate assumes broadly comparable handling and turnover.

---

## Part 2: What the Simple Warehouse Model Leaves Out

The professor asks the class to imagine a real warehouse rather than a case's simplified process.

One carton may occupy more space, require specialised handling, or remain in storage longer than another.

### Variations raised in class

- **Size, weight and volume:** a large carton consumes more physical capacity.
- **Fragility and protection:** some goods require more careful handling.
- **Shelf life and damage risk:** storage and preservation requirements differ.
- **Storage location:** reaching a distant aisle or high shelf takes more effort.
- **Workload patterns:** staffing requirements change across shifts and times of day.
- **Duration in storage:** similar incoming quantities do not imply similar space usage over time.
- **Insurance and related costs:** resource requirements can differ with risk and value.
- **Break-pack work:** opening a carton to fulfil part of an order adds handling.

“Break-pack” means the warehouse cannot simply receive one sealed carton and send the same carton onward. It must split, pick, retain and perhaps repack its contents.

### How to extend the model

The lecture proposes separating warehouse subprocesses, for example:

| Subprocess | Possible measurement |
|---|---|
| Supply storage space | Cubic metres × days |
| Handle, pick or repack goods | Warehouse labour time |

A cost per **cubic metre per day** captures both the three-dimensional space and the time it is occupied.

Inbound delivery from manufacturers may also be a separate process. It should not be silently inserted into warehouse handling when the case does not provide that information.

**Exam takeaway:** identify which assumption fails, then propose a better driver. Do not merely list more costs.

---

## Part 3: Order Entry — One Hourly Rate, Three Activities

Order-entry resources cost **$840,000**.

There are **16 operators**, each supplying **1,500 hours per year**.

`Capacity = 16 × 1,500 = 24,000 hours`.

`Cost rate = $840,000 ÷ 24,000 = $35 per operator-hour`.

Now convert each activity's time into cost:

| Activity | Time per activity | Calculation | Cost rate |
|---|---|---|---|
| Set up basic details of a manual order | 9 minutes = 0.15 hours | $35 × 0.15 | **$5.25 per manual order** |
| Enter one manual line item | 4.5 minutes = 0.075 hours | $35 × 0.075 | **$2.625 per line item** |
| Validate an EDI order | 6 minutes = 0.10 hours | $35 × 0.10 | **$3.50 per EDI order** |

### Do not confuse the denominators

Manual setup is incurred **once per order**. Line-item entry is incurred **once per line item**.

Therefore `manual entry cost = $5.25 + ($2.625 × number of line items)`.

An EDI order receives the validation cost in this model, not the manual setup and line-entry costs as well.

For a manual order with ten line items, entry cost is `$5.25 + 10 × $2.625 = $31.50`.

That ten-line calculation is a direct application of the lecture's rates.

:::danger[Must Know — Minutes Are Not Decimal Hours]
Nine minutes is `9 ÷ 60 = 0.15 hours`, not 0.09 hours. Keep the rate and activity measure in the same unit before multiplying.
:::

### How could order-entry assumptions fail?

The case treats operators and comparable activities as similar.

Real work may vary with:

- Product complexity and special handling information.
- Operator efficiency.
- Customer revisions to quantities or line items.
- Requests to expedite an existing order.
- Errors requiring correction or work to be repeated downstream.

A changed order can affect warehouse and delivery work, not just data entry. As in ColorScope, identifying that cascade may justify an earlier control point.

---

## Part 4: Commercial Shipping — Pay by the Carton

Commercial freight costs **$450,000** for **75,000 cartons**.

`Commercial shipping rate = $450,000 ÷ 75,000 = $6 per carton`.

Under the case assumptions, the carrier's charges are driven by cartons rather than the time Midwest's own staff spend delivering them.

The lecture compares this with a standard-box campus-to-home shipping service: the customer fills the box and pays an amount per box.

Actual carriers may charge differently by weight, destination or other conditions. The $6 rate is the **case's simplified relationship**, not a universal freight rule.

---

## Part 5: Desktop Delivery — Follow the Driver's Time

Desktop delivery uses in-house resources:

| Resource | Annual cost |
|---|---|
| Truck-driver compensation | $250,000 |
| Delivery-truck expenses | $200,000 |
| **Total** | **$450,000** |

Four drivers provide `4 × 1,500 = 6,000 hours`.

`Desktop delivery rate = $450,000 ÷ 6,000 = $75 per hour`.

The total happens to equal commercial freight cost. That coincidence does not make the activities or allocation bases identical.

### Why not use cartons or orders?

The case also gives approximately **5,000 desktop cartons** and **2,000 desktop deliveries**.

Those bases would produce averages of `$90 per carton` or `$225 per delivery`.

But they conceal an important difference: **some deliveries consume much more driver time than others**.

One carton delivered to a nearby office and one carton delivered to a distant site do not necessarily require equal effort.

Even within a customer's site, cartons may go to different rooms or floors.

Using time captures these differences better when order-level time information is available.

:::tip[Driver Selection — Explain the Choice]
Reject a carton or order average because it hides delivery-effort variation. Prefer time because the case supplies time consumed by each order and the resources supply driver-hours.
:::

The driver is not chosen merely because the service is in-house. **Resource use, service variation and available evidence together justify it.**

---

## Part 6: The Rate Card Before We Cost the Orders

| Activity | Rate |
|---|---|
| Warehouse processing | $54/carton |
| Commercial shipping | $6/carton |
| Desktop delivery | $75/hour |
| Manual-order setup | $5.25/order |
| Manual line-item entry | $2.625/line |
| EDI validation | $3.50/order |
| Financing receivables | 1% of receivable per month |

The financing cost is separate from warehouse, entry and delivery.

Midwest has borrowed to support the credit extended to customers. An order that pays slowly consumes financing resources for longer.

For this case, `receivable cost = order selling price × 1% × months outstanding`.

This is a simple monthly charge as used in class, not a compounded-interest calculation.

---

## Worked Orders: Same Acquisition Cost, Different Economics

Both Orders 1 and 2 have a **$500 acquisition cost** and one carton.

Order 1 is **EDI + commercial shipping**, with a one-month payment period.

Order 2 is **manual + desktop delivery**, with one line item, four delivery hours, and a four-month payment period.

### Complete comparison

| Item | Order 1 | Order 2 |
|---|---:|---:|
| Selling price | $610.00 | $634.00 |
| Acquisition cost | $500.00 | $500.00 |
| **Merchandise gross margin** | **$110.00** | **$134.00** |
| Warehouse | 1 × $54 = $54.00 | 1 × $54 = $54.00 |
| Commercial shipping | 1 × $6 = $6.00 | $0 |
| Desktop delivery | $0 | 4 × $75 = $300.00 |
| Manual setup | $0 | $5.25 |
| Manual line entry | $0 | 1 × $2.625 = $2.625 |
| EDI validation | $3.50 | $0 |
| Receivable financing | $610 × 1% × 1 = $6.10 | $634 × 1% × 4 = $25.36 |
| **Assigned service and financing costs** | **$69.60** | **$387.235** |
| **Order result before unallocated general/selling expense** | **$40.40** | **−$253.235** |
| **Result ÷ selling price** | **6.62%** | **−39.94%** |

Rounded to cents, Order 2's costs are **$387.24** and its loss is **$253.24**. Keep the $2.625 line-entry rate unrounded during the calculation.

### Why the higher gross margin fails

Desktop delivery adds only **$24** to the selling price relative to Order 1.

The delivery activity alone costs **$300**, compared with $6 for commercial shipping. Longer credit also adds financing cost.

The gross margin therefore gives the wrong impression if treated as the final profitability measure.

**Must Know:** an attractive merchandise markup does not establish an attractive cost-to-serve.

---

## Part 7: Scaling — Why Larger Orders Can Change the Result

The class compares Orders 1 and 3, and Orders 2 and 4.

The larger orders scale up merchandise and carton quantities by about ten times, but **not every service activity scales in the same way**.

### Desktop delivery's large scaling effect

If ten cartons can be delivered in the same four hours, the $300 delivery charge is spread over ten cartons rather than one.

That is $30 of delivery cost per carton instead of $300.

The lecture reports that the larger desktop order moves into positive profitability under the displayed case data.

This is not proof that every large order is profitable. The delivery time, product margin and credit period still matter.

### Commercial shipping's smaller scaling effect

Warehouse and commercial freight rise with carton count in the simple model.

A fixed-per-order EDI validation charge can be spread across more merchandise, but the saving is relatively small.

### Keep the credit effect separate

Receivable financing is proportional to **selling price × months**.

If order value rises tenfold while payment time stays constant, financing cost also rises tenfold. It is not automatically diluted like a fixed-per-order delivery charge.

The class also compares Orders 3 and 5 to show that credit terms can alter profitability. Without the displayed spreadsheet's full inputs, do not reconstruct their exact totals.

**Practical takeaway:** separate the volume effect, the per-order activity effect, and the credit-period effect.

---

## Part 8: What Should Midwest Do?

The class's recommendations turn cost information into service and commercial choices.

| Problem revealed | Possible response |
|---|---|
| Small orders consume expensive delivery time | Minimum quantities, consolidated orders or differentiated delivery charges |
| Nearby orders generate repeated trips | Schedule and club deliveries; optimise routes |
| Immediate delivery disrupts normal routing | Offer expedited service with a clear extra price |
| Desktop delivery is costly | Offer commercial shipping or self-pickup |
| Manual entry uses more operator time | Educate and encourage customers to use EDI |
| Customers take long credit | Make credit costs visible; consider payment incentives or different terms |
| Financing gap is large | Negotiate supplier credit as well as customer payment terms |

These are proposals, not claims that Midwest has already implemented them.

### Menu-based pricing: the pizza analogy

A pizza has a base price, with additional prices for extra toppings.

Similarly, Midwest can show customers a service menu:

- Product and standard service.
- Delivery options.
- Expedited fulfilment.
- Credit options.
- Self-pickup.

The customer chooses, and the charge reflects the service selected.

This is **menu-based pricing**: make service differences explicit rather than burying them inside a single markup.

It also makes the conversation less arbitrary: customers can change their behaviour to obtain a lower-cost service.

### Credit has two sides

Encouraging early customer payment may reduce financing cost, but a discount also has a cost.

Supplier negotiations may help close the funding gap. The lecture raises supplier credit as an option; it does not establish Midwest's current supplier terms.

The appropriate response is negotiated terms, not simply failing to pay suppliers when due.

---

## Part 9: Three Limits That Keep ABC Honest

### 1. Freed capacity is not automatically cash savings

Moving customers to EDI frees operator time. Salaried operators may still be paid in the short term.

Management should consider redeployment, additional useful work or longer-term capacity adjustments.

**Less activity consumed does not necessarily mean immediate expenditure avoided.**

### 2. General and selling expenses remain unallocated

The lecture explicitly notes that the initial order model does not allocate this income-statement line.

There is insufficient information to confidently choose a driver.

Customer acquisition and key-account management, for example, may belong more naturally to a **customer-level** cost object than to a single order.

Do not call the calculated order result the company's fully allocated net profit.

### 3. There is a cost to costing

ABC is most useful when:

- Activities and service demands are diverse.
- Overhead pools are material.
- Margins and decisions are sensitive to cost differences.

If activities are homogeneous, a simpler average may be adequate. If a cost pool is immaterial to the decision, elaborate measurement may not justify its expense.

The high-margin luxury example illustrates lower decision sensitivity, not a rule that high-margin businesses never need cost analysis.

---

## Q&A Gems and Common Confusions

**Is this inventory ABC analysis?** No. Here ABC means **activity-based costing**, not classification of inventory into A, B and C groups.

**Does an order snapshot establish customer profitability?** No. Customer-level analysis may require repeat-order history, acquisition/support costs, payment patterns and future expectations.

**Is the model dynamic?** No. The five-order case is a simplified snapshot. Real demand, costs and service conditions change over time.

**How do I justify a driver in an answer?** Explain what causes resource consumption, compare alternative bases, and state which available measure captures that variation best.

---

## Recap and Revision Checklist

- [ ] Reconstruct all six operational rates and their units.
- [ ] Convert 9, 4.5 and 6 minutes into hours correctly.
- [ ] Distinguish per-order setup from per-line entry.
- [ ] Explain why desktop delivery uses time rather than a broad carton average.
- [ ] Calculate Orders 1 and 2, including receivable financing.
- [ ] Explain the $24 price premium versus $300 delivery cost.
- [ ] Separate scaling benefits from changes in credit terms.
- [ ] Suggest service menus, consolidation and credit-term responses.
- [ ] Explain why EDI migration may free time without saving cash immediately.
- [ ] Identify unallocated general/selling expenses and the model's boundaries.
- [ ] Distinguish activity-based costing from inventory ABC analysis.

## Practice Questions and Short Answers

*These questions are original revision practice.*

**1. What does a manual order with four line items cost to enter?** `$5.25 + 4 × $2.625 = $15.75`.

**2. What is the case cost of a two-hour desktop delivery?** `2 × $75 = $150`, before warehouse, entry and financing costs.

**3. Why is Order 2 loss-making despite its higher gross margin?** Time-intensive delivery and longer credit more than consume the extra merchandise margin.

**4. A $1,000 receivable remains outstanding for three months. What is its case financing charge?** `$1,000 × 1% × 3 = $30`.

**5. Should every general/selling cost be divided by cartons?** Not automatically. Determine its cause and appropriate cost object; the available carton count may be a weak proxy.

:::tip[Last-Minute Memory Hook]
**“54, 35, 75”**: warehouse dollars per carton, entry dollars per hour, delivery dollars per hour. Then ask **which activity, how much, and how long until payment?**
:::

Continue to [Session 6](session-06.md) or return to the [subject overview](index.md).
