# Lecture 08 answers

## Exercise

- STEP 1–3 decisions (pass / fail): STEP 1 pass, STEP 2 fail, STEP 3 pass
- Why STEP 2 failed, based on the runs and traces: The only condition that differed between the successful and failed runs was the `instructions_sha`. In STEP 2, I removed the instruction requiring citations such as “Cite the `citation` provided with each evidence item when available”. The search checks still passed, but the responses lacked citations, so the citation and expected-lecture checks failed. The gate therefore returned exit code 1.
- Notes or questions:

## Homework

<!-- Complete one level. -->

- Level (Basic / Implementation / Advanced): Implementation
- What you did: Added a gate rule that extracts cited lecture/page pairs, including comma-separated page lists, and checks that every cited page was retrieved. Added its display name and regression tests.
- Results: The p.52 retrieved example returned `True`, the p.99 missing-page example returned `False`, and all 31 tests passed in Stage 0. The full regression gate did not complete (terminated with exit code 143).
- Notes or questions: Stage 1 regression cases remain unverified because the quality-gate command terminated before reporting results.
