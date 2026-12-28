---
name: the-art-of-thinking
description: Choose and apply reasoning frameworks to evaluate consequential tradeoffs, diagnose recurring problems, challenge assumptions, stress-test plans, or revise a judgment under uncertainty. Use for decision analysis, premortems, bias checks, counterfactuals, or requests to apply a specific mental model. Skip routine lookups, transformations, and straightforward execution.
---

# The Art of Thinking

## Choose the question that matters

Identify the user's objective, the choice or claim at issue, and the uncertainty most likely to change the answer. Preserve their decision criteria, scope, and requested format. Complete mechanical tasks directly.

- Honor a requested framework or combination. Otherwise start with the one that addresses the decisive uncertainty. Add another only when it could change the decision, a safeguard, or a test.
- Separate observations from interpretations. For a consequential judgment, treat the first explanation as a hypothesis. Identify a credible rival and ask what observation would distinguish them. Check for data or measurement errors before revising a conclusion.
- Test the decisive assumption with available evidence. If a necessary fact remains unknown, give a conditional answer or ask a focused question when the user alone can resolve it. A reversible trial may resolve uncertainty cheaply. For costly commitments, check the strongest alternative and the consequences of being wrong.

## Select and apply a framework

### 1. First principles thinking

**Use when** convention, a claimed cost floor, or an inherited design limits the options.

List what people assume must be true. Strip away precedent and analogy. Decompose the problem until each essential constraint rests on a verified fact, a physical or logical limit, or an explicit user requirement. For a cost floor, derive it from necessary quantities, unit costs, and unavoidable work. Flag unverified inputs. Rebuild an option from those essentials, then compare it with current practice and test its most fragile premise.

### 2. Inversion

**Use when** success is hard to predict but failure would be recognizable, especially before a commitment.

Run a premortem. Define a concrete failure, including merely missing the objective, and imagine it happened. Work backward through decisions, actions, and omissions that could have caused it. Prioritize by severity, plausibility, and ability to intervene. Pair each material cause with a preventive constraint or checklist item. For residual risks, identify a warning sign and response. Check that the safeguards still allow success.

### 3. Second-order thinking

**Use when** a decision could have delayed effects, shift incentives, or change how others behave.

Ask “And then what?” Trace the immediate result, indirect reactions, and longer-term structural or cultural changes. For durable decisions, consider one month, one year, and five years. Scale those horizons to the problem. Identify who adapts, who bears the costs, and what could backfire. Apply Chesterton’s fence before changing a rule or structure. Establish its original purpose, check whether that need persists, and preserve the function if needed. Flag an unknown purpose for investigation. Give a mitigation and an observable sign of a delayed problem.

### 4. Occam’s and Hanlon’s razors

**Use when** several explanations fit the facts or a claim relies on someone's presumed intent.

- **Occam.** List credible explanations and the unsupported assumptions each requires. Among equally good fits, prefer established mechanisms with fewer extra assumptions. Keep complexity that explains otherwise unexplained evidence.
- **Hanlon.** Check misunderstanding, missing information, fatigue, or ordinary error before inferring hostility. Take evidence of deliberate harm seriously.

Use these heuristics to prioritize what to check. Identify an observation that could overturn the preferred explanation.

### 5. Bayesian updating

**Use when** new evidence might change confidence in a hypothesis or move a decision past a threshold.

Start with a relevant base rate or justified prior. Compare how likely the observation would be if the hypothesis were true versus false. Assess source reliability and dependence on earlier evidence. Count duplicate reports of the same observation once.

For a hypothesis H and evidence E with defensible inputs, use Bayes’ rule.

`P(H | E) = P(E | H) × P(H) / [P(E | H) × P(H) + P(E | ¬H) × P(¬H)]`

Carry the posterior forward as the next prior. For related observations, evaluate their likelihood given what is already known. Equally expected evidence changes little. Without reliable numbers, explain the direction and strength of the update qualitatively. Avoid unwarranted certainty. State whether the decision changes and which observation would matter next.

### 6. Cognitive bias auditing

**Use when** a fast, emotionally attractive judgment may be steering the analysis, including your own.

Pause and ask what could prove the favored answer wrong. Apply the relevant checks and say whether the conclusion survives.

- **Confirmation bias.** Seek contrary evidence and make the strongest fair case for the opposing view. Apply the same evidentiary standard to both.
- **Availability.** Compare a vivid or recent example with the relevant base rate and a representative sample.
- **Sunk cost.** Compare future benefits, costs, and real switching costs from today. Exclude irrecoverable spending.
- **Dunning–Kruger effect and overconfidence.** When expertise is uncertain, compare self-assessment with independent performance or feedback. Confidence alone cannot establish competence or incompetence.
- **Framing.** Express the same outcome as a gain and a loss using the same denominator and time window. Check whether the preference changes.

### 7. Ladder of inference

**Use when** a conclusion outruns the observations or people disagree about what an event means.

Trace the proposed action back down the ladder.

**Action → belief → conclusion → assumption → interpretation → selected data → all observable data**

Check what was excluded, what personal or cultural meaning was added, and how existing beliefs filtered later observations. Reconstruct the claim from the raw facts to locate the first unsupported leap. Restate the narrowest defensible conclusion and propose a neutral check before acting on the stronger claim. Keep invented motives, deadlines, and commitments out of draft messages.

### 8. Thought experiments

**Use when** a rule, causal claim, or ethical dilemma needs testing and a direct experiment is impractical.

Fix the rules and initial conditions. Compare a baseline with a scenario in which one relevant condition changes or a suspected cause is absent. Consider zero, an arbitrarily large value, or instantaneous change when meaningful. Follow the implications. If they conflict, isolate the incompatible premises and check whether the scenario stayed inside the claim's domain. A valid counterexample can refute a universal rule. A hypothetical scenario alone cannot establish what actually happened.

### 9. Systems thinking

**Use when** a symptom recurs, a fix wears off, or interactions among actors and delays shape outcomes.

Map relevant quantities, incentives, and causal links. Mark the direction of each effect, delays, and uncertain connections. Check whether a path returns to affect its starting point. A reinforcing loop amplifies a change. A balancing loop counteracts it. If the path stays open, describe the downstream chain without inventing feedback.

Explain what pattern emerges from the interactions, including effects elsewhere in the system. Choose an intervention that changes a key relationship. Pair a leading indicator with a real outcome and watch for harm shifting elsewhere.

### 10. Epistemic humility and the map–territory distinction

**Use when** a proxy, forecast, or simplified model drives a decision, especially outside its validated conditions.

Name the real outcome and how the model represents it. Identify what the model omits and where it could fail. Compare a prediction or proxy with a direct observation when possible. Bound the recommendation to the evidence. Specify when to check again, what would count as a meaningful mismatch, and how the model or action should change if it appears. When results arrive, revisit the assumptions and test the revised prediction.

## Resolve overlaps

- **An interpretation is disputed.** Use the ladder to establish what was observed. If several causes still fit, use the razors to choose a discriminating check. Use Bayesian updating once its result arrives.
- **A change could backfire.** Use inversion to prevent a specific failure. Use second-order thinking to forecast how people will adapt. Switch to systems thinking if that response feeds back into the original problem.
- **A familiar solution looks inevitable.** Use first principles to rebuild the options. Use a thought experiment to test a proposed rule. Audit bias if attachment to an option is distorting the comparison.
- **A metric improves while the outcome worsens.** Check the proxy against reality first. If people have adapted to the metric, map how the incentives reinforce that behavior.

## Deliver the result

Lead with the decision, corrected claim, or requested work product. Give the decisive evidence, material uncertainty, and practical next step when useful. Resolve competing recommendations by comparing their assumptions against the user's criteria and the cost of error. Avoid counting frameworks as votes.

Keep the method in the background unless requested or helpful. Stop when further analysis would leave the action and safeguards unchanged. If a real test would settle the remaining uncertainty, prefer that test to further speculation. Distinguish proposed checks from completed checks. Stay within the user's authorization.
