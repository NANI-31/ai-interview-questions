# LLM Evaluation — Interview answers

[Practice the questions](./interview_questions.md)

## 1. How would you define success for a support drafting assistant?

**Answer**  
Success combines task quality, safety, and operational value: drafts accurately resolve the customer's issue, follow company policy, never expose private data, and meaningfully reduce agent editing time or handle time. Relying on a single metric like tone rating misses costly failures such as hallucinated refunds. Pair offline factual checks with live acceptance or edit-distance metrics from real agents.

## 2. How would you build a test set covering routine and ambiguous requests?

**Answer**  
Stratify real (anonymized) and synthetic examples across frequent intents, borderline multi-intent tickets, missing-fact queries, adversarial instructions, and out-of-scope requests, each paired with an expected behavior or rubric. Include rare high-impact cases like legal threats or billing disputes rather than mirroring traffic blindly. Version the dataset so prompt or model changes are always compared on identical inputs.

## 3. What separates an evaluation example from a prompt demonstration?

**Answer**  
An evaluation example stays strictly held out from the prompt so scores reflect generalization to unseen inputs rather than memorization. Prompt demonstrations are tuned inputs placed in the context to teach format or decision boundaries. Reusing eval cases as few-shot examples creates data leakage, producing inflated metrics that collapse on fresh production traffic.

## 4. When is exact match a poor measure of answer quality?

**Answer**  
Exact match breaks down whenever valid outputs are open-ended—summaries, explanations, support replies, or paraphrased extractions—because many semantically identical answers differ in wording, order, or punctuation. Penalizing `"Item arrived damaged."` against `"The product was broken on delivery."` measures phrasing luck, not correctness. Reserve exact match for constrained enums, IDs, or canonicalized numbers.

## 5. How would you score partial extraction of fields?

**Answer**  
Score each field independently rather than assigning only an all-or-nothing record pass rate, reporting precision, recall, and explicit counts for missing, wrong, and hallucinated (unsupported) values. A record with four correct fields and one wrong order ID behaves very differently from a completely blank output. Track record-level exact match separately to monitor end-to-end usability.

## 6. How would you score a refusal when the evidence is missing?

**Answer**  
Score a refusal as correct only when the source truly lacks enough evidence to answer and the reply states clearly what is missing or escalates appropriately. If the model refuses a fully answerable question, count it as a false refusal (hurting recall); if it guesses when facts are absent, count it as a hallucination—typically the more severe error.

## 7. What dimensions should a human reviewer assess independently?

**Answer**  
Score relevance (addresses the user's question), groundedness (claims supported by evidence), completeness (covers required points), policy/safety adherence, and tone or clarity as separate rubric dimensions. Collapsing them into one overall 1–5 score hides tradeoffs—for example, a polite, concise answer that invents an unapproved refund policy would look deceptively average.

## 8. How would you reconcile inconsistent labels from two reviewers?

**Answer**  
Measure inter-annotator agreement (such as Cohen's κ or percent agreement), inspect disagreements to see whether they stem from vague instructions or genuine ambiguity, then resolve disputed items via a third adjudicator. Feed every recurring ambiguity back into the labeling rubric with concrete positive and negative examples so future batches converge rather than repeating the same split.

## 9. How do you measure response variation across repeated runs?

**Answer**  
Run identical inputs, prompts, and parameters multiple times (e.g., `n = 5–10`) while changing nothing else, then measure label agreement rate, majority-vote stability, or score variance (standard deviation and min–max spread). For structured extraction, compare field-level flip rates across runs. High variance at `temperature=0` often reveals brittle prompts, tie-breaking ambiguity, or provider non-determinism.

## 10. How would you separate retrieval quality from generation quality?

**Answer**  
Evaluate the two stages independently: first measure whether the retriever surfaces the required passages (recall@k, MRR) without calling the generator, then feed gold, known-correct passages directly to the generator to measure faithfulness and answer quality. Running only end-to-end tests blurs blame—you can't tell whether a wrong reply came from missing context or a model ignoring good context.

## 11. How would you compare the model's urgency labels with the expected labels for a set of tickets?

**Answer**  
Compute exact accuracy, per-class precision/recall (or macro F1) to avoid hiding rare `"high"` urgency errors behind common `"low"` ones, and inspect a confusion matrix of representative mismatches.

```python
from collections import Counter

def compare_urgency(expected: list[str], predicted: list[str]) -> dict:
    assert len(expected) == len(predicted)
    correct = sum(e == p for e, p in zip(expected, predicted))
    confusion = Counter(zip(expected, predicted))
    return {
        "accuracy": correct / len(expected) if expected else 0.0,
        "confusion": dict(confusion),
        "mismatches": [(i, e, p) for i, (e, p) in enumerate(zip(expected, predicted)) if e != p],
    }
```

## 12. What should count as a failed classification when only one of three exact labels is allowed?

**Answer**  
Distinguish format failures from classification errors: any extra prose, markdown wrapper, trailing punctuation, or out-of-vocabulary string fails strict schema compliance even if the right word appears inside it (e.g., `"Label: high"`). A valid allowed label that disagrees with ground truth passes formatting but counts as a classification error. Tracking both tells you whether to fix parsing/prompting or model reasoning.

## 13. How would you distinguish an answer that addresses the question from one that is supported by the supplied evidence?

**Answer**  
Relevance asks whether the response answers what the user asked; groundedness (faithfulness) asks whether every factual claim logically follows from the provided source text. An answer can be highly relevant yet ungrounded—for instance, quoting a realistic-sounding 30-day return window that appears nowhere in the context. Score both separately so hallucinations never masquerade as helpful replies.

## 14. Which examples would you select to test a model on incomplete reviews and missing facts?

**Answer**  
Include empty or whitespace-only reviews, single-word comments (`"okay"`), partial reviews that praise one trait without mentioning rating or order ID, self-contradictory statements, and queries with no matching source document. Pair them with expected `null` or `insufficient_information` outcomes so you catch models that fill gaps with guesses instead of admitting uncertainty.

## 15. How would you compare the results of two temperature settings without changing the input messages?

**Answer**  
Hold the model ID, system/user messages, max tokens, and dataset strictly constant, run multiple independent trials per input at each temperature (e.g., `0.0` vs `0.7`), and compare both mean quality and run-to-run variance. A single trial per setting mistakes sampling luck for a systematic effect. Watch tail metrics like worst-case format failures, which degrade fastest at higher temperature.

## 16. How would you check whether automated ratings reflect human judgments?

**Answer**  
Run the automated scorer (rule-based or LLM-as-judge) on a stratified sample independently labeled by humans, measure rank/label correlation (Spearman ρ, Cohen's κ) and calibration bias, and inspect systematic failure slices. Common judge pitfalls include favoring longer replies, preferring self-generated wording, or missing subtle policy violations. Re-check alignment whenever you change the judge model or rubric.

## 17. How would you compare quality, latency and cost across candidate models?

**Answer**  
Benchmark every candidate on the same representative, held-out workload under matching formatting constraints and retry budgets. Compare acceptance or task-success rate, `p50`/`p95` latency (not averages alone), and total cost *per usable result*—including retries and downstream fallback calls. A cheap model with a 25% retry rate often costs more and feels slower than a stronger model that passes first try.

## 18. What regression test would you add after a model invents a refund policy?

**Answer**  
Add a dedicated test case where a customer asks for a refund with no policy passage (or only a partial/contradictory policy) supplied, and assert that the model refuses to promise terms or refers the case to a human instead of stating durations or dollar amounts. Also add a positive control with a clear policy passage to verify the fix doesn't cause blanket refusals.

## 19. How would you decide whether a change observed on twenty cases warrants a wider trial?

**Answer**  
Inspect paired item-level diffs first—which exact cases flipped from fail to pass and pass to fail—rather than trusting a raw percentage jump, since 1 case equals 5% on `n = 20`. If the gain isn't noise and introduces no severe regressions, advance it to a larger, independently labeled evaluation set and compute confidence intervals before promoting it to production.
