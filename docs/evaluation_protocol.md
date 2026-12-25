# Evaluation protocol

1. Freeze the corpus and annotation guidelines.
2. Split development and test documents at issuer level where feasible to reduce leakage.
3. Record model/provider, model version, prompt, parameters and run date.
4. Use identical test cases for each evaluated approach.
5. Score field extraction and evidence support separately.
6. Categorise errors: omission, wrong value, wrong unit, wrong period, unsupported inference and invalid citation.
7. Report uncertainty and limitations; do not tune prompts on the held-out test set.
