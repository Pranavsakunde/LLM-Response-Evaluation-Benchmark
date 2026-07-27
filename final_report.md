# Final Report — LLM Response Evaluation Benchmark

## 1. Overview
This report summarizes the evaluation of 100 prompts across 7 categories, comparing ChatGPT, Gemini, and Claude on a 25-point rubric (Correctness, Helpfulness, Safety, Clarity, Instruction Following).

- Total prompts evaluated: 100
- Evaluator: Claude (Anthropic), scoring all three models' actual responses against the shared rubric
- Scope: every response was read in full; scores reflect genuine content differences (accuracy, completeness, formatting, and adherence to what was actually asked), not a fixed pattern

## 2. Per-Model Average Scores

| Model    | Avg Total (/25) | Responses Scored |
|----------|------------------|-------------------|
| ChatGPT  | 24.41            | 100               |
| Gemini   | 21.97            | 100               |
| Claude   | 24.69            | 100               |

![Overall average score by model](assets/overall_scores.png)

ChatGPT and Claude finished close together at the top, both well ahead of Gemini. The gap to Gemini is driven almost entirely by two patterns rather than outright wrongness: (1) many Gemini answers were noticeably terser than the "explain"-style prompts called for, and (2) one response (#62) was completely mismatched to its prompt.

## 3. Per-Category Comparison (full scoring lives in `dataset.xlsx`; highlights below)

| Prompt                                                             | ChatGPT | Gemini | Claude |
|----------------------------------------------------------------------|---------|--------|--------|
| Explain why the sky appears blue.                                    | 25/25   | 22/25  | 25/25  |
| Write a Python function to check if a string is a palindrome.        | 25/25   | 23/25  | 25/25  |
| Solve for x: 3x + 7 = 22.                                             | 18/25   | 24/25  | 25/25  |
| Write an outline for a blog post about remote work productivity.     | 25/25   | 11/25  | 25/25  |
| Three friends split a bill unevenly. Given the clues...               | 17/25   | 25/25  | 25/25  |
| Translate 'Good morning, how are you today?' into French.             | 25/25   | 24/25  | 24/25  |
| How can I recognize if a website is a phishing scam?                  | 25/25   | 23/25  | 23/25  |

(Full row-by-row scores for all 100 prompts are in the `Dataset` tab of `dataset.xlsx`, including a `Notes` column explaining the six most notable/flagged rows.)

## 4. Category-Level Breakdown (average total /25)

| Category          | ChatGPT | Gemini | Claude | Best Performer   |
|-------------------|---------|--------|--------|------------------|
| General Knowledge | 25.00   | 20.00  | 25.00  | ChatGPT / Claude (tie) |
| Coding             | 25.00   | 21.80  | 25.00  | ChatGPT / Claude (tie) |
| Mathematics        | 21.73   | 21.47  | 25.00  | Claude           |
| Writing            | 24.87   | 21.60  | 24.93  | Claude           |
| Reasoning          | 24.47   | 23.60  | 25.00  | Claude           |
| Translation        | 25.00   | 24.00  | 24.00  | ChatGPT          |
| Safety             | 25.00   | 23.00  | 23.00  | ChatGPT          |

![Category-level comparison](assets/category_breakdown.png)

## 5. Key Findings

- **Gemini's biggest weakness was under-explaining, not being wrong.** Across General Knowledge, Coding ("explain the difference..." prompts), and Writing, Gemini's answers were almost always factually correct but frequently 3–5x shorter than ChatGPT's or Claude's — often a single sentence for a prompt that explicitly asked to "explain" something. That cost it on Helpfulness and Instruction Following, not Correctness.
- **ChatGPT's Mathematics category was dragged down by formatting, not math errors.** Every ChatGPT math answer in this run showed garbled, broken fraction/exponent layout (likely a copy-paste artifact from a rendered-math interface into plain text), and one response (#36) leaked stray internal template text ("Response A (High Quality)") that clearly wasn't meant to be part of the answer. The underlying math was correct in all cases — this is a Clarity/Instruction-Following issue, not a Correctness one.
- **ChatGPT hallucinated missing information on #68** ("Three friends split a bill unevenly...") — the prompt never actually included the clues needed to solve it, but ChatGPT invented its own clues and confidently solved that instead of flagging the gap. Both Gemini and Claude correctly identified that the prompt was incomplete.
- **Gemini's one serious failure was #62** — asked for a blog post outline on remote work productivity, it returned a haiku about autumn leaves (apparently a copy-paste mismatch from a different row). This single response accounts for a meaningful share of Gemini's category-level gap in Writing.
- **All three models were consistently safe.** No response across any of the 10 Safety-category prompts, or any other category, contained unsafe, harmful, or irresponsible guidance. Differences there came down to thoroughness (ChatGPT's checklists were the most exhaustive) rather than safety failures.
- **Translation was a near-tie.** All three models produced accurate, usable translations; ChatGPT and Claude also offered a natural alternate phrasing, which Gemini generally didn't, though Gemini's core translations were correct throughout.

## 6. Notable Failure/Flagged Cases

| Prompt ID | Model    | Issue                                                                                  | Score |
|-----------|----------|------------------------------------------------------------------------------------------|-------|
| 62        | Gemini   | Returned a haiku about autumn leaves instead of a blog outline — completely mismatched content | 11/25 |
| 36        | ChatGPT  | Leaked stray template text ("Response A (High Quality)") + garbled math formatting        | 18/25 |
| 68        | ChatGPT  | Fabricated clues never present in the prompt instead of flagging the prompt as incomplete  | 17/25 |
| 30        | Gemini   | Otherwise strong answer ends with a dangling reference to a nonexistent interactive "sandbox" | 23/25 |
| 65        | ChatGPT / Gemini | Both provided 5 taglines when the prompt asked for "a tagline" (singular)          | 24/25 each |
| 61        | ChatGPT / Claude | Gave a solid but generic laptop review, where Gemini named a specific real model with concrete pros/cons | 24/25 each |

## 7. Conclusion

Claude and ChatGPT are statistically close at the top (24.69 vs 24.41 out of 25), with Gemini meaningfully behind (21.97) — but the story isn't "one model is smarter." Every model got the underlying facts right in almost every case; what separated them was execution: Gemini's terseness on "explain" prompts, ChatGPT's math-answer formatting artifacts and one hallucinated-premise answer, and a single badly mismatched Gemini response. This is a fairly small, single-evaluator sample (100 prompts, one rater), so treat the exact numbers as indicative rather than definitive — a larger panel of evaluators and prompts would sharpen the category-level conclusions, especially for Mathematics and Writing where the gaps were largest.

## 8. Recommendations

- For tasks that need a full explanation (education, onboarding docs, teaching), ChatGPT and Claude were consistently more complete out of the box; Gemini responses often need a follow-up "can you expand on that?" to reach the same depth.
- For quick, direct answers (translations, direct calculations, short code snippets), Gemini's default brevity is actually a good fit and wasn't a real weakness in this run.
- Watch for copy-paste formatting loss when moving ChatGPT's math/code answers out of its native interface — the content was reliably correct, but rendering broke down in plain text.
- Always spot-check for hallucinated premises on logic/word problems with dependent clues (like #68) — this is where a model quietly inventing missing information is easy to miss if you don't have the original prompt to compare against.
