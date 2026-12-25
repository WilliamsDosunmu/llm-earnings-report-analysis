# Can LLMs Extract Market-Relevant Information from Corporate Earnings Reports?

A reproducible study evaluating whether large language models can extract structured, evidence-grounded information from corporate earnings reports and how reliably outputs align with a human-annotated benchmark.

**Status:** Research scaffold only. No model evaluation or market-impact finding has been produced.

## Research questions
- How accurately can LLMs extract financial metrics, guidance changes and management commentary?
- How often do generated claims have valid supporting evidence in the source report?
- Does performance vary by report length, issuer, metric type or prompt design?
- Can structured extraction reduce analyst review time without sacrificing reliability?

## Proposed study
1. Define a permitted corpus of public earnings releases and filings.
2. Create an annotation guide and human-reviewed benchmark.
3. Specify extraction fields and evidence requirements before evaluation.
4. Compare baseline prompts and structured-output approaches.
5. Evaluate field-level accuracy, citation validity and unsupported claims.
6. Analyse errors and limitations; only then consider market-outcome extensions.

## Structure
`data/` corpus documentation; `notebooks/` analysis; `src/` extraction/evaluation code; `paper/` manuscript; `docs/` protocol; `outputs/` generated results.

## Setup
```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Separate extraction accuracy from market prediction. Any market-response test requires a distinct design with timestamp discipline and leakage controls. Respect document and model-provider terms. Do not upload non-public information.
