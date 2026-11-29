---
sidebar_position: 9
title: "Session 8: Ice Cream Product Mix, Pricing Floors and Pricing Strategy"
---

# Session 8: Ice Cream Product Mix, Pricing Floors and Pricing Strategy

*The 50 g cone is the messy product, the crowd-puller, and the best contribution per kg. Cutting its price looks clever until the kids do the arithmetic against the 100 g cone.*

## ⚡ TL;DR — The Session in Plain English

:::tip[In one line]
When several products are sold together, the goal is the highest **total contribution of the whole mix**, not of one product. One product's price is boxed in by its own variable cost below and by its neighbouring sizes beside it, and break-even uses a **weighted contribution per kg**.
:::

### The story of this class

[Session 7](session-07.md) ended with two experts disagreeing. Frank's simple markup said the 50 g cone was his best product. Banerjee's ABC said it was a loser, because the messy little cone gets a big share of counter and cashier effort. Banerjee also showed Frank *was* making money — he had just been taking cash out of the box without recording it.

Both were asking "does each price recover **all** costs?" This class steps back to the short-run question: does each product at least cover its **variable cost**, and what does it add to the pool that pays fixed cost? It then tests 50 g price changes, finds two price floors, works a whole-mix break-even, hears ideas for Frank, and ends with a tour of pricing strategy.

### 1. Why switch from full cost to contribution?

The pen logic from [Session 6](session-06.md) carries over: whatever each unit leaves after variable cost first pays down fixed cost, then becomes profit. So a positive contribution is good news.

| Cost type | In the parlour |
|---|---|
| Variable | Ice cream, melting loss, container |
| Fixed | Salary, counter staff, rent, electricity, miscellaneous |

What is new: Session 6 had **one** product; the parlour sells **five sizes**. We are now in a **product-mix** world.

**Compare per kg, not per unit.** A 50 g cone and a 1 kg pack can't be compared per piece. Convert everything to kilograms: 1 kg = `1,000 ÷ 50 = 20` cones. For the 50 g cone at ₹0.80 with variable cost ₹0.705:

- Contribution per cone = `₹0.80 − ₹0.705 = ₹0.095`.
- Contribution per kg = `₹0.095 × 20 = ₹1.90`.

Every size has a positive contribution, and the 50 g cone has the **highest per kg** — Frank's gut feel was right, even though full-cost ABC says the opposite.

**From per kg to totals.** The 50 g cone sold about 234 kg: `234 × ₹1.90 = ₹444.6`, which the lecture rounds to **₹444**. All five sizes together give **₹2,926** of contribution. Fixed cost, excluding Frank's own ₹462 withdrawal, is `₹1,980 − ₹462 = ₹1,518`. That leaves `₹2,926 − ₹1,518 = ₹1,408` for Frank. At the mix level, things look under control.

**The objective:** maximise **total contribution at the product-mix level**. If you drop or reprice a product, the fixed cost still has to be paid by what's left. Why not just sell more 50 g cones? Mathematically yes — but sizes depend on each other.

### 2. Two floors for the 50 g cone

Before testing price changes, find the lowest sensible price.

- **Variable-cost floor: ₹0.705.** Below this, every cone sold has a negative contribution. A student proposed it; the professor agreed.
- **Practical floor: ₹0.75.** The next size up, 100 g, sells at ₹1.50, and 100 g is two 50 g cones. `₹1.50 ÷ 2 = ₹0.75`. Price the 50 g cone below ₹0.75 and buying two small cones becomes cheaper than one 100 g cone. Customers switch, and the small size eats the bigger size's sales. That is **cannibalisation**.

So the practical floor comes not from cost but from **similar products priced against each other**. Example trap: ₹0.72 is above variable cost and gives a positive contribution, but it is below ₹0.75, so it would cannibalise the 100 g cone.

### 3. The price-volume schedule

Now test prices. The yardstick: how many kg must the 50 g cone sell to keep earning the same **₹444** of contribution?

**Price cut to ₹0.75:** contribution `₹0.75 − ₹0.705 = ₹0.045` per cone, × 20 = **₹0.90 per kg**. Volume needed = `₹444 ÷ ₹0.90 ≈ 493 kg`, about 9,860 cones — more than **double** today's 234 kg (about 4,680 cones).

**Price rise to ₹0.90** (Banerjee's suggestion): contribution `₹0.90 − ₹0.705 = ₹0.195` per cone, × 20 = **₹3.90 per kg**. Volume needed = `₹444 ÷ ₹3.90 ≈ 113.8 kg`, taken as **113 kg**, about 2,260 cones — less than half of today.

| 50 g price | Contribution per cone | Per kg | kg to keep ₹444 | About cones |
|---|---:|---:|---:|---:|
| ₹0.75 | ₹0.045 | ₹0.90 | 493 | 9,860 |
| ₹0.80 (now) | ₹0.095 | ₹1.90 | 234 | 4,680 |
| ₹0.90 | ₹0.195 | ₹3.90 | 113 | 2,260 |

(The lecture says "4,500 plus" cones today; 4,680 is `234 × 20`.)

**The catch: the number is not the decision.** On paper ₹0.90 looks great — same money from half the cones. But would the class be happy selling only 2,260 cones? No. Fewer small cones means fewer children walking in, and fewer parents buying big packs with them. Cannibalisation and cross-dependency make the forecast uncertain, and the decision is about the **mix**, not one cone.

Could Excel Solver find the best mix? The objective is right, but a mathematical optimum may demand unrealistic 50 g sales. **Pricing is part science, part art.**

### 4. Break-even and target profit for a mix

Same formula as the pens, but using a **weighted contribution per kg** at the current mix.

- **Weighted contribution** = `₹2,926 ÷ 2,000 kg = ₹1.463 per kg` (lecture writes ₹1.46).
- **Break-even** = `₹1,518 ÷ ₹1.463 ≈ 1,038 kg` (about 1,040 kg with the rounded ₹1.46).
- April sales: **2,000 kg**. Margin of safety ≈ `2,000 − 1,038 = 962 kg`, about 48% of April.
- Check: `2,000 × ₹1.463 − ₹1,518 = ₹1,408`, matching section 1.

April was the first month, early summer, and Frank expected **3,000 kg** — no need to panic.

**Target profit of ₹2,000:** `(fixed cost + target) ÷ weighted contribution = (₹1,518 + ₹2,000) ÷ ₹1.46 ≈ 2,410 kg` (about 2,405 kg unrounded). **Trap:** dividing just the ₹2,000 by 1.46 gives about 1,370 kg, which is wrong — fixed cost must be covered first. At 2,000 kg Frank is close to his ₹2,000 and well above break-even, so his gut feel seems to be working; he need not follow Banerjee too closely. Taxes weren't worked.

**Big caveat:** the weighted ₹1.463 holds only for **today's mix**. Change the mix of sizes and the weighted contribution — and the break-even — changes too.

*(A derived extension, not in the lecture: at Frank's expected 3,000 kg with the same mix, profit would be `3,000 × ₹1.463 − ₹1,518 = ₹2,871`.)*

### 5. What should Frank do? The class's ideas

The professor's benchmark for any idea: **total contribution at the mix level must end up higher than today.**

- **Keep all five sizes, follow demand** — a full range is a complete offering.
- **Drop the 100 g cone** to free the 50 g price. But 100 g also has positive contribution. A classmate showed the cost: 100 g has 2,200 orders and 313 kg, so replacing it would need roughly 4,400 more 50 g sales on a base of about 3,640 — more of the messy product. Be very careful dropping a positive-contribution product.
- **Differentiate:** colourful flavours, spreads, play equipment — useful when "ice cream is ice cream".
- **Bundles and combos** (e.g. one-plus-one) can shift the **sales mix** favourably without eroding other sizes.
- **Nearest-neighbour pricing:** customers compare adjacent sizes, not full price lists. The 500 g pack is ₹7.10 (₹14.2 per kg) while the 1 kg pack is ₹14.10 — almost no reason to upsize. Raising 500 g to about ₹7.5–7.6 makes 1 kg look like better value. The professor liked it, with the usual cannibalisation warning.
- **Add a 750 g size** where demand data shows a gap between 500 g and 1 kg.

### 6. Four lessons from the parlour, and is ABC worth it?

1. **Short run vs long run:** in the short run, positive contribution is acceptable — every rupee above variable cost helps pay salary and electricity. In the long run, all costs must be recovered.
2. **Product-mix thinking:** maximise contribution of the products together.
3. **Variable cost sets the short-run floor.** Watch it.
4. **Be practical:** in a non-peak first month Frank covers all costs and makes a profit. Sometimes simple works.

**Does a simple parlour need ABC?** ABC helps when **expenses are large**, **variety is high**, and the benefit beats the cost of collecting data. Ice cream retail is simple. The professor softened "should not" to "be careful": if Frank expands (more flavours, in-house preparation, play areas), better costing pays off, and it depends on whether he runs for three or four months or long term. ABC can be applied to one high-variety unit, and "there is a cost to costing": a product costing ₹10 sold at ₹1,000 won't change its decision if ABC says ₹12. Ask what **incremental information** ABC adds over averaging.

### 7. The economies-of-scale debate

A student noted that in real life bigger packs usually earn more per unit (cars, cola bottles, fridges, garments), yet here contribution per kg *falls* as packs get bigger. Why? Ice cream and melting cost per kg are the same for every size; the difference is the **container**, which is charged per unit and doesn't get cheaper in proportion to size. Suggestion: **renegotiate container cost** with vendors.

Also: "bigger is always better" isn't a rule, and a big bottle selling cheaper per litre is **pricing strategy**, not cost information — don't mix them.

Two students argued a 100 g pack takes less than double the line time of a 50 g pack; the professor asked them to put a specific example on paper. Her points: time is a **driver** for some cost — name the cost first; shared resources need an allocation basis (the Frank-vs-Banerjee fight), dedicated ones can be traced. That part of the transcript is confused, so no figures from it are used.

### 8. Pricing strategy in one place

**Tools so far:** relevant (incremental) cost — the 25,000-pen special order carried no fixed cost; weighted break-even — about 1,038 kg; and **operating leverage** — a 10% volume fall turned the pens' ₹2,150 profit into a ₹23,265 loss.

**Airline last seats:** just before take-off, crew and plane costs are already committed. Only extra fuel and food are incremental, so a cheap fare can still cover relevant cost.

**Floor, ceiling and competition:**

```mermaid
flowchart LR
  F["Costs set the FLOOR<br/>short run: variable<br/>long run: full cost"] --> M["Competitors pull<br/>the price in between"]
  C["Customers set the CEILING<br/>willingness to pay"] --> M
```

A vegetable vendor's market purchase price is her floor; neighbouring vendors and customer comparison cap her price.

| Approach | Idea | Good when | Weakness |
|---|---|---|---|
| Market-based | Price from what the market pays | Short life cycles; prices easy to compare | Doesn't show if cost is recovered |
| Cost-plus | Cost plus a markup | Simple to apply | Long run, may not recover activity costs |

The cost-plus example is Midwest, with markups of 16% and 5%, called "22%": `1.16 × 1.05 = 1.218`, so about 21.8% compounded (a simple sum would be 21%).

Total cost is hard to know: costs span years (R&D), functions (manufacturing to distribution) and come after the price is set (warranty). Non-cost factors include ESG, surge pricing and geography.

**Dumping and predatory pricing** (the professor stresses she is not a legal expert): pricing below full cost to win a market and recover later elsewhere. **Dumping** is exporting spare home capacity at or near — sometimes below — variable cost; regulators compare home and foreign prices and ask whether local producers are harmed. Ride-hailing entry subsidies are hard to prove predatory because that needs a **dominant position**, and share keeps shifting. The key line: **a low price alone is not predatory — the test is market power or harm to competition.**

### 9. "Fixed" cost is fixed only within a range

A student pointed out that if volume jumps from 1,000 to 10,000 units, you may need another machine. Right: fixed cost is fixed only within a **relevant range** and a **time period** (roughly one or two years). Over the very long run everything changes — which is why the long-run rule is to recover all costs. Many real costs are **mixed**, and firms can renegotiate fixed costs into more variable ones over time.

### How it connects

[Session 7](session-07.md) showed contribution rescuing the 50 g cone; this session scales that to the whole **product mix** — floors, weighted break-even and pricing strategy — and closes the ice cream case. The professor says the next two classes ask what to do once cost data exists: **cut, invest or redesign**.

### If you remember only five things

1. Maximise **total contribution of the mix**; drop or reprice only if the whole mix ends up better off.
2. Compare sizes **per kg**: 50 g cone = `₹0.095 × 20 = ₹1.90 per kg`, the highest.
3. Two floors: **₹0.705** (variable cost) and **₹0.75** (half the 100 g price — below it, cannibalisation).
4. Mix break-even = `₹1,518 ÷ (₹2,926 ÷ 2,000) ≈ 1,038 kg`; target volume = (fixed cost **+** target profit) ÷ weighted contribution ≈ 2,405–2,410 kg.
5. Costs set the floor, customers set the ceiling, competitors decide where in between — and a low price is not predatory without market power or harm.

**Memory hook:** *"Floor, floor, mix." Variable cost ₹0.705, neighbouring size ₹0.75, then judge by total contribution of the whole mix.*

*Full notes start below.* ↓

---

:::info[Priority Map — What to Focus On]
**Must Know:** Contribution per unit and per kg; total contribution at the **product-mix level**; weighted contribution per kg; break-even and target-profit volume for a mix; the **variable-cost floor** and the **practical floor** (cannibalisation) for the 50 g cone; the price-volume schedule at 0.75, 0.80 and 0.90.

**Important:** Short-run versus long-run pricing; why a positive-contribution product should not be dropped casually; floor, ceiling and competition; market-based versus cost-plus pricing; when ABC is worth its cost; fixed cost holds only within a relevant range.

**Context:** Frank versus Banerjee rankings; airline last-seat example; vegetable vendor; dumping and predatory pricing; the economies-of-scale debate at the end of class.
:::

## The Opening Scene: Two Experts, Opposite Rankings

[Session 7](session-07.md) left Frank running a new ice cream parlour. His simple method added a markup to the cost of each size and led to prices he was comfortable with because competitors charged similar amounts. After the first month he believed he had no money left.

His friend Banerjee drew an income statement and used **activity-based costing (ABC)**. Two findings stood out:

- Frank *was* making money. He had been withdrawing cash from the cash box without recording it, so the money had gone from the books, not from the business.
- Banerjee ranked the products almost exactly opposite to Frank. The 50 g cone, which Frank thought was his best performer, looked unprofitable once messy handling effort was allocated to it.

The 50 g cone is also the crowd-puller: children come for the small units and the adults with them buy the larger ones.

Both Frank and Banerjee were trying to **recover all costs** in each product's price. This session steps back and asks a different question: in the short run, is each product at least covering its **variable cost**, and what does each product add to the pool that pays the fixed cost?

:::note[Source Notes and Corrections]
The transcript has speech-recognition errors in numbers and in the case name (it appears as several different spellings). The notes use only figures that are internally consistent and recompute them.

- Prices are stated in rupees. Variable cost of a 50 g cone is **₹0.705** (ice cream + melting loss + container), sold at **₹0.80**. The 100 g price is **₹1.50**.
- Fixed cost is **₹1,980**, of which **₹462** is Frank's own withdrawal. Removing it gives **₹1,518** (the transcript once says "1580", but `1,980 − 462 = 1,518`, which is also the figure used in the break-even calculation).
- Total contribution is **₹2,926** on **2,000 kg** sold.
- The 1 kg contribution values are only partly audible ("1.9, 1.6, 1.4 …"). Only the 50 g value of **₹1.9 per kg** is used for calculation; the others are not reconstructed.
- Frank's opening allocation rate ("65.3 paise per kg") and the garbled price list are not used in any calculation here.
- One break-even recap says "1,38 kgs"; the calculated figure is **1,038 kg**.
:::

---

## Part 1: Why Switch from Full Cost to Contribution?

Frank and Banerjee both asked: what price recovers every cost? That is a sensible long-run target.

The lecturer reframes it with the pen logic from [Session 6](session-06.md). If each unit leaves some money after its variable cost, that money first pays down fixed cost and then becomes profit. A positive contribution is therefore good news.

| Cost type | Items in this case |
|---|---|
| Variable | Ice cream, melting loss, container |
| Fixed | Salary, counter staff, rent, electricity, miscellaneous |

The case also marks a change of setting: [Session 6](session-06.md) used a **single product**; the parlour sells **five sizes**, so we are now in a **product-mix world**.

### The unit and per-kg view

Sizes cannot be compared fairly per unit. To compare 50 g with 100 g, everything is converted to a common unit, **kilograms**. One kilogram is `1,000 ÷ 50 = 20` cones of 50 g.

For the 50 g cone at ₹0.80:

`Contribution per unit = 0.80 − 0.705 = ₹0.095`.

`Contribution per kg = 0.095 × 20 = ₹1.90`.

The lecturer observes that every product has a positive contribution, and that the 50 g cone has the **highest contribution per kg**. This supports Frank's gut feel, even though Banerjee's full-cost ABC says the opposite.

### From per kg to total contribution

Products sell in different volumes, so the lecture multiplies contribution per kg by kilograms sold:

- 50 g cone: about **234 kg** sold, so `234 × 1.9 = ₹444.6`, which the lecture rounds to **₹444**.
- Across all five products: total contribution **₹2,926**.
- Fixed cost excluding Frank's withdrawal: **₹1,518**.
- Left for Frank: `2,926 − 1,518 = ₹1,408`.

The conclusion is deliberately modest: at the mix level, things look under control.

:::tip[Must Know — The Objective]
When products are sold together, aim to **maximise total contribution at the product-mix level**, not just the contribution of one product. Drop or reprice any product and the lost contribution still leaves the fixed cost to be paid.
:::

A student asks: if the 50 g cone has the highest contribution per kg, should we simply sell more of it? Mathematically yes, but the product-mix effect also depends on cross-dependencies with other sizes, which the next sections develop.

---

## Part 2: Scenario Analysis — Price Cut or Price Increase?

The lecture applies basic economics: higher price tends to lower demand, lower price tends to raise demand. The 50 g cone is messy and a crowd-puller, so the lecturer tests both directions.

### Step 1: What is the floor?

A student suggests the floor is ₹0.705. The lecturer agrees: at least recover the variable cost, because that is the point where contribution turns positive.

### Step 2: Is there a *practical* floor?

The next size is 100 g, priced at ₹1.50, and `100 g = 50 g × 2`. So:

`1.50 ÷ 2 = ₹0.75`.

If the 50 g cone were priced below ₹0.75, a child (or parent) comparing the two could buy two 50 g cones instead of one 100 g cone and pay less. Customers would switch from the larger to the smaller size. This is **cannibalisation**.

| Floor | Value | Why it exists |
|---|---|---|
| Variable-cost floor | ₹0.705 | Below this, each cone adds a negative contribution |
| Practical floor | ₹0.75 | Below this, the 50 g cone eats the 100 g cone's sales |

**Must Know:** The practical floor comes from similar products priced against each other, not from cost.

### Step 3: What does a price cut to ₹0.75 require?

At ₹0.75:

`Contribution per unit = 0.75 − 0.705 = ₹0.045`.

`Contribution per kg = 0.045 × 20 = ₹0.90`.

To keep the **same ₹444** of contribution from the 50 g cone:

`Required volume = 444 ÷ 0.90 = 493.3 kg`.

`493 kg × 20 ≈ 9,860 cones`.

Today the cone sells about 234 kg, roughly `234 × 20 = 4,680` cones. The cut therefore requires more than **double** the volume (`493 ÷ 234 ≈ 2.1`).

### Step 4: What does a price increase to ₹0.90 allow?

Banerjee recommends repricing the 50 g cone upward, to ₹0.90.

`Contribution per unit = 0.90 − 0.705 = ₹0.195`.

`Contribution per kg = 0.195 × 20 = ₹3.90`.

To keep ₹444:

`Required volume = 444 ÷ 3.90 = 113.8 kg`, which the lecture takes as **113 kg**, about **2,260 cones**.

Higher price means the same contribution from fewer than half the current units. Arithmetically this looks attractive.

### Price-volume schedule

The lecture calls this a simple **price-volume schedule**, which can also be shown to investors or other managers.

| 50 g price | Contribution per unit | Contribution per kg | Volume to keep ₹444 | Approx. cones |
|---|---|---|---|---|
| ₹0.75 | ₹0.045 | ₹0.90 | 493 kg | 9,860 |
| ₹0.80 (current) | ₹0.095 | ₹1.90 | 234 kg | 4,680 |
| ₹0.90 | ₹0.195 | ₹3.90 | 113 kg | 2,260 |

The table uses the stated contribution target of ₹444. Cone counts for ₹0.80 use `234 × 20`; the lecture itself says "4,500 plus".

### The catch: the number is not the decision

The class was asked whether it would be happy at ₹0.90 with only 2,260 cones sold. The answer was **no**. Reasons given:

- Selling fewer 50 g cones reduces the footfall of children and the larger-pack purchases of parents who come with them.
- Cannibalisation and cross-dependency make the forecast uncertain.
- The decision is about the **product mix**, not one product's contribution in isolation.

:::note[Excel Solver Question]
A student asks whether Excel Solver, maximising contribution, would give the right mix. The lecturer agrees that the optimisation objective is to maximise contribution at the mix level, but a mathematical optimum may tell you to sell far more 50 g than is realistic. Then qualitative limits matter: similar products, competition and cross-dependency. **Pricing is a mix of science and art.**
:::

---

## Part 3: Break-Even and Target Profit for a Product Mix

Break-even logic is the same as the XYZ pen: fixed cost divided by contribution. The only change is that contribution is a **weighted contribution per kg** at the current mix.

### Weighted contribution per kg

`Weighted contribution per kg = 2,926 ÷ 2,000 = ₹1.463`, written as **₹1.46** in the lecture.

If the mix of sizes changes, this weighted figure changes too. The result is valid only while the mix is assumed to stay as it is.

### Break-even

`Break-even volume = 1,518 ÷ 1.463 = 1,037.6 kg`, about **1,038 kg**.

Frank sold **2,000 kg** in April.

- Margin of safety: `2,000 − 1,038 = 962 kg`, about 48% of April's volume.
- Check of the headline: `2,000 × 1.463 − 1,518 = ₹1,408`, matching Part 1.

The lecturer asks the class to remember that April is the first month and the **start of the summer season**, and that Frank had expected to sell **3,000 kg**. He should not be too worried at this stage.

:::note[Rounding Check]
Using the rounded `₹1.46`, break-even is `1,518 ÷ 1.46 ≈ 1,040 kg`. Using the unrounded `1.463`, it is about `1,038 kg`. The lecture quotes 1,038 kg.
:::

### Target profit of ₹2,000

Frank has a line of sight to about ₹2,000 of profit. The lecture says "divide by 1.46" and arrives at about **2,410 kg**. That figure is correct only if the fixed cost is also included in the numerator:

`Volume = (fixed cost + target profit) ÷ weighted contribution`.

`= (1,518 + 2,000) ÷ 1.46 = 3,518 ÷ 1.46 ≈ 2,410 kg`.

(With unrounded `1.463`, the answer is about 2,405 kg.) Dividing the target of ₹2,000 alone by 1.46 would give about 1,370 kg, which is wrong.

Frank sold 2,000 kg. He is close to the ₹2,000 profit he wants, and well above break-even. The lecturer concludes that in the first month his gut feel seems to be working and he need not follow Banerjee too closely. Taxes could be added, but were not worked.

### Derived illustration (not in the lecture)

If Frank reached his 3,000 kg expectation at the same mix, contribution would be `3,000 × 1.463 = ₹4,389` and profit `4,389 − 1,518 = ₹2,871`. This is a simple extension of the lecture's method, not a case figure.

---

## Part 4: What Should Frank Do? The Class Discussion

The lecturer first asks for the "weirdest" idea so that the class would speak. Suggestions and the lecturer's responses:

| Suggestion | Lecturer's response |
|---|---|
| Keep all five sizes and be flexible; follow customer demand | Reasonable for a simple market; offering a full range gives a complete offering |
| Drop the 100 g cone so the 50 g price has more freedom | The 100 g cone is also a positive-contribution product. Any change needs a benchmark: the mix should end up **better off** than before |
| A classmate counters with Exhibit 2 data: 100 g has 2,200 orders and 313 kg; shifting them would need about 4,400 more 50 g sales on a base of about 3,640 | The 50 g cone is already the messy product, so more of it is not obviously good. Be very careful before dropping a positive-contribution product |
| Sell everything and match competitors' prices; do no calculations | The lecturer pushes back: Frank is not just another vendor |
| Differentiate with colourful flavours, spreads or play equipment | Accepted as a practical way to attract children when "ice cream is ice cream" |
| Lower the 50 g price to bring in families who buy bigger packs | Possible, but 50 g is messy; consider changing its cost structure or selling more of it differently |
| Bundle or offer combos (the lecturer mentions one-plus-one offers) | Can change the **sales mix** towards a favourable position without eroding other sizes |
| Look at **nearest neighbours** in the price list (50 g and 100 g; 500 g and 1 kg) | Customers compare neighbouring sizes, not full tables |
| Add a 750 g size between 500 g and 1 kg because 1 kg volume is roughly half of the 500 g | Be flexible and add sizes where demand data suggests a gap |

### The nearest-neighbour example

A student notes that the 500 g price is `₹7.10` (that is `₹14.2 per kg`) while the 1 kg price is `₹14.10`, so the large size saves customers almost nothing. Raising the 500 g price to about ₹7.5 or ₹7.6 would make the 1 kg size look like better value, and customers decide quickly rather than computing a spreadsheet.

The lecturer likes the idea but warns again about cannibalisation: sell more of both without eating into the share of the other.

The numbers 7.5 and 7.6 are the transcript's approximate wording ("17 a 7.5 or a 7.6").

:::info[The Student Benchmark Point]
When repricing or dropping a product, the benchmark is the contribution being earned today. A change is justified only if the **total contribution at the product-mix level** is better after it.
:::

---

## Part 5: Four Intuitions from the Parlour Case

The lecturer closes the case with four lessons.

1. **Short-run versus long-run pricing.** In the short run, positive contribution is acceptable: every rupee above variable cost helps pay salary and electricity. In the long run, all costs must be recovered. Frank and Banerjee's full-cost targets are good, but in a month or two, covering variable cost matters first.
2. **Product-mix thinking.** The firm is no longer maximising contribution of one product but of several together.
3. **Variable cost sets the short-term floor.** Keep an eye on it.
4. **Practical perspective.** In a non-peak first month, Frank is covering variable and fixed costs and making a profit. Sometimes simple works.

### Does a simple business need ABC?

ABC is more helpful when **expenses are large**, **variety is high**, and the **benefit exceeds the cost of collecting data**. A parlour buying and selling ice cream is simple, so simple costing may be enough.

In answer to a student, the lecturer softens "should not" to "be careful":

- If Frank expands (multiple flavours, sprinklers, in-house preparation, fancy shops, play areas), fixed costs rise and accurate costing becomes more valuable.
- It also depends on whether the plan is **short-term** (Frank had planned three or four months) or long-term.
- ABC need not be used for the whole organisation; it can be applied to one unit or product line with high variety.
- ABC requires data collection and "has a cost to costing". In high-margin products the extra information may not change the decision (the lecture's example: a product costing ₹10 sold at ₹1,000 whose cost becomes ₹12 under ABC).
- A student suggests ABC is most useful when products have totally different activities, regardless of scale. The lecturer adds that **variety and a large fixed-cost pool** both matter, and asks what **incremental information** ABC would give compared with averaging.
- The lecturer notes that ABC was pitched strongly by consultants from the 2000s to about 2020, but is now used selectively rather than everywhere.

---

## Part 6: The Economies-of-Scale Debate

A student argues that in real businesses, contribution rises as pack size increases (the examples were cars, cola bottles, refrigerators, garments), but here contribution per kg falls from the 50 g cone upward.

The lecturer's points:

- In this case, ice cream and melting loss per kg are the same across sizes. The difference comes from the **container cost**, which depends on the number of units and does not fall in proportion to size.
- In real life, larger packs usually carry a lower unit cost (half-litre versus one-litre plastic cans). Here container cost shows no economies of scale.
- **Suggestion for Frank:** renegotiate the container cost with vendors.
- "Upscaling is always better" cannot be treated as a rule without context: market limits and competitors also matter.
- Price comparisons in the market (for example a larger bottle selling for less per litre) are **pricing strategy**, not cost information. Do not mix the two.
- Short-run contribution looks only at variable cost. Over the long run both variable and fixed costs are covered, and a larger volume spreads fixed cost over more units. Large companies want to recover **full cost**.
- The lecturer accepts a student's point that variable cost reductions often come from negotiating power with suppliers of raw materials, labour or services as volume rises.

### The assembly-line example that stayed unresolved

Two students argue that a 100 g pack takes less than double the line time of a 50 g pack (examples included 2 minutes versus 2 minutes 20 seconds, 1 minute versus 1 minute 15 seconds, a foaming cycle in refrigerators, and a crane of 100 tonnes versus 200 tonnes). They infer that per-unit machine or power cost does not double.

The lecturer cannot follow what is being costed. She asks them to put a **specific example on paper** (which process, which cost, how much to allocate) and discuss it separately.

Useful points she did make:

- Time is a **cost driver** for some cost. First identify which cost.
- If the cost is shared (common costs, one machine, one counter staff) a basis of distribution is needed. This is exactly the Frank versus Banerjee disagreement about whether a messy product should carry more of a fixed cost.
- Dedicated resources and shared resources must be distinguished. A cost entirely for the 50 g line can be traced; a shared cost needs allocation.
- A technological constraint can increase cost per unit as size grows (the crane example), the reverse of economies of scale.

This part of the transcript is confused, so none of its figures are used in the notes.

---

## Part 7: Pricing Strategy Slides

The lecturer then summarises tools used so far, and adds pricing ideas.

### Cost structure as a strategic decision

Firms choose the relative mix of fixed and variable cost (sensitivity analysis in the XYZ pen case) and think in terms of **sales mix** and **weighted contribution**.

### Three tools already used

1. **Relevant (incremental) cost.** In the XYZ pen special order of 25,000 pens, fixed cost was not charged because the base case of 50,000 pens already covered it.
2. **Break-even at weighted contribution.** The parlour breaks even at about 1,038 kg.
3. **Operating leverage.** Fixed cost magnifies both profits and losses. In the pen case, a 10% volume fall turned a small profit (₹2,150) into a loss (₹23,265), as in [Session 6](session-06.md). The transcript says "2,000 plus" and "23,000 plus", consistent with these figures.

### Airline last seats

When the plane is about to leave, crew and aircraft costs are already committed. For the last seats, only extra fuel and food are incremental, so a cheap price can still cover relevant cost.

### Floor, ceiling and competition

| Force | Role |
|---|---|
| Costs | Give a **floor** (variable or full, short-run or long-run) |
| Customers | Willingness to pay gives a **ceiling** |
| Competitors | Pull the price between the floor and ceiling |

Example: a vegetable vendor's purchase price in the market is the floor; next-door vendors and customer comparison limit how high the price can go.

### Short run versus long run

- Short run: recover variable (incremental) cost.
- Long run: recover variable plus fixed cost.
- Cost allocation matters because it shows which products look profitable and which managers promote.

### Market-based versus cost-based pricing

| Approach | Idea | Helpful when | Weakness |
|---|---|---|---|
| Market-based | Price from what the market will pay | Short product life cycle; customers can compare prices easily | Does not by itself show whether cost is recovered |
| Cost-plus | Cost to recover plus markup | Simple to apply | Over the long run may not recover costs commensurate with activities |

The lecturer's cost-plus example is the Midwest case, with markups of 16% and 5%, which she calls "22%" (note: `1.16 × 1.05 = 1.218`, about 21.8%, so 22% is a rounded compounded result, whereas a simple sum would be 21%).

### Challenges in knowing total cost

- Costs span several years (R&D before launch).
- Costs accumulate across functions (manufacturing, advertising, sales, distribution).
- Time gaps: costs such as warranty are incurred after the price is set.

### Non-cost factors

ESG (will customers pay more for green products?), peak-load pricing (the lecturer cites surge pricing in ride apps and rainy-season demand), and pricing across geographies.

### Pricing to win a market: dumping and predatory pricing

The lecturer says she is not a legal expert. The general idea is pricing **below full cost** to win a market, aiming to recover later through other geographies, markets or products.

- **Dumping:** a firm with spare home capacity exports at or near variable cost, sometimes below it. Regulators compare prices in the home market and other markets and ask whether local producers are harmed.
- **E-commerce discounts:** ask who funds the discount (brands often share the cost). Law may limit predatory pricing, for example where foreign investment rules apply.
- **Entry pricing in ride-hailing:** subsidies to riders and drivers. Proving predation is difficult because it requires a **dominant position**, and market share keeps changing. A competition case on this was reportedly unsuccessful because dominance was not shown.
- Cost is internal data, so outsiders look at prices instead.
- **A low price is not always predatory.** The distinction is **market power or harm to existing competition**.

---

## Part 8: Fixed Cost Is Fixed Only Within a Range

A student notes that fixed cost is not really fixed: if volume rises from 1,000 to 10,000 units, another machine may be needed.

The lecturer's answer:

- Fixed cost is fixed within a **relevant range** and over a **time period** (the lecture suggests roughly one or two years).
- Over a very long term everything can change, which is why the long-run rule is to recover **all** costs.
- In real life many costs are **mixed** (some fixed element, some variable).
- Over time a firm can renegotiate and convert fixed costs into something more variable.

---

## Wrap-Up and Next Steps (as said in class)

- The ice cream parlour case is closed.
- Once cost data exists, the question becomes what to do with it: **cut, invest or redesign**. The lecturer says this will be covered in the next two classes.
- More tools are planned for a later session, which she numbers "session 11".
- There is an **in-class assignment**, and the next class meets on **Sunday**.
- The two students' assembly-line point will be taken up outside the main class.

The transcript does not discuss exam format or give exam hints.

---

## Q&A Gems and Common Confusions

**Why is the 50 g cone "good" on contribution but "bad" under ABC?** Contribution per kg (₹1.9, highest) uses variable cost only. Banerjee's ABC adds a share of fixed costs by effort, and the messy 50 g cone gets more.

**Is the break-even for the mix fixed?** No. It assumes the current sales mix. Change the mix and the weighted contribution per kg changes.

**Why not price the 50 g cone at ₹0.72, above variable cost?** It earns a positive contribution but falls below ₹0.75, so customers could buy two 50 g cones instead of one 100 g cone and the 100 g sales would be cannibalised.

**Does a high required volume prove a price cut is wrong?** No, but it shows the size of the demand response needed (more than double at ₹0.75).

**Is ABC always the better costing method?** No. It depends on variety, size of cost pools, data availability and whether the added information changes the decision.

---

## Recap and Revision Checklist

- [ ] Explain why Frank (full-cost markup) and Banerjee (ABC) ranked the products oppositely.
- [ ] Convert a 50 g unit contribution into contribution per kg (`× 20`).
- [ ] Calculate 50 g contribution at 0.75, 0.80 and 0.90 and the volume needed to hold ₹444.
- [ ] Distinguish the variable-cost floor (₹0.705) from the practical floor (₹0.75).
- [ ] Compute weighted contribution (`2,926 ÷ 2,000`) and break-even (`1,518 ÷ 1.463`).
- [ ] Use `(fixed cost + target profit) ÷ contribution` for target volume.
- [ ] Explain why a positive-contribution product should not be dropped without a benchmark.
- [ ] Explain cannibalisation and nearest-neighbour pricing.
- [ ] Contrast short-run and long-run pricing.
- [ ] Explain floor, ceiling and competition.
- [ ] Compare market-based and cost-plus pricing.
- [ ] State when ABC is worth its cost.
- [ ] Explain relevant range for fixed costs.
- [ ] Distinguish low pricing from predatory pricing.

## Practice Questions and Short Answers

*These questions are original revision practice, not predictions of any exam question.*

**1. A 50 g cone is priced at ₹0.80 with variable cost ₹0.705. What is its contribution per kg?** `(0.80 − 0.705) × 20 = ₹1.90`.

**2. If a 100 g cone sells at ₹1.50, below what 50 g price would customers prefer two small cones?** Below `₹1.50 ÷ 2 = ₹0.75`.

**3. A mix earns ₹2,926 contribution on 2,000 kg. Fixed cost is ₹1,518. What is break-even?** Weighted contribution is about ₹1.463 per kg, so break-even is about **1,038 kg**.

**4. What volume gives ₹2,000 profit at the same mix?** `(1,518 + 2,000) ÷ 1.463 ≈ 2,405 kg` (about 2,410 kg with the rounded ₹1.46).

**5. Why can a very high price lead to the wrong decision even when the required unit volume looks small?** Fewer cones may mean fewer children and families, and cross-dependency with other sizes is not captured in the single-product calculation.

**6. A product costs ₹10 and sells for ₹1,000. Will ABC probably change the pricing decision?** Probably not much: even if ABC says ₹12, the margin is still large. This is the lecture's example, not a rule.

:::tip[Last-Minute Memory Hook]
**"Floor, floor, mix."** First floor: variable cost, ₹0.705. Second floor: the neighbouring size, ₹0.75. Then judge the change by total contribution at the **mix** level, not one cone.
:::

Previous: [Session 7](session-07.md) · [Subject overview](index.md)
