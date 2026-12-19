# Lecture 09 answers

## Environment

- Environment used — open-quri running locally on Windows
- Provider — Gemini
- Model used in open-quri — `gemini-3.5-flash-lite`
- Index — Gemini-compatible course-material index
- Trace file — `apps/demo-api/data/traces.jsonl`

During setup, I first attempted to use Gemini and OpenAI configurations. I encountered provider and index compatibility/authentication problems while configuring the local environment. I eventually obtained successful responses and traces for the questions recorded below.

## Questions and ratings

The ratings use the following meanings:

- ○ = satisfactory answer
- △ = partially satisfactory answer or answer with a minor problem
- × = incorrect, unsupported, or substantially incomplete answer

| # | Question | Rating (○ / △ / ×) | Brief note |
|---|---|---|---|
| 1 | What are the four steps of the Lecture 9 exercise? | × | The answer described the Lecture 8 MLflow and quality-gate exercise. The trace retrieved 第8回 materials instead of Lecture 9 materials. |
| 2 | What file is submitted for the Lecture 9 homework? | △ | The answer correctly identified `lectures/09/answer.md` and mentioned a PR, but it was less precise than necessary and the trace retrieved 第8回 materials. |
| 3 | What should be compared after changing the system prompt? | × | The answer text was not captured. The trace retrieved mostly Lecture 5 and Lecture 8 materials and recorded no citations or answer basis. |

### Failure categories and counts for the three exercise questions

| Failure category | Count |
|---|---:|
| Wrong lecture or irrelevant material retrieved | 2 |
| Correct answer with imprecise wording | 1 |
| Missing answer/citations/evidence | 1 |
| Total category occurrences | 4 |

The category counts overlap: the first and second questions both involved retrieval of the wrong lecture, while the third question also had no recorded answer basis or citations.

### Likely source of the issue

The likely source is lecture-number disambiguation and retrieval. Questions referring to “Lecture 9” retrieved materials from Lecture 8, Lecture 5, or other lectures. The system therefore generated answers from irrelevant evidence. The absence of citations or an answer basis made it difficult to verify the third response.

## Change and comparison

### One change I made

I changed one system-prompt instruction in:

`packages/chat-core/src/quri_chat_core/infrastructure/pydantic_ai_engine.py`

I added an instruction telling the agent to prioritize evidence from the lecture named in the question and not to use material from another lecture unless it clearly labels that material as indirect evidence.

### Question compared

I compared the same question before and after the prompt change:

> What are the four steps of the Lecture 9 exercise?

### Before

The answer incorrectly described the Lecture 8 exercise:

1. Run a quality gate and record a run in MLflow.
2. Remove source instructions and check that the gate stops.
3. Use runs and traces to identify the cause.
4. Restore the original state and pass the gate.

The trace retrieved `第8回_演習資料` and related Lecture 8 materials.

Before prompt identifier:

`e8bc154203bc`

### After

The answer still described the Lecture 8 exercise, although the wording and step numbering changed. It again referred to MLflow, gates, runs, reverting changes, and stopping Codespaces.

The trace again retrieved:

- `第8回_演習資料`
- `第8回 演習資料_予習用`

The answer cited `第8回_演習資料`.

After prompt identifier:

`cd4bd46e374b`

### Differences and observations

The prompt change did not correct the main problem. The answer remained focused on Lecture 8 rather than Lecture 9. The retrieved evidence also remained from the wrong lecture.

This suggests that the problem may be related not only to the system prompt but also to search or indexing. In particular, the search terms “Lecture 9” and “exercise” produced results from other lectures. A prompt-only instruction was not sufficient to force retrieval of the correct lecture material.

The before-and-after comparison was therefore:

- Before: incorrect Lecture 8 answer.
- After: still an incorrect Lecture 8 answer.
- Main result: no meaningful improvement in lecture disambiguation.

## Homework

- Level — Basic

### Method

I created and evaluated 10 questions about the course materials. For each answer, I assigned one of three ratings:

- ○ — satisfactory;
- △ — partially satisfactory;
- × — incorrect or substantially unsupported.

I also recorded a short note and categorized the failures.

### Basic evaluation results

| # | Question | Rating | Brief note |
|---|---|---|---|
| 1 | What are the four steps of the Lecture 9 exercise? | × | Wrong lecture retrieved; answer described Lecture 8. |
| 2 | What file is submitted for the Lecture 9 homework? | △ | Correct file path, but evidence came from Lecture 8 and wording was imprecise. |
| 3 | What should be compared after changing the system prompt? | × | Answer was not captured; trace had no citations or answer basis. |
| 4 | What is the purpose of the Lecture 9 exercise? | × | The answer described the Lecture 8 MLflow/run/quality-gate exercise. It did not describe Lecture 9's prompt-change and before/after comparison. |
| 5 | What command starts the local open-quri application? | × | The answer did not give the repository command and instead provided generic FastAPI and Streamlit commands. The relevant command is `pnpm dev`; on Windows Git Bash, `bash scripts/dev.sh` also works. |
| 6 | Where is the system prompt that should be changed? | × | The answer gave the wrong Lecture 8 path, `app/agent.py`. The Lecture 9 file is `packages/chat-core/src/quri_chat_core/infrastructure/pydantic_ai_engine.py`. |
| 7 | Where are the traces stored? | × | The answer incorrectly referred to MLflow. Lecture 9 traces appear in the demo-api terminal and `apps/demo-api/data/traces.jsonl`. |
| 8 | What are the three homework levels for Lecture 9? | ○ | Correctly identified Basic, Implementation, and Advanced. |
| 9 | How many questions are required for the Basic homework? | × | Incorrectly said one question. Basic requires at least 10 evaluation questions. |
| 10 | Can the Basic homework be completed using Quri without running open-quri locally? | × | The answer said the materials were unclear, but the Lecture 9 transcript explicitly says that Basic can be completed by asking Quri 10 questions without starting open-quri locally. |

### Final rating counts

| Rating | Count |
|---|---:|
| ○ | 1 |
| △ | 1 |
| × | 8 |
| Total | 10 |

### Failure categories and counts

| Failure category | Count |
|---|---:|
| Wrong lecture or irrelevant material retrieved | 4 |
| Wrong file path or command | 2 |
| Wrong trace location/tool | 1 |
| Incorrect homework requirement | 1 |
| Correct answer | 1 |
| Correct file answer with weak evidence or imprecise wording | 1 |

### Observations and questions

The evaluation produced 1 satisfactory answer, 1 partially satisfactory answer, and 8 unsatisfactory answers. The most common problem was retrieval of material from the wrong lecture, especially Lecture 8 material about MLflow, quality gates, runs, and reverting changes.

The system also gave incorrect technical details, including the system-prompt file, trace location, startup command, and Basic homework requirement. Several answers were fluent but unreliable because they were based on irrelevant or weak evidence.

The most important improvement area is lecture disambiguation. Search should prioritize the requested lecture number and should avoid using another lecture's material unless it is clearly identified as indirect evidence.

Remaining questions:

- Can the retrieval system filter results by lecture number?
- Why does a question containing “Lecture 9” repeatedly retrieve Lecture 8 materials?
- Can the system return “insufficient evidence” instead of answering from another lecture?
