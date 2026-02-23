# Task

Your task is to summarize the papers in the "Raw" folder, and place summary markdowns for each paper in the "Summaries" Folder.
Then, in the findings.md, fill in the table with the papers' information according to the table column definitions.

# Summarizing Instructions

OUTPUT RULES:

- Output in the exact Markdown template below.
- Be concise but include explicit numbers/units where available.
- Prefer direct phrases from the text (paraphrase lightly; do not quote long passages).
- If multiple experiments/variants exist, summarize the main one first, then list others under "Ablations / Variants".
- If the paper reports multiple metrics, list all that are tied to the main claim.
- If results are only qualitative, say that explicitly.

MARKDOWN TEMPLATE (USE EXACT HEADERS):

## 1) What the experiment claims to solve

- Problem:
- Why it matters (stated motivation):
- Claimed contribution / novelty:

## 2) Method used to solve it

- Approach type: (e.g., heuristic / optimization / simulation / machine learning / deep learning / RL / hybrid)
- High-level method summary (2–4 bullets):
- System / architecture (if applicable):
- Baselines compared against:

## 3) If machine learning was used

- ML used?: Yes/No
- Task type: (classification / regression / RL / imitation / forecasting / etc.)
- Model / algorithm: (exact name(s))
- Input data / features:
- Labels / targets / reward signal:
- Dataset source: (real-world / simulator / public dataset / proprietary) + name if given
- Train/val/test split or evaluation protocol:
- Training details: (loss/reward, optimizer, epochs/steps, key hyperparameters) — only if stated

## 4) Experimental setup

- Environment / simulator / platform:
- Scenario description:
- Key assumptions:
- Hardware / runtime (if stated):

## 5) Results (include explicit metrics)

- Primary metrics reported:

**  **- Metric name: value (units), and direction (higher/lower is better) if stated

- Best result achieved:
- Baseline results (numbers if provided):
- Statistical reporting: (CI, std, p-values) or "Not specified"
- Ablations / Variants:

**  **- Variant: key change → metric outcomes

## 6) Conclusion: did it work?

- Authors’ conclusion (1–3 bullets):
- Evidence strength: (Strong / Moderate / Weak) based only on reported experiments
- Main limitations / failure cases mentioned:
- Open questions / future work stated:

## 7) One-sentence takeaway

- Takeaway:
