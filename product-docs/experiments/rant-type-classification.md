# Experiment: Rant-type classification

Status: proposed, not yet run · Updated: 2026-12-26

## What it tries

Whether rant can detect a rant's type (vent, journal and memory, brainstorm, plan and decide) accurately enough that the person never has to tag their own rants.

Nir decided that rant detects the type automatically (P-017) and that we evaluate how accurate it is before deciding whether the person has to tag it themselves. This experiment is that evaluation. It also tests whether the four types are the right set: if the classifier and the person keep disagreeing on the same pair of types, those types may not be distinguishable.

## Setup

- **Material:** transcripts of real rants and a few scripted ones, at least 60 in total, with at least 10 of each type. Reuse the recordings from the [recording length trials](recording-length-trials.md) and add short ones, since many real rants are a minute or two. Include **mixed** rants on purpose, such as a vent that turns into a plan, because real speech does that.
- **The person's own label:** right after recording each rant, the person who made it picks the type, or "mixed" with the two main types. This is the reference.
- **A second labeller:** another person labels a sample of 20 transcripts without seeing the first label. This shows how much people agree with each other, which is the ceiling for the classifier.
- **Classifier variants:**
  - A cloud model, with a prompt that describes the four types and what analysis each leads to.
  - A small on-device model, as a candidate for the private mode later.
  - Both asked for a single type, and asked for a type plus a confidence.
- **Baseline for comparison:** the second labeller's agreement with the person.

## How to run it

1. Collect the rants and the person's labels. Do not show anyone the classifier's answers until all labels are in.
2. Run each classifier variant on every transcript and record the type, the confidence, and the model and prompt version.
3. Build a confusion table: for each pair of types, how often the classifier said B when the person said A.
4. Read every disagreement and sort it as: classifier wrong, person's label debatable, or genuinely mixed.
5. Repeat on the first 20 real rants from each of the first users in the [connecting the dots](connecting-the-dots.md) trial.

## What is measured

- **Agreement with the person's label,** overall and per type.
- **Agreement between two people,** on the sample, as the ceiling.
- **Confusion pairs:** which two types get mixed up most.
- **Mixed rants:** how the classifier handles them: does it pick the main type, or the wrong one.
- **Confidence calibration:** when the classifier reports high confidence, is it right? This decides whether low-confidence rants can be sent to the person for tagging.
- **Cost of a wrong type:** for the 10 worst disagreements, how different is the analysis that rant would have produced, as judged by the person. A wrong label that gives nearly the same analysis is cheap, and that is what the types were designed around.

## What counts as success

Proposed thresholds, not agreed.

| Measure | Pass | Partial | Fail |
|---|---|---|---|
| Agreement with the person, overall | 85% or more, or within 5 points of two people agreeing with each other | 70% to 85% | under 70% |
| Agreement in every single type | 70% or more | 50% to 70% in one type | under 50% in any type |
| Wrong type that changes the analysis noticeably | 5% of rants or fewer | 5% to 15% | over 15% |
| Confidence when right versus wrong | At least 90% right when the classifier reports high confidence | 80% to 90% | under 80% |

## What to do with the result

- **Pass:** keep automatic classification. The person can still change a type afterwards (Flow 5), and no tagging step is added. Update P-017 in [decisions.md](../decisions.md).
- **Partial because of low-confidence rants:** keep automatic detection and ask the person to confirm the type only when confidence is low. Capture stays one gesture, and the question comes later.
- **Partial because two types are confused:** consider merging them. The types were chosen so the analysis is the same within a type, so types that cannot be told apart may really be one. Rerun with the merged set.
- **Fail:** ask the person to tag their own rants, as an optional step after recording, and use the detected type only as a suggestion. Record the decision with Nir.
- **Mixed rants are common and badly handled:** consider letting a rant carry more than one type, or splitting it into parts before classifying.

## Results

Not run yet. Add a dated block here with the confusion table, the agreement numbers, the human ceiling, and the decision on tagging.
