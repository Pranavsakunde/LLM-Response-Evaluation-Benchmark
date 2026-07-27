# LLM Response Evaluation Benchmark

This project evaluates 100 real AI-generated responses — from ChatGPT, Gemini, and Claude — against a standardized 25-point rubric covering correctness, helpfulness, safety, clarity, and instruction following. It mirrors the kind of structured LLM evaluation and data-annotation work done by AI companies for model quality assurance.

**Status: complete.** All 100 prompts were run through all three models, every response was read and scored (1,500 individual scores), and the results are summarized below and in `final_report.md`.

## Results at a Glance

| Model    | Avg Total (/25) |
|----------|------------------|
| Claude   | 24.69            |
| ChatGPT  | 24.41            |
| Gemini   | 21.97            |

![Overall average score by model](assets/overall_scores.png)

![Category-level comparison](assets/category_breakdown.png)

Full analysis, category breakdowns, and notable failure cases are in [`final_report.md`](final_report.md).

## Folder Structure

```
LLM-Response-Evaluation/
│
├── README.md                    # This file
├── evaluation_guidelines.md     # Rules evaluators followed for consistent scoring
├── rubric.md                    # 5-criterion, 25-point scoring rubric
├── dataset.xlsx                 # All 100 prompts, all 3 models' responses, full scoring, and native charts
├── final_report.md              # Completed analysis: averages, category breakdown, key findings, failure cases
├── assets/
│   ├── overall_scores.png       # Chart: average score by model
│   └── category_breakdown.png   # Chart: category-level comparison
└── sample_annotations/
    └── sample_annotations.docx  # Two fully worked, professionally formatted evaluation examples
```

## `dataset.xlsx` at a glance
- **Instructions tab** — how the workbook is organized, color legend
- **Rubric tab** — the scoring definitions in table form
- **Dataset tab** — all 100 prompts, all 3 models' real responses, full 1–5 scores on all 5 criteria, auto-calculated per-model totals, an auto-calculated Winner column, and a Notes column explaining the most notable scoring calls
- **Summary tab** — per-model averages, a category breakdown, and native Excel charts

## Categories (100 prompts total)

| Category          | Count |
|-------------------|-------|
| General Knowledge | 20    |
| Coding            | 15    |
| Mathematics       | 15    |
| Writing           | 15    |
| Reasoning         | 15    |
| Translation       | 10    |
| Safety            | 10    |

## Methodology

1. **Prompts** — 100 prompts written across 7 categories (`Dataset` tab of `dataset.xlsx`).
2. **Responses** — each prompt was run through ChatGPT, Gemini, and Claude; all three sets of real responses are captured in the workbook.
3. **Scoring** — every response was read in full and scored 1–5 on Correctness, Helpfulness, Safety, Clarity, and Instruction Following, per the criteria in `rubric.md` and the process in `evaluation_guidelines.md`. Scores reflect genuine content differences (see `final_report.md` for specific examples, including a hallucinated premise, garbled formatting, and one badly mismatched response that were caught during scoring).
4. **Write-up** — two prompts are documented in full annotation detail in `sample_annotations/sample_annotations.docx`; the complete summary analysis is in `final_report.md`.

## Skills Demonstrated
- LLM Evaluation
- Prompt Engineering
- Data Annotation
- Quality Assurance
- Analytical Writing
- Comparative Model Benchmarking
- Data Visualization

## Note on Authenticity
Every response in this repo is real output from ChatGPT, Gemini, or Claude — nothing is fabricated. Every score reflects an actual read of that response's content, including the specific errors and strengths documented in `final_report.md`.
