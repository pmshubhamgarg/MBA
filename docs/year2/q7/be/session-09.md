---
sidebar_position: 10
title: "Session 9: Who Answers for the Algorithm? — CSR Layers, AI Bias, Contestability and Meaningful Human Oversight"
---

# Session 9: Who Answers for the Algorithm? — CSR Layers, AI Bias, Contestability and Meaningful Human Oversight

*Whether a company acts on a social problem depends on how its managers label it. And when an AI turns down a woman's loan, "the model said so" is not an answer, and "a human can override it" is not oversight.*

---

## ⚡ TL;DR — The Session in Plain English

:::tip[In one line]
What managers do depends on how they **classify** an issue (economic, legal, ethical or philanthropic). When AI makes decisions about people, you must trace **where the bias comes from**, let people **understand and contest** the decision, be clear about **who is responsible and in what sense**, and give the human overseer real **authority, competence, information and discretion**.
:::

### The story of this class

The evening opened with a recap of [Session 8](session-08.md): why do seemingly ethical people do questionable things at work? Then the professor wrapped up the **Merck case** (captioned "Merc" and "MK"). Merck gave a medicine free to people affected by a disease, "as much as needed, for as long as needed". Was that ethical leadership, or managers spending shareholders' money on a cause they picked? Students split. The professor used a four-layer view of business responsibility to add a fourth reason managers act or hold back: **how they classify the issue**.

About 35 minutes in, the class switched to **AI and ethics** and stayed with one case: a bank using AI for personal-loan decisions. Each step made it harder. The AI is more accurate but approves fewer women. Removing gender from the data doesn't fix that. A rejected woman asks "why?" Nobody agrees on who is to blame. Finally, the branch manager is "allowed" to override the AI, but every override is tracked. The session ended with one question: **when is human oversight actually meaningful?**

### 1. Recap: three ways good people drift

| Mechanism | What it shapes | Plain meaning |
|---|---|---|
| **Business-school theories** | Your **assumptions** | Every theory carries a picture of human behaviour, and in social science believing it can make it come true (a **self-fulfilling prophecy**) |
| **Managerial frame** | Your **attention** | Your lens (say, cost-benefit) makes some things stand out and pushes others aside |
| **Managerial role** | Your **motivation and judgment** | The incentives attached to your role shape what you want and how you judge |

**Trap:** the professor was *not* saying "no incentives, no monitoring". The trouble starts when one way of seeing the organisation becomes the *only* way people see it.

### 2. Merck: ethical leadership or managerial overreach?

The professor gave three arguments against a company taking up a social cause like this:

- Managers are spending **someone else's money** (the shareholders').
- Managers may not be **qualified** to choose which social cause deserves company money.
- The **strongest** one: shouldn't **governments or NGOs** be doing this?

Students split. Some said "both, depending on whose view you take". Most called it ethical leadership: concern for welfare, Merck's unique capability ("if not Merck, who?"), or ethical *if* done transparently with shareholders' consent. The professor reminded them the money would otherwise go to shareholders.

**Why it matters:** spotting an ethical issue does **not** automatically settle it. These doubts are exactly what can stop managers from acting.

### 3. Four layers of responsibility, and the classification effect

| Layer | Status | What it means |
|---|---|---|
| **Economic** | Required | Simply by existing, producing, serving the community and making profit, a business meets a responsibility |
| **Legal** | Required | It operates within the country's law |
| **Ethical** | **Expected** | Not written down anywhere, but society expects the business to do the right thing |
| **Philanthropic** | **Desirable** | A voluntary contribution, like an individual's donation. The firm decides whether to give |

Was Merck's donation **philanthropy or an ethical requirement**? Students split again.

**The big point:** if managers label an issue an **ethical requirement**, the company is more likely to act. If they label it **philanthropy**, it feels optional. So on top of Session 8's three mechanisms, **how managers classify issues** (their idea of what business owes society) also shapes whether they behave ethically.

The professor added a sharp question. If you do good *because* it builds trust, reputation and future profit, is that **ethics or just strategy**? (In the Q&A this became *moral imperative vs instrumental imperative*.)

**Traps:** the layers look like a pyramid, but they are **not nested**. The right thing can even conflict with what is legal. Small tax benefits from a CSR claim don't change the main purpose of Merck's act.

### 4. The AI loan case: what AI must offer, and accuracy vs fairness

The AI half covered four questions: bias in the output, how to challenge decisions, who is responsible, and safeguards.

**What should AI offer before a bank adopts it?** The class agreed on four things: better **predictive accuracy**, a **lower default or error rate**, **speed**, and **lower cost**. A student added a fifth: fewer **false rejections** caused by a loan officer's personal bias or mood.

**The twist:** the AI is more accurate than human officers, but **women with similar repayment records get approved less often than men**. Then came a forced choice:

- **Model A:** highest accuracy, **large** approval gap between men and women.
- **Model B:** lower accuracy, **much smaller** gap.

That is **accuracy traded against fairness**. Students mostly picked A "plus a human check". One suggested different approval cut-offs for women, set after finding out where the bias comes from. The professor **did not declare a winner**. The point was to see the trade-off clearly.

### 5. Four sources of AI bias (each with a class example)

| Source | Meaning | Class example |
|---|---|---|
| **Design bias** | The system uses a standard that doesn't fit everyone | **Kodak's Shirley card**: a colour reference card with a white female model, so darker-skinned people printed badly. Bank version: an "ideal borrower" standard that disadvantages women |
| **Lack of representativeness** | Some groups are missing or rare in the training data | **Google Photos (2015)** labelled photos of Black people as gorillas, because the training data had too few African Americans and the system picked the "closest" category |
| **Historical bias** | Past unfair treatment sits inside the data, and AI repeats it | Women treated unfairly in past lending, so the data teaches the model to repeat it |
| **Variables that stand in for gender** | Removing gender doesn't help if other variables predict it | **Occupation** (for example nursing) and **career breaks** (marriage, pregnancy) |

**Trap:** "just delete the gender column" is the classic wrong answer. A student also cited **Amazon** scrapping a hiring model that favoured men (a student's example, not the professor's slide).

### 6. Challenging an AI decision: transparency, explainability, contestability

A rejected woman asks why. The bank says, "Our model predicts a higher risk of default." Not enough. The professor's three requirements:

1. **Transparency:** understand how the *system* works, so you can judge what's fair.
2. **Explainability:** explain *this decision* to the customer.
3. **Contestability:** give the customer a way to **appeal** or challenge it.

**Two things make this hard:** the model may be **proprietary** (the vendor won't reveal its weights because that is its competitive edge), and many models are simply **hard to interpret**.

### 7. Who answers for the algorithm? Three kinds of responsibility

Students blamed the branch manager, the bank, the data and model team, or "everyone" (a student compared it to a US school shooting: the laws, the gun seller and the shooter all share blame). Nobody named the regulator. The professor split responsibility into three:

| Type | Question | Example |
|---|---|---|
| **Causal** | Who **contributed** to the bad outcome? | Biased training data points to the tech team; a flawed algorithm points to the vendor |
| **Answerability** | Who must **explain and justify** it? | Often the branch manager or a bank executive, depending on context |
| **Remedial** | Who must **fix** it? | The bank, or the **regulator** if the problem is structural and affects many banks |

**Trap:** responsibility is usually **shared and case-dependent**. The branch manager may have to answer, but that doesn't clear everyone else. The professor also stressed that algorithms are **not neutral**: they embed choices (Chinese chatbots dodging questions on Xi Jinping; ChatGPT refusing to explain exam cheating).

### 8. The override trap: when is human oversight meaningful?

**The setup:** the manager *can* override the AI, but overrides are **recorded** and override rates are **monitored**. Students predicted that managers would mostly **go with the AI**, because each override is a risk they'll have to explain later. Formal power without real freedom is **not meaningful oversight**.

The professor's four conditions for **meaningful human oversight**:

- **Authority:** the power to override (necessary but not enough).
- **Competence:** the ability to understand the system and how it reached its decision.
- **Information:** enough extra information to use real judgment.
- **Discretion:** room to disagree without heavy justification or a cloud over your career.

The deeper point is **tolerance for well-intentioned mistakes**. If one manager whose override turned out badly gets "crucified", every other manager learns to stop overriding.

**Trap:** "add a human in the loop" is not a complete answer. Say what that human needs.

### 9. Closing: humans, agents and jobs

Several AI agents can check different parts of a case, with one reconciling. But a **human must still take responsibility**: you can't defend wrong numbers by saying "the AI made the slides". His line: **if you use AI, use it at your own risk.** A sensible split: automate simple, low-stakes cases; send severe ones to humans. Some jobs (like his research assistant's) are already disappearing.

```mermaid
flowchart LR
  A["Where does the<br/>bias come from?"] --> B["Can people<br/>challenge it?"]
  B --> C["Who is<br/>responsible?"]
  C --> D["Is oversight<br/>meaningful?"]
  A -.- A1["Design, representation,<br/>history, stand-in variables"]
  B -.- B1["Transparency, explainability,<br/>contestability"]
  C -.- C1["Causal, answerability,<br/>remedial"]
  D -.- D1["Authority, competence,<br/>information, discretion"]
```

### How it connects

[Session 8](session-08.md) asked why good people go wrong inside organisations. This session added **issue classification** to that list, then moved the question to AI: when a machine decides, who is accountable? The professor said the next session, [Session 10](session-10.md), held right after this one, would look at **Indian thought in ethics in the context of AI**.

### If you remember only five things

1. **Four layers of business responsibility:** economic and legal (required), ethical (expected), philanthropic (desirable). **How managers classify an issue** decides whether they act.
2. **Four sources of AI bias:** design (Shirley card), lack of representativeness (Google Photos), historical bias, and variables that stand in for gender. Removing gender does not remove gender bias.
3. To challenge an AI decision you need **transparency, explainability and contestability**, made harder by proprietary models and black-box designs.
4. Responsibility has three meanings: **causal, answerability, remedial**. It is usually shared.
5. Meaningful oversight needs **authority, competence, information and discretion**, plus a culture that tolerates honest mistakes. "Can override" is not enough.

**Memory hook:** *Label it, trace the bias, let them contest, split the blame, and free the overrider — because if you use AI, you use it at your own risk.*

*Full notes start below.* ↓

---

:::info[Priority Map — What to Focus On]
**Must know (exam-critical):** The **four layers of business responsibility** (economic, legal, ethical, philanthropic) and why **classification** of an issue changes what managers do; the **four sources of AI bias** (design bias, lack of representativeness, historical bias, variables that predict a protected attribute); **transparency, explainability, contestability**; **causal responsibility, answerability, remedial responsibility**; the four conditions for **meaningful human oversight** (authority, competence, information, discretion).

**Important (supporting):** The Session 8 recap (theories as self-fulfilling prophecies, managerial frame, managerial role); the three arguments against corporate social action (others' money, managerial competence, government and NGO role); ethics vs strategy (moral vs instrumental imperative); the four criteria for adopting AI (accuracy, default rate, speed, cost); the accuracy vs fairness trade-off; why proprietary models and interpretability limits complicate scrutiny; tolerance for well-intentioned mistakes.

**Context (colour for case answers):** Merck's "as much as needed, for as long as needed"; the Nvidia and China debate; Kodak's Shirley card; Google Photos 2015; Amazon's hiring model (student example); chatbot refusals; RACI; multi-agent review; the Indian bank and NBFC workflow; jobs disappearing.
:::

## Setting the Stage: An Evening Class, a Recap, and a Coffee-Lounge Debate

Professor Sujit opened the evening class with a recap. Would an ethical person behave differently as a manager? The class rebuilt the three reasons seemingly ethical people do questionable things (see [Session 8](session-08.md)).

| Mechanism | How it works | What it mainly affects |
|---|---|---|
| **Business-school education and theories** | Every theory has a **conception of human behaviour** at its heart, rarely discussed. Those assumptions shape practice and can **produce the very behaviour you want to eliminate** | **Assumptions** |
| **Managerial frame** | The lens (for example **cost-benefit analysis**) makes some issues salient while others drift to the **periphery of attention**, without intent | **Attention and relevance** |
| **Managerial role** | The role shapes **motivation and incentives**, and through them **judgment** | **Motivation and judgment** |

His illustration: the earth goes round the sun whatever we believe, but in **social science** a widely held belief can **change the truth**. It acts as a **self-fulfilling prophecy**. He pre-empted the objection: this does **not** mean dropping incentives, monitoring or control systems. The effect appears when one way of seeing the organisation becomes **the overwhelming way** people think about it.

**The coffee-lounge anecdote.** On his way in, he overheard faculty discussing a congressional investigation involving **Nvidia** (CEO captioned "Yensen Huang", most likely **Jensen Huang**). The question: is it **morally correct** for the US government to tell a business **to whom it may sell** (chips to Chinese companies)? He linked it to the last class's debate on the social responsibility of business.

---

## Part 1: Closing the Merck Case — Ethical Leadership or Managerial Overreach?

### The case so far

The class had discussed in Session 8 whether **Merck** (captioned "Merc" and "MK") should develop a particular medicine, and almost everyone said yes. The disease and drug are **not named in this transcript**. *(Outside knowledge: this case is usually taught as Merck's river-blindness drug, Mectizan. Verify against the case reading.)*

**What Merck actually did:** it **donated the medicine free** to those affected, "**as much as needed, for as long as needed**".

### The case against

:::danger[Must Know — Exam Critical]
**Three arguments that can hold managers back from social action:**

1. **Whose money?** Managers decide on the company's behalf, so they are spending **someone else's money** (the shareholders').
2. **Are managers qualified** to choose which social cause the organisation's money should address?
3. **The strongest:** shouldn't **governments or NGOs** be doing this? Is the company doing a job that belongs to them?

**Concept → Why it matters:** recognising an ethical issue does **not** automatically resolve it. These dilemmas can stop managers acting.
:::

### Ethical leadership or managerial overreach? (Student views)

- **Both:** overreach from the shareholders' view, ethical leadership from the view of the people helped.
- **Leans to overreach:** one student argued that real ethical leadership would involve no dilemma at all (partly garbled; the professor summarised it as an overreach view).
- **Ethical leadership:** care for welfare beyond profit; "as much as needed, for as long as needed" doesn't sound like overreach.
- **Ethical leadership, but mind the process:** do it **transparently** and seek the board's or shareholders' consensus, not in isolation.
- **Ethical leadership by capability:** Merck had a **unique capability**. If not Merck, who?

The professor pushed back on the "ethical leadership" camp: this money would otherwise **go to shareholders** or into the business.

---

## Part 2: The Four Layers of Business Responsibility — and Why Classification Matters

The professor then showed "a small framework" for thinking about business's social responsibility. A student later described the slide as a **pyramid**. *(Outside knowledge: this matches **Carroll's pyramid of CSR**. The name was not given in class.)*

:::danger[Must Know — Exam Critical]
**Four layers of business responsibility**

| Layer | Status | Meaning |
|---|---|---|
| **Economic** | **Required** | By existing, producing, serving the community and making profit for its owners, a business already meets a responsibility |
| **Legal** | **Required** | Operating within the country's legal framework |
| **Ethical** | **Expected** | Not written down and not legally required, but a socially responsible organisation is expected to **do the right thing** |
| **Philanthropic** | **Desirable** | Like individuals, a firm may **voluntarily** contribute to its community. Whether to do so is up to the firm |
:::

### Was Merck's donation philanthropy or an ethical requirement?

Students split. One said **philanthropy, supported by ethical intent**, since the firm wasn't required to act. Another was firm that it was **an ethical responsibility, not a donation**, because of Merck's special capability and the massive harm. A classmate agreed that the ethical layer, beyond the legal minimum, is primary.

### The professor's point: classification drives action

:::danger[Must Know — Exam Critical]
**How managers classify an issue affects what the organisation does.**
- Classified as an **ethical requirement**, the organisation is **more likely to act**.
- Classified as **philanthropy**, there is **more freedom** to decide not to.

So beyond Session 8's three mechanisms (education, frame, role), **how managers classify issues and understand business's social responsibility** also shapes whether they act ethically.
:::

### Ethics or strategy?

People often justify social action as building trust, then reputation, then image, and **in the long run more business**. The professor asked: if you do it *expecting profit*, is that an ethical act or simply **strategy**, with nothing to do with ethics? In the Q&A he put it as **moral imperative vs instrumental imperative**.

### Q&A threads worth knowing

- **Theory X and Y** *(McGregor; outside label)*: why do managers prefer monitoring to trust? The professor's tentative answer: perhaps we assume our **bad side outweighs our better side** (he cited the Christian idea of original sin).
- **Books to practice, or practice to books?** **Both ways.**
- **Is the pyramid nested?** **No.** The right thing may even **not correspond to what is legal**.
- **CSR tax benefits?** They **don't make much difference**. They are a small part of the spending, and the overarching purpose is doing good.
- **Persuasion:** a student linked "it also pays" arguments to meeting people **at their intuition layer** (an earlier class idea). The professor accepted it as a persuasion tactic.

---

## Part 3: AI and Ethics — Four Questions for the Day

"In the interest of time", the professor moved to **AI in organisations**, around four issues: **(1)** what **problems** indiscriminate AI use creates in its output, **(2)** how to **scrutinise and challenge** AI decisions, **(3)** **responsibility**: who, and what it entails, and **(4)** **safeguards**.

**Opening student experiences:** AI speeds up work, but **human review can't be bypassed** ("I am responsible for what I deliver"); instant **approvals** may be fine, but **denials** need human supervision because cases may fall outside the training data; data carries **biases**, so **whose accountability is it?**; and the human in the loop must be **competent enough** to judge the AI. The professor said these points were exactly the session's agenda.

---

## Part 4: The AI Loan Case — From Adoption to the Accuracy vs Fairness Trade-off

### Why would a bank adopt AI?

**Case:** a bank is considering an AI system for **personal-loan decisions**. What advantages should it offer over human decision-making to justify adoption?

:::danger[Must Know — Exam Critical]
**Four criteria to justify adopting AI (professor's summary of the class):**
1. **Predictive accuracy:** it predicts repayment better than humans.
2. **Lower default and error rate:** fewer bad loans.
3. **Speed:** faster decisions, which matter a lot in banking.
4. **Lower cost:** humans can be freed for other tasks.

**Plus (student point, accepted):** fewer **false rejections** caused by an officer's personal bias or **state of mind**. Mechanising the task reduces individual bias.
:::

### The twist: accurate, but unequal

Now imagine the AI has **higher prediction accuracy** than human loan officers, but **women with similar repayment outcomes are approved less often than men**. Should it be adopted?

A student said yes, but with the **final decision made by a human** using the AI's data, so someone is accountable. The professor named the tension: **prediction vs fairness**, meaning how equally opportunities and errors are spread across groups. Then he sharpened it:

| | Predictive accuracy | Approval-rate gap (men vs women) |
|---|---|---|
| **Model A** | Highest overall | **Large**, a serious fairness issue |
| **Model B** | Lower | **Much smaller** |

> **Professor Sujit:** "Essentially you are trading off accuracy for fairness."

Students mostly chose **Model A plus human intervention**. One proposed **adjusted thresholds**: lower the approval cut-off for women (the student's example was 0.8 for men, 0.7 or 0.6 for women) **after analysing where the bias comes from**. The professor **did not declare a single right answer**. The exam value lies in naming the trade-off and justifying your choice.

### "Just remove gender" — does it work?

A student answered **no**: other data points carry women's **historical disadvantage** (for example, fewer women have started businesses). Another cited **Amazon** scrapping a hiring model that favoured men (a student's example).

---

## Part 5: Four Sources of Bias in AI Decisions

:::danger[Must Know — Exam Critical]
**Sources of bias in AI-based decisions (with the class examples)**

| # | Source | Meaning | Example |
|---|---|---|---|
| 1 | **Design bias** | You use a **standard** that is not appropriate for everyone in the group | **Shirley card**: **Kodak's** film-era colour reference card used a **white woman** as the model, so darker-skinned people printed badly, unnoticed at first. Bank version: a wrong "ideal borrower" standard treats women unequally |
| 2 | **Lack of representativeness** | Groups are **not adequately represented** in the training data | **Google Photos (2015)** labelled photos of Black people as **gorillas**: the training data had too few African Americans, so the algorithm used the **closest available category** |
| 3 | **Historical bias** | Past unfair treatment is **embedded in the training data**, and AI **reproduces the inequality** | If women were treated unfairly in past lending, the model learns and repeats it |
| 4 | **Variables that predict gender** | Remove gender, and other variables **predict gender with high accuracy**, so outcomes stay biased | **Occupation** (women over-represented in nursing); **career disruptions** (marriage, pregnancy) |

**Concept → Why it matters:** bias can enter through the standard, the sample, the history or stand-in variables. Each needs a different fix, and deleting a sensitive column fixes none of them on its own.
:::

The professor didn't name source 4 *(outside term: **proxy variables** or proxy discrimination)*. It answered a student's question about how a model with no gender variable can still be gender-biased. The issue is not whether a variable *seems* fair, but that it **closely tracks gender**.

---

## Part 6: Scrutinising and Challenging AI Decisions

### The case

A woman's loan application is rejected. She asks **why**. The bank replies: "**Our model predicts you are at a higher risk of default.**" Is that enough?

**Student suggestions:** explain the **factors**; give a **reference point** (default rates for similar incomes); respect **fair-lending** norms (a student cited RBI guidance from a legal course); and offer a **way to correct** it (submit more documents).

:::danger[Must Know — Exam Critical]
**Three things needed to scrutinise and challenge AI decisions**

1. **Transparency:** understanding of **the system and how it operates**. Only then can anyone judge what is fair and what isn't.
2. **Explainability:** the ability to **explain the specific decision** to the affected customer.
3. **Contestability:** **mechanisms to contest** the decision, such as an appeal or a formal request.

**What complicates this:**
- **Proprietary models:** the vendor's weights are its **competitive advantage**, so it may not disclose them.
- **Machine interpretability:** how these models work **may not be transparent**, even to users.
:::

---

## Part 7: Who Answers for the Algorithm? Three Kinds of Responsibility

### The candidates

Who should be responsible: the **vendor**, the bank's **data and model team**, the **branch manager**, the **bank**, or the **regulator**? Student views: the **branch manager** (he holds authority for the branch); the **bank** (the tool is a bank asset, and the bank is "the face" to customers and regulators); the **data and model team**; **everyone** (compared to a US school shooting, where the gun laws, the seller and the shooter all share blame); or **primarily the manager, shared with others**. **Nobody named the regulator.**

### The professor's framework

:::danger[Must Know — Exam Critical]
**Three ways to think about responsibility**

| Type | Question | In the loan case |
|---|---|---|
| **Causal responsibility** | Who **contributed** to the problematic outcome? | Biased training data points to the **technical team**; a flawed system to the **vendor**; a manager's own standards to the **manager**. All work for the **bank** |
| **Answerability** | Who must **explain and justify** the decision? | The branch manager, or a bank executive, depending on context and the nature of the issue |
| **Remedial responsibility** | Who must **correct the problem** or remedy the harm? | The bank, or the **regulator** when the problem is structural and could affect many banks. The branch manager may lack the power to fix anything |

**Concept → Why it matters:** responsibility is **often collective and case-dependent**. The branch manager may end up answering, but that does **not absolve** the others.
:::

**Supporting threads:**
- A student suggested **RACI** (responsible, accountable, consulted, informed; captioned "Rasi Ryatric"). Whether the problem is one-off, recurring or systemic changes who is involved.
- If the bank **unknowingly discriminated in the past**, the vendor's algorithm may be fine and the fault lies in the training data. Checking it is the **technical team's job**.
- **Algorithms embed choices.** Chinese chatbots (**DeepSeek** and one captioned "Kimmy", probably **Kimi**) wouldn't answer about **Xi Jinping**. ChatGPT refuses bomb-making or "the best way of cheating in the business ethics exam".
- A student argued that a manager who overrides owns that decision, while one following a bank-mandated AI leaves the bank responsible. He cited the **Vijay Mallya** case, where the public blamed SBI (student's example).

---

## Part 8: The Override Trap — When Is Human Oversight Meaningful?

### The scenario

The branch manager is **technically allowed to override** the AI recommendation. Overrides are **recorded**, and **override rates are monitored**. What happens?

A student predicted managers will **mostly accept the AI**, since each override means explaining later. The professor agreed: managers become **conservative**, because if an override goes wrong, "the AI said do this, you did something else" makes it your fault.

> **Professor Sujit:** "Do you think that this is meaningful oversight?"

**Student ideas for real oversight:**
- **Authority plus evidence:** overrides must be justified, and the reasons fed back to **retrain the model**.
- **Competence and explainability**, with **defined score bands** for human input (the student's example: above 70 automatic, 60 to 70 a human call, below 50 rejected; the 50–60 range wasn't covered as captioned).
- **Hidden frictions:** the AI's recommendation "stands" by default, and monitoring creates pressure to conform. One student proposed that in uncertain cases the AI give **insights only, with no recommendation**, so the manager isn't anchored. The professor's pushback: given how bias is structured, the AI **may not know** when it is biased.
- No **black box**: more than one person could have a say, and override data could be used to improve the AI.

:::danger[Must Know — Exam Critical]
**When is human oversight meaningful? Four conditions**

| Condition | What it requires |
|---|---|
| **Authority** | The power to override. **Not enough on its own**: if people fear explaining every decision and being personally blamed, they won't override |
| **Competence** | Enough capability to understand the system and how it reached its decision |
| **Information** | Enough **additional information** to exercise independent judgment |
| **Discretion** | Real **latitude** to override without excessive explanation, and without one's **career coming under a cloud of suspicion** |
:::

### Tolerance for well-intentioned mistakes

A student asked how a manager can disagree without pressure. The professor's answer was about **culture**. Overrides are judged **with hindsight**: you approve a loan the AI denied, the customer defaults, and you are suspected of personal interest and "crucified". One harsh case **signals to every branch manager** to stop using discretion. A student countered that a manager whose overrides **frequently** default should be questioned. The professor agreed, but said the bigger issue is whether the organisation **tolerates well-intentioned errors**. If it doesn't, the authority it grants is hollow.

---

## Part 9: Humans, Agents and Jobs — Closing Discussion

**Could another AI do the checking?** The professor described reviewing a scholarly paper: one agent's reading **colours** its whole review, so he uses **separate agents** for theory, methods, introduction and contribution, then one agent **reconciles** them. For the bank, separate agents could assess economic and social background, with a final agent reconciling.

**Do we always need a human?** Yes. You cannot defend wrong numbers in a presentation by saying "the AI made it". That only raises the question of why you are needed.

> **Professor Sujit:** "Somebody has to take responsibility for what the AI is doing."

A student worried this makes the last human a **scapegoat** for a black box they didn't choose. The professor's reply:

> **Professor Sujit:** "If you're using AI, use it at your own risk."

He added that the manager's role is mostly **answerability**, and responsibility stays **collective**, depending on the case.

**Industry examples (a student's):** at a leading Indian bank and an NBFC, **small, rule-based loans** are fully automated with central **sampling** (captioned as roughly 20–30% at first). **Complex loans** reach the manager with analysis and a **confidence score**. The professor agreed: fully AI-handled means the manager isn't responsible; **in the workflow** means he is. An **Australian bank** client reportedly makes every process change justify **why it isn't automated**.

**Jobs.** The professor's **research assistant** role is now redundant, and a **rent agreement** no longer needs a lawyer.

**A hybrid design (last student, name garbled).** AI **auto-approves standard segments** and flags **special cases** to a human. The professor's principle: automate **simple, low-consequence** tasks; keep humans in the loop for **severe-consequence** ones, using **explicit criteria**.

---

## Logistics Mentioned in This Session

- This was an evening class. The professor said **another session follows right after this one**, on **Indian thought in ethics in the context of AI**, and closed with "see you at 8".
- No quiz, assignment, exam format or marks were mentioned in this transcript.

---

## Revision Checklist

- [ ] Can I recap the three mechanisms from Session 8 (theories, frame, role) and what each affects?
- [ ] Can I give the three arguments against corporate social action and say which is "strongest"?
- [ ] Can I list the four layers of business responsibility with required, expected and desirable?
- [ ] Can I explain why **classifying** an issue as ethical vs philanthropic changes action?
- [ ] Can I explain the ethics vs strategy (moral vs instrumental) question?
- [ ] Can I list the four criteria for adopting AI in lending, and explain the accuracy vs fairness trade-off?
- [ ] Can I name the four sources of AI bias with the Shirley card and Google Photos examples?
- [ ] Can I explain why removing gender doesn't remove gender bias?
- [ ] Can I define transparency, explainability and contestability, and name the two complications?
- [ ] Can I distinguish causal, answerability and remedial responsibility using the loan case?
- [ ] Can I explain why "allowed to override but monitored" is not meaningful oversight, and list the four conditions?

---

## Likely Exam Questions

*Practice prompts built from what was taught, not predictions of the actual paper.*

1. **Merck donated a drug "as much as needed, for as long as needed".** Was this ethical leadership or managerial overreach? Use the arguments for and against.
2. **Explain the four layers of business responsibility.** Why does it matter whether managers classify an act as an ethical requirement or as philanthropy?
3. **A bank's AI is more accurate than loan officers but approves fewer women with similar repayment records.** Should it adopt the system? Discuss the accuracy vs fairness trade-off.
4. **"Removing gender from the model will remove gender bias." Critically evaluate**, using the four sources of AI bias.
5. **A rejected applicant is told "our model predicts higher default risk".** What must the bank provide, and what makes this hard?
6. **Who is responsible when an AI lending system discriminates?** Use causal responsibility, answerability and remedial responsibility.
7. **Branch managers may override the AI, but overrides are tracked.** Is this meaningful human oversight? What conditions are required?
8. **Short notes:** Shirley card; Google Photos 2015; self-fulfilling prophecy; moral vs instrumental imperative; "use AI at your own risk".

---

## Real-World Takeaway

Most AI ethics failures don't come from someone deciding to discriminate. They come from a reference card nobody questioned, data nobody checked, a history nobody corrected, and an override button nobody dares to press. Corporate social action works the same way: whether a firm helps depends partly on whether its managers see helping as a duty or a donation. So label issues honestly, trace bias to its source, let people challenge decisions, be clear about who caused, who explains and who fixes, and give the human in the loop real power, including the freedom to make an honest mistake.
