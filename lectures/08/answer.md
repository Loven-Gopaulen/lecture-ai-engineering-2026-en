# Lecture 08 answers

## Exercise

- STEP 1–3 decisions (pass / fail): STEP 1 pass, STEP 2 fail, STEP 3 pass
- Why STEP 2 failed, based on the runs and traces: The only condition that differed between the successful and failed runs was the `instructions_sha`. In STEP 2, I removed the instruction requiring citations such as “Cite the `citation` provided with each evidence item when available”. The search checks still passed, but the responses lacked citations, so the citation and expected-lecture checks failed. The gate therefore returned exit code 1.
- Notes or questions:

## Homework

<!-- Complete one level. -->

- Level (Basic / Implementation / Advanced):
- What you did:
- Results:
- Notes or questions:
