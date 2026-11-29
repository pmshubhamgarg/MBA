---
title: "Session 7: Turn Qualitative Evidence into Themes and Text Insights"
sidebar_position: 8
---

# Session 7: Turn Qualitative Evidence into Themes and Text Insights

**Date:** 19 November 2026

## ⚡ TL;DR — The Session in Plain English

:::tip[In one line]
Qualitative analysis turns messy accounts into codes, then themes, then evidence-backed insights; text analysis turns words into numbers — but every cleaning, representation and scoring choice decides what meaning survives.
:::

### The story of this class

A shopper likes a hypermarket's range and low prices, but is let down by unhelpful staff and a slow checkout. Calling the visit "good" or "bad" throws away the useful detail.

The class turned that mixed account into codes, themes and insights using **thematic analysis**. The second half asked how text can be counted and represented numerically, with JMP demos. The instructor said concepts matter, not JMP click sequences, and that the next guest session is also assessable.

### 1. Prepare the evidence first

Write immediate notes on context and non-verbal cues; organise, anonymise and store securely; transcribe and translate without losing meaning; then code and analyse. There is **no universal storage period** — follow consent, institutional and legal rules. Anonymise without deleting context needed for interpretation.

Thematic analysis was the focus. Grounded theory, content, narrative and discourse analysis were only introduced. A grounded account of relationships is still not experimental proof of causation.

### 2. The six stages of thematic analysis

1. **Familiarise** — read and reread everything.
2. **Generate codes** — label meaningful segments relevant to the question.
3. **Search for themes** — group related codes around an organising idea.
4. **Review themes** — check fit; merge, split or create subthemes.
5. **Define and name** — state each theme's meaning and boundaries.
6. **Report** — present insights with evidence and interpretation.

The key distinction is the **level**:

| Level | Hypermarket example |
|---|---|
| Data segment | Could get many items in one place |
| Code | One-stop convenience |
| Theme | Product assortment and convenience |
| Insight | Range is a strength, but other parts of the experience may undermine satisfaction |

Coding is not highlighting everything interesting, and one segment can carry several codes. In class, unhelpful staff pointed to service quality and slow checkout to operational experience; on review these might become subthemes of "customer experience", or stay separate if the question needs it.

### 3. Reporting, reflexivity and iteration

Report as **theme → explanation → supporting material → interpretation → implication → limitation**. Don't just list labels.

**Reflexivity** means admitting the researcher isn't a neutral coding machine and examining how their background shapes interpretation. A second analyst can challenge assumptions but lacks the interviewer's context.

Don't wait for all fieldwork to end before analysing. Early analysis reveals missing information, unclear prompts and new issues, so you can refine later interviews. Document every change — iteration isn't permission to chase a preferred result.

### 4. Can themes be counted?

Yes, alongside qualitative analysis, but keep the unit clear: **mentions**, **participants** mentioning it, or **documents** containing a term. One talkative person can produce many mentions. Frequency isn't importance — a rare but serious issue can matter more. Small purposive samples don't establish population prevalence.

### 5. Text measures and lexical density

Text can be described by length, lexical density, frequency, sentiment, topics and co-occurrence. Frequency ignores meaning, and co-occurrence isn't causation.

**Length is a clue, not a verdict.** Longer text might reflect involvement or dissatisfaction, but students pointed to anxiety, education and cultural style as confounders. Never call a borrower dishonest because their loan application is long.

**Lexical density (%) = (content words ÷ total words) × 100.** Content words carry meaning (nouns, main verbs, adjectives, adverbs); function words provide grammar.

Worked example — "extremely effective product":

- extremely = adverb, effective = adjective, product = noun → 3 content words
- (3 ÷ 3) × 100 = **100%**

This is a tiny arithmetic illustration, not a claim about anyone's expertise. High density doesn't prove knowledge.

### 6. The text-processing pipeline

**Raw text → cleaning → tokenisation → feature representation → analysis/model → evaluation and interpretation.**

Cleaning means removing markup, fixing typos, choosing stop words, combining justified synonyms or phrases, and possibly stemming or lemmatising. Keep a record and the original.

- **Stemming** chops word endings to a common stem, which may not be a real word.
- **Lemmatisation** maps a word to its dictionary base form using linguistic rules.
- Neither merges synonyms — "want" and "need" may need separate recoding, and may not mean the same thing.

**Biggest trap:** removing stop words can delete "not", which reverses sentiment. The instructor recommended **no stemming** in the sentiment demo.

**Tokenisation** splits text into units: unigram (one word), bigram (two), trigram (three). Pick the unit that serves the question.

### 7. Bag of words, TF–IDF and embeddings

| Representation | Captures | Misses |
|---|---|---|
| Bag of words | Which terms occur and how often | Order and context |
| TF–IDF | Terms frequent in one document but rare across documents | Full meaning |
| Embeddings | Numerical vectors of learned relationships | Depends on model and context handling |

Bag of words can't tell "A loves B" from "B loves A", or a river bank from a financial bank. TF–IDF flags a word repeated in one complaint but rare elsewhere as distinctive; a word found everywhere discriminates little. It was explained conceptually only — no formula. Not every embedding resolves every ambiguous word.

### 8. Topics and sentiment scoring

The JMP demos used loan applications and product reviews. Name a topic by reading representative documents, not from isolated words.

Sentiment: each term gets a score, negators can reverse it, intensifiers scale it up. Using class demo values:

- base positive term = +60
- intensifier = 1.6
- adjusted contribution = 60 × 1.6 = **+96**

These are configurable demo values, not universal scores, and there's no universal document-scoring equation. Different weights for "happy", "very happy" and "elated" can flip classifications near neutral, and a large sample doesn't fix a biased scoring scheme.

### How it connects

Sessions 5 and 6 generated qualitative material through projective and multisensory methods; this session shows how to analyse it. Session 5's word-association coding is formalised here, and Session 8's guest session on ethnography follows.

### If you remember only five things

1. Six stages: familiarise, code, search, review, define and name, report.
2. Segment → code → theme → insight; always back themes with evidence.
3. Count the right unit — mentions, participants or documents — and frequency is not importance.
4. Lexical density = content words ÷ total words × 100; preprocessing must fit the task (keep "not" for sentiment).
5. Bag of words ignores order; TF–IDF rewards distinctive words; sentiment scores are configurable outputs, not objective feelings.

**Memory hook:** *Code the pieces, theme the pattern, prove the insight — and don't let cleaning delete the "not".*

*Full notes start below.* ↓

---

## The story: one store visit contains several different experiences

A shopper appreciates a hypermarket's range and affordability, but is disappointed by unhelpful staff and a slow checkout. Calling the whole visit simply “good” or “bad” loses the useful detail.

The lecture's analytical task was to turn this mixed account into **codes, themes and supported insights**, then show how text can also be represented numerically.

## Priority map

| Priority | Revise |
|---|---|
| **Must Know** | Thematic-analysis stages; code versus theme versus insight; evidence-supported reporting; text preprocessing; bag of words and its limitations |
| **Important** | Length, lexical density, frequency, sentiment, topics and co-occurrence; stemming versus lemmatisation; TF–IDF and embeddings |
| **Good to Know** | JMP Text Explorer demonstrations; document-term indicators; topic and sentiment scores |

**Explicit assessment guidance:** the instructor said the concepts mattered, not memorising JMP click sequences. The next guest session was also described as assessable. This is not a prediction of exact questions or marks.

## 1. Prepare the evidence before analysing it

**Important.**

1. Write immediate notes about context, non-verbal behaviour and emerging thoughts.
2. Organise material by source and participant.
3. Anonymise appropriately and store securely.
4. Transcribe recordings; translate where needed without losing intended meaning.
5. Include relevant contextual/non-verbal notes.
6. Read and code, then compare across interviews.
7. Analyse and report.

The lecture mentioned retention practices. **There is no universal storage period established here**; follow the relevant consent, institutional, organisational and legal requirements.

Anonymisation should not become careless deletion of context needed for interpretation. Preserve relevant context without exposing identity.

## 2. Choose an analysis for the question

| Approach introduced | Main purpose |
|---|---|
| Thematic analysis | Identify and interpret patterns of meaning |
| Grounded theory | Develop a theory or account of a process grounded in data |
| Content analysis | Analyse what appears in content, qualitatively or quantitatively |
| Narrative analysis | Examine how experiences are organised into stories |
| Discourse analysis | Examine language and its social/cultural context |

The session concentrated on **thematic analysis** and introductory **content/text analysis**. It did not teach complete protocols for the other approaches.

**Caution:** developing a grounded account of relationships does not by itself establish experimental causation.

## 3. The six stages of thematic analysis

**Must Know.**

| Stage | What happens | Quality question |
|---|---|---|
| 1. Familiarise | Read and reread the complete material; note initial observations | Do I understand the context? |
| 2. Generate codes | Label meaningful segments relevant to the question | What does this segment contribute? |
| 3. Search for themes | Group related codes around organising concepts | What pattern do these codes express? |
| 4. Review themes | Check fit, merge/split and consider subthemes | Is the theme coherent and supported? |
| 5. Define and name | Explain the meaning and boundaries of each theme | What belongs here, and what does not? |
| 6. Report | Present insights with evidence and interpretation | How does this answer the research question? |

Coding is not merely highlighting everything that sounds interesting. Relevance and context matter.

### Code, theme and insight are different levels

| Level | Hypermarket illustration, paraphrased |
|---|---|
| Data segment | The shopper could obtain many needed items in one place |
| Code | One-stop convenience |
| Theme | Product assortment and convenience |
| Insight | Range is a strength, while other aspects of the experience may undermine satisfaction |

A code can use a participant's wording or a researcher-generated label. One segment can receive multiple codes if it contains several relevant meanings.

## 4. Build themes without forcing the evidence

**Must Know.** In the classroom example:

- variety and finding items under one roof supported an assortment/convenience theme;
- uninterested or unhelpful staff supported a service-quality theme;
- slow checkout raised an operational-experience issue;
- layout and cleanliness contributed another aspect of the visit.

Reviewing may reveal that service and operational efficiency are subthemes within a broader customer-experience theme. Alternatively, the research question may justify keeping them separate.

There is no requirement that every study have exactly one theme or that one code belong to only one possible interpretation.

### Define boundaries

A theme definition should explain:

- its central meaning;
- relevant codes;
- included and excluded material;
- evidence supporting the interpretation;
- how it relates to the research question.

The final report should not list labels without explaining what they mean for the problem.

## 5. Reporting needs an evidence trail

**Important.** The lecture asked students to support themes with participant evidence. In a private research report, short appropriate excerpts may help a reader evaluate the interpretation.

These public study notes use **original paraphrases**, not participant transcript reproduction.

A useful reporting structure:

**Theme → explanation → supporting material → interpretation → implication → limitation.**

### Reflexivity

The researcher is not a neutral coding machine. Their experience, context and judgement affect interpretation. Reflexivity means examining that influence rather than pretending it does not exist.

Another analyst can challenge assumptions but may lack the interviewer's contextual knowledge. Compare interpretations while preserving the evidence trail.

## 6. Iterate collection and analysis

**Must Know.** Do not assume all fieldwork must be completed before analysis begins.

Initial analysis can reveal:

- missing information;
- unclear prompts;
- an important new issue;
- research questions not actually being answered.

That can justify refining subsequent interviews and checking the revised guide through a pilot.

**Safeguard:** document changes and their reasons. Iteration is not permission to rewrite the process merely to obtain a preferred result.

## 7. Can themes also be counted?

**Important.** The Q&A discussed counting how many participants mentioned a code or theme. The instructor accepted combining qualitative analysis with a quantitative summary and linked it to topical/content analysis.

Keep the unit clear:

- number of mentions;
- number of participants mentioning an issue;
- number of documents containing a term.

These are different measures. One highly talkative participant can produce many mentions.

Frequency is also not the same as importance. An infrequent but serious issue may merit attention. Small purposive samples do not establish population prevalence.

## 8. Text analysis: several possible signals

| Measure | What it describes | Main limit |
|---|---|---|
| Length | Amount of text | Many possible reasons for a long response |
| Lexical density | Proportion of content words | Depends on classification, style and language |
| Word frequency | How often a term occurs | Ignores meaning unless contextualised |
| Sentiment | Estimated positive/negative/neutral orientation | Depends on wording, context and scoring |
| Topics | Groups/patterns of terms and documents | Labels require interpretation |
| Co-occurrence | Terms appearing together | Does not establish a causal relationship |

### Length is a clue, not a verdict

The lecture discussed possible links between involvement, dissatisfaction, explanation and longer text. Students challenged the possibility of confounding by anxiety, education and cultural style.

**Do not classify a borrower as dishonest because their application is long.** Any predictive use requires appropriate supporting evidence, validation and consideration of other influences.

## 9. Lexical density

**Important.** The formula explicitly introduced was:

```text
Lexical density (%) = (Number of content words ÷ Total number of words) × 100
```

Content words carry substantive meaning, commonly nouns, main verbs, adjectives and adverbs. Function words support grammatical structure.

### Small worked illustration

Use the lecture's short expression **“extremely effective product”**:

- “extremely”: adverb;
- “effective”: adjective;
- “product”: noun.

Under this classification all three are content words:

```text
(3 ÷ 3) × 100 = 100%
```

This is deliberately a tiny phrase-level arithmetic example, **not a claim about a real customer's expertise**. Longer passages, tokenisation choices and different conventions can change the result.

High density does not prove knowledge, and low density does not prove ignorance.

## 10. The text-processing pipeline

**Must Know.**

```text
Raw text → Cleaning → Tokenisation → Feature representation
         → Analysis/model → Evaluation and interpretation
```

The session's focus was the preparation and representation stages, not a full machine-learning course.

### Cleaning

- Remove irrelevant markup or HTML artefacts.
- Correct relevant spelling variants and typos.
- Decide which stop words to remove.
- Combine justified synonyms or phrases.
- Apply stemming/lemmatisation where appropriate.

Keep a record of changes and retain the original privately. Cleaning should not erase a meaningful distinction.

### Stemming versus lemmatisation

| Method | Main idea |
|---|---|
| Stemming | Strip or reduce word endings to a common stem; the result need not be a dictionary word |
| Lemmatisation | Map a form to its dictionary base using linguistic information |

Neither automatically merges all synonyms. “Want” and “need” may need separate recoding, and may not be equivalent for the research question.

### Stop words and negation

Common grammatical terms may add little to a frequency cloud. But “not” can reverse sentiment. A blanket removal rule can therefore destroy the meaning needed for another analysis.

The instructor recommended **no stemming in the sentiment demonstration**, to avoid flattening meaningful differences.

## 11. Tokens and n-grams

**Must Know.** Tokenisation breaks text into units for analysis.

- **Unigram:** one unit, commonly a word.
- **Bigram:** two consecutive units.
- **Trigram:** three consecutive units.

Phrases can be treated as meaningful units where appropriate. The unit should serve the question rather than simply maximise the number of tokens.

## 12. Bag of words, TF–IDF and embeddings

| Representation | What it preserves/emphasises | Limitation |
|---|---|---|
| Bag of words | Term occurrence or frequency | Usually ignores order and context |
| TF–IDF | A term's frequency within a document and its rarity across documents | Still not a full representation of meaning |
| Embeddings | Numerical vectors encoding learned relationships | Depend on the model and context handling |

### Bag-of-words limitation

A sentence about one character loving another and the same words with the roles reversed have the same word counts. The relationship changes, but the representation may not.

Similarly, a financial “bank” and a river “bank” can be counted as the same word.

### TF–IDF intuition

A term repeated in one complaint but rarely mentioned elsewhere may be distinctive for that document. A word present everywhere contributes less discrimination.

**Scope:** TF–IDF was explained conceptually; no specific weighting formula or numerical exercise was taught.

### Embedding caveat

The lecture gave an intuitive account of meaning encoded as numbers. Some embedding methods distinguish meaning through context; others give a fixed word representation. Do not claim every embedding automatically resolves every ambiguous word.

## 13. JMP demonstrations: understand the output

**Good to Know.** The tool was **JMP**, spoken as “Jump,” despite inconsistent transcript spellings.

The demonstrations included:

- declaring a column as unstructured text;
- generating word clouds;
- recoding terms and adding phrases;
- setting stop words;
- saving term-presence indicators and document-term information;
- exploring topics and document topic scores;
- saving sentiment scores.

A loan-application dataset and product reviews were used for illustration. The files themselves are not part of these source transcripts, so their outputs cannot be reproduced or independently validated here.

## 14. Topic analysis and sentiment scoring

**Important.** The topic demonstration grouped patterns of terms and documents. Reading representative documents helps a researcher name a topic more responsibly than naming it from isolated words alone.

Latent semantic analysis and later dimensionality-reduction concepts were mentioned. Their full mathematics belongs outside these supplied sessions.

### Sentiment terms, negators and intensifiers

- A sentiment term receives a score.
- Negation may reverse or modify its meaning.
- An intensifier may increase the magnitude.
- Document scores combine contributions according to the tool's rules.

**Worked illustration using values discussed in class:**

```text
Base positive term score = +60
Illustrative intensifier = 1.6
Adjusted contribution = 60 × 1.6 = +96
```

These are **configurable demonstration values**, not standard universal scores.

The full treatment of negation and document aggregation depends on the software and chosen procedure. Do not invent a universal document-scoring equation.

### Scoring uncertainty

The Q&A compared “happy,” “very happy” and “elated.” Different weights can affect classification, particularly near neutral sentiment.

Strong sentiment may be less sensitive to small weight changes, but large samples do not automatically remove a systematically biased scoring scheme.

## Exam takeaways

- Explain the complete thematic process with a code-to-theme-to-insight example.
- Show how evidence supports a theme.
- Distinguish counts of words, documents and participants.
- Write lexical density with its denominator and assumptions.
- Explain why preprocessing must fit the task.
- Compare bag of words, TF–IDF and embeddings without overstating them.
- Treat topic labels and sentiment scores as analytical outputs requiring interpretation.

## Recap

Thematic analysis creates meaningful patterns through systematic interpretation. Text analysis can quantify selected aspects of language, but cleaning, representation and scoring choices determine what survives into the result.

## Self-check with focused answers

1. **Code versus theme?**  
   A code labels a segment; a theme organises a broader pattern of meaning.
2. **Why review themes?**  
   To check coherence, evidence, overlap and relevance.
3. **Why analyse before fieldwork finishes?**  
   To detect missing coverage and improve subsequent collection.
4. **What is lexical density?**  
   Content words divided by all words, multiplied by 100.
5. **Why preserve negation for sentiment?**  
   “Not happy” differs from “happy.”
6. **What does bag of words miss?**  
   Order and contextual meaning.
7. **What does TF–IDF emphasise?**  
   Terms frequent in a document but relatively rare across documents.
8. **Why are sentiment scores not objective feelings?**  
   They depend on a chosen representation, lexicon, weights and context.

**Previous:** [Session 6](session-06.md) · **Next:** [Session 8](session-08.md) · [Exam guide](exam-guide.md)
