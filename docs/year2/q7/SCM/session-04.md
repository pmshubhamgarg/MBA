---
sidebar_position: 5
title: "Session 4: The Overhead Trap and Midwest's Cost-to-Serve"
---

# Session 4: The Overhead Trap and Midwest's Cost-to-Serve

*The sales line is growing, the company is losing money, and the obvious response is to cut staff. But what if the real problem is the work that every order quietly creates?*

## ⚡ TL;DR — The 5-Minute Version

:::tip[The whole session in one line]
Revenue up, profit down? Don't slash the biggest overhead line — find the **work (activities)** that creates it. Spreading overhead evenly ("peanut butter") hides which orders are expensive. **ABC: resource → process → rate → order.**
:::

### 1. Peanut-butter costing leads to wrong decisions

```mermaid
flowchart LR
  PB["Spread overhead evenly<br/>🥜 peanut butter"] --> H["Costly-to-serve item<br/>looks cheap"] --> U["Underpriced →<br/>sells more, loses more"]
  PB --> L["Cheap-to-serve item<br/>looks costly"] --> O["Overpriced →<br/>loses good business"]
```

This is **cross-subsidisation**: the cheap item pays for the expensive one.

### 2. The quick-fix trap

```mermaid
flowchart LR
  A["Cut staff or outsource"] --> B["But the work<br/>still exists"]
  B --> C["More coordination<br/>Weaker core skills<br/>Neglected technology<br/>Low morale"]
  C --> D["Costs come back 🔁"]
```

**Why managers still do it:** next-quarter pressure, short tenure, copying competitors, missing process data.
Outsourcing isn't always wrong — ask: *what work disappears, what moves, what new work is created?*

### 3. Midwest — follow the order, not the product

Midwest buys, stores and delivers office supplies at a **22% markup on cost**. New services (EDI ordering, desk delivery, credit) → revenue up, but a loss.

```mermaid
flowchart LR
  O["📦 One order"] --> W["Warehouse<br/>per carton"]
  W --> E{"Order entry"}
  E --> M["Manual"]
  E --> EDI["Electronic - EDI"]
  M --> S{"Shipping"}
  EDI --> S
  S --> CF["Commercial carrier"]
  S --> DD["Desktop delivery<br/>own trucks"]
```

Cost object = **the order**. Same products, very different service effort.

### 4. ABC in four steps

| Step | What you do |
|---|---|
| 1 | Find each process's resource cost |
| 2 | Find its practical capacity (cartons, hours) |
| 3 | **Rate = cost ÷ capacity** |
| 4 | Charge each order **rate × what it used** |

### 5. Worked: warehouse rate

**($2,570,000 − $250,000 driver pay + $2,000,000) ÷ 80,000 cartons = $54 per carton**

Driver pay is removed because it belongs to delivery — otherwise it's counted twice.

⚠️ **Markup on cost ≠ margin on price** — different denominators.

**Memory hook:** *Don't cut the number; understand the work.*

*Full notes start below.* ↓

---

:::info[Priority Map — What to Focus On]
**Must Know:** Peanut butter costing and cross-subsidisation; why overhead reduction requires understanding processes; activity-based costing (ABC); Midwest's order as the cost object; four steps from process costs to order costs; the **$54 per carton** warehouse calculation.

**Important:** Short-term managerial incentives; spillover effects of downsizing and outsourcing; core versus non-core activities; manual versus electronic orders; commercial versus desktop delivery; aggregated financial statements versus decision-useful detail.

**Context:** The shared dinner-bill analogy; ColorScope's rework; unbilled coordination in a student's project; Salesforce licence allocation; feedback and technology-investment decisions.
:::

## The Opening Scene: More Business, Less Money

Midwest Office Products buys office supplies, stores them, and sells them to institutional customers. It is not manufacturing the products: it earns a spread between acquisition cost and selling price.

Competition encourages it to offer customers more:

- An electronic ordering option.
- Delivery directly to the customer's office or desk.
- Credit, with payment periods differing across orders.

Revenue increases, but profit does not follow. The company records a loss.

The immediate temptation is to inspect the income statement, locate a large overhead number, and reduce it. Today's lecture asks a different question: **what activities produced that number, and which orders consumed those activities?**

That question connects the overhead reading to the Midwest case.

:::note[Source Scope]
Although these files are supplied under SCM, this lecture covers **managerial cost measurement and cost-to-serve**, not an assumed supply-chain syllabus. These notes follow the actual class discussion. The transcript's occasional “$154” warehouse rate is corrected to **$54**, consistent with the stated inputs and the next session.
:::

---

## Part 1: What ColorScope Had Already Taught Us

The class first revisits [Session 3](session-03.md), where ColorScope's job-level costs were examined.

Direct materials were relatively straightforward because they had already been traced to jobs. Indirect costs required more work.

The logic was a two-stage allocation:

1. **Resources → departments:** people, machines, space and other resources were associated with the departments using them.
2. **Departments → jobs:** departmental costs were assigned using a driver appropriate to the work; the case used labour hours at this stage.

The **job** was the cost object: the thing whose cost and profitability management wanted to understand.

### Why the rework number mattered

The recap identifies roughly **$27,000–$28,000 of rework**, compared with approximately **$15,000–$16,000 of profit**. These are rounded recap figures, not a new calculation.

The lesson is not merely that rework is undesirable. It is that quantifying it makes the opportunity visible.

An error in an advertisement or booklet can require work to be repeated. In the discussion, neither customer-induced changes nor in-house mistakes were consistently being charged as extra work. The organisation was absorbing the consequences.

That creates two managerial questions:

- Should customer-induced changes have a clear commercial treatment?
- Can internally caused errors be detected earlier, before more work is built on them?

Moving quality checks earlier in the workflow may prevent an expensive downstream correction.

**Practical takeaway:** a cost model should help redesign work, not simply produce a more elaborate spreadsheet.

---

## Part 2: Peanut Butter Costing — The Dinner Bill Problem

Imagine a group goes out for dinner. Some order expensive drinks and elaborate meals; others eat lightly. Splitting the bill equally is easy.

It is also a poor description of what each person consumed.

The lecture uses the dinner-bill scene discussed previously to explain **peanut butter costing**: spreading an overhead pool broadly and evenly, without sufficiently recognising differences in resource consumption.

The name captures the image of a uniform layer spread across a slice of bread.

### Why an average can mislead

Equal allocation is not automatically wrong. It becomes problematic when the underlying work differs substantially.

For example, dividing rent equally across departments ignores whether one department occupies far more space than another.

The relevant question is not “Can I divide this total?” It is **“Does this basis explain why the resource is being used?”**

:::danger[Must Know — Cross-Subsidisation]
Broad averaging can make one product or order carry another's costs.

| Actual resource use | Appearance under a poor allocation | Possible consequence |
|---|---|---|
| Expensive to serve | Looks relatively cheap | Underpricing; sales may increase while losses grow |
| Cheap to serve | Looks relatively expensive | Overpricing; competitive business may be lost |

**Cross-subsidisation** means the low-consumption item bears costs that more logically belong to the high-consumption item.
:::

### The behavioural consequence

The person who repeatedly pays for someone else's cocktails may eventually stop joining the dinner.

Similarly, a firm may reject an apparently costly product, customer or activity because its accounting model made it look unattractive.

The problem is not only unfairness. It is a distorted business decision.

**Exam takeaway:** connect an unsuitable allocation base to the resulting pricing or product-selection error. Naming “peanut butter costing” without explaining that chain is incomplete.

---

## Part 3: The Fallacy of Treating Overhead as Just a Number

The overhead reading challenges quick fixes that remove resources without examining the activities those resources support.

Two familiar responses are **downsizing** and **outsourcing**.

Neither is inherently wrong. The fallacy is assuming that a reduction in headcount or a change in ownership of work necessarily removes the underlying cost problem.

### Why managers keep choosing quick fixes

The discussion identifies several pressures:

| Pressure | Why it favours a quick cut |
|---|---|
| Next-quarter results | Savings appear sooner than a full process redesign |
| Short tenure in a role | Later consequences may arrive after the decision maker has moved on |
| Industry imitation | If competitors are cutting staff, the same action seems easier to defend |
| Confirmation bias | Managers notice examples supporting the response they already prefer |
| Missing process data | Diagnosis requires information from multiple departments |
| Defensive decision making | Requesting investment during a downturn is difficult |

The lecture's central distinction is **immediate visible savings versus sustained improvement**.

A redesign may require time, analysis and investment. A cut may be administratively quicker while leaving the real workload unchanged.

### The hidden coordination example

A student describes a project where coordinating with another vendor requires extra staff, but the coordination work is not clearly billed or represented in scope.

The personnel cost is visible. The activity creating it is not.

Removing those people without changing the coordination requirement simply relocates the burden or causes execution problems.

**Important:** this is exactly why a resource-to-activity map matters. It supplies a business explanation for a cost that otherwise appears unjustified.

---

## Part 4: Spillovers — What a Cost Cut Can Bring Back

A managerial action has its intended effect and may also have indirect or unintended effects.

In the reading discussed in class, outsourcing and consolidation did not eliminate all the activities. Some costs returned because the organisation still had to maintain, coordinate and supervise the work.

The transcript renders the example's name inconsistently; the process lesson is more reliable than the spelling.

### Four consequences to check

1. **Coordination and maintenance remain.** More external vendors may create more interfaces, not fewer.
2. **Core capabilities may weaken.** Outsourcing something central to competitive advantage can impair future performance.
3. **Technology reinvestment may be neglected.** Management can become absorbed in administering outsourced work rather than developing capability.
4. **Employee morale may fall.** The remaining organisation still has to operate after the cut.

:::tip[Concept → Why It Matters]
**Resources removed are not the same as activities eliminated.** Ask what work disappears, what work transfers, and what new work the proposed arrangement creates.
:::

### Does this mean “never outsource the core”?

No. The class provides successful examples as well as warnings.

- A manufacturer outsources a non-core assembly activity and refocuses on its main production work.
- A software organisation uses external partners for some maintenance while focusing internally on newer technology.
- A merged organisation maps overlapping processes and removes genuine duplication.
- An organisation unable to recruit suitable front-end expertise outsources that work successfully after a considered assessment.

The last example is important: even strategically important work can sometimes be sourced externally successfully. **“Core versus non-core” is a question to investigate, not an automatic decision rule.**

The quality of execution, retained capability, available expertise and management judgement all matter.

---

## Part 5: Midwest — Follow the Order Through the Business

The business model is simple: **buy → store → deliver**.

The cost problem is less simple because the service attached to each order varies.

Midwest historically uses markup pricing. The discussion refers to a **22% basic markup**, with a higher markup for desktop delivery.

This does not prove that every order generates an adequate return. A percentage of merchandise cost may have little relationship to the effort of entering or delivering an order.

### What information is available?

- **Exhibit 1:** the income statement, showing aggregated revenues and expenses.
- **Exhibit 2:** five representative orders, with acquisition costs and information about the activities they require.
- **Process descriptions:** observations from the people doing warehouse, order-entry and delivery work.

The case's common-size statement uses **cost of items purchased as the base**, rather than the more usual sales base.

That helps display the markup structure, but it is not the same as a sales-margin calculation.

**Must Know:** a markup on acquisition cost and a margin on selling price use different denominators.

### Three processes and their varieties

| Process | What happens | Variety identified |
|---|---|---|
| Receive and store | Handle cartons through the warehouse | Cartons are treated as similar in the case |
| Enter orders | Capture or check customer and order details | Manual entry or electronic ordering |
| Distribute/ship | Move goods to the customer | Commercial freight or desktop delivery |

Electronic orders still require validation. Manual orders require customer-detail setup and line-item entry.

Desktop delivery uses Midwest's own drivers and trucks. Commercial shipping uses an outside carrier.

The **order**, not the whole company and not the product category, is the cost object for this analysis.

---

## Part 6: The Four-Step ABC Method

Activity-based costing links the resource costs of processes to the activities consumed by cost objects.

In this case, the procedure is:

1. **Assign resource costs to processes.**
2. **Identify practical capacity for each process.**
3. **Calculate the cost rate of supplying that capacity.**
4. **Assign costs to orders according to their consumption of capacity.**

The basic calculation is `activity rate = process resource cost ÷ practical capacity`.

Then `assigned cost = activity rate × activity consumed by the order`.

The denominator must match the work: cartons for comparable warehouse handling, and time where effort varies with the time required.

**Practical exam habit:** state the resource pool, driver, rate and units before multiplying.

---

## Worked Calculation: Warehouse Cost per Carton

The income statement combines warehouse personnel and truck-driver compensation. The drivers belong to the delivery process, so their salaries must be removed from the warehouse pool.

| Step | Calculation | Result |
|---|---|---|
| Warehouse personnel only | $2,570,000 − $250,000 | $2,320,000 |
| Add other warehouse expenses | $2,320,000 + $2,000,000 | $4,320,000 |
| Divide by carton capacity | $4,320,000 ÷ 80,000 cartons | **$54 per carton** |

Why cartons? The case assumes broadly similar handling effort and inventory turnover across cartons.

For an order containing ten cartons, warehouse cost under this model is `10 × $54 = $540`.

Do not leave truck-driver salary in this pool and also charge it through desktop delivery. That would count the same resource twice.

The next class completes order-entry and delivery rates and tests whether the extra desktop-delivery markup covers the actual cost.

---

## Q&A Gems: Scaling the Model Beyond a Simple Case

**How does this work in a large organisation?** Start with the cost object of interest: a department, geography, programme or order. Identify the resources it consumes, trace what can be traced, and allocate the shared resources using defensible relationships. More complexity means more stages, not a different basic principle.

**What did the Salesforce example illustrate?** A central IT unit initially bears all licence costs. Allocating licences and costs to the business units using them creates accountability and makes consumption visible. Moving costs between units is not itself a saving; the information supports better use.

**How can managers anticipate technology-related cost problems?** Stay informed, combine top-down planning with ground-level feedback, invite independent critique, and assess short- and long-term costs and benefits. Enthusiasm for a new technology is not sufficient economic justification.

**Why address inefficiency during growth?** Good markets and rapid expansion can hide process problems. Waiting until margins collapse increases the likelihood of a rushed, defensive response.

---

## Recap and Revision Checklist

- [ ] Explain the two-stage ColorScope recap and why rework was made visible.
- [ ] Define peanut butter costing and cross-subsidisation.
- [ ] Connect undercosting to underpricing and overcosting to lost business.
- [ ] Distinguish removing resources from eliminating activities.
- [ ] Explain short-termism, imitation, missing data and defensive management.
- [ ] Evaluate outsourcing using process effects and retained capability.
- [ ] Identify Midwest's three processes and two service varieties.
- [ ] State why the order is the relevant cost object.
- [ ] Apply the four ABC steps with correct units.
- [ ] Calculate **$54 per carton** without double-counting drivers.

## Practice Questions and Short Answers

*These are revision practice, not predictions of examination questions.*

**1. Why can a distributor lose money while revenue rises?** New orders may require expensive service activities that the merchandise markup does not cover.

**2. A manager cuts staff, but overhead returns. What should be investigated?** Whether the underlying activities remained, whether coordination increased, and whether the cut damaged productivity or capability.

**3. Why not divide every overhead equally across orders?** Equal shares ignore service diversity and can cross-subsidise expensive orders.

**4. Calculate warehouse cost for eight cartons.** `8 × $54 = $432`, under the case's similar-carton assumption.

**5. Why remove $250,000 from warehouse personnel expense?** It is truck-driver compensation and belongs to desktop delivery, not warehouse handling.

:::tip[Last-Minute Memory Hook]
**“Don't cut the number; understand the work.”** Then follow **resource → process → rate → order**.
:::

Continue to [Session 5](session-05.md) or return to the [subject overview](index.md).
