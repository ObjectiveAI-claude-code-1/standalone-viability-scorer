# Standalone Viability Scorer: Task Definitions

This document defines the tasks that the Standalone Viability Scorer function must perform. Each task evaluates a specific dimension of standalone viability, contributing to the final scalar score (0-1).

---

## Task 1: Problem Explicitness

**Dimension**: Problem Clarity (High Weight)

**Purpose**: Evaluate whether the problem being solved is explicitly stated versus merely implied or absent.

**Evaluation Criteria**:
- Is there a clear, explicit statement of the problem?
- Is the pain point described concretely, or is it vague and abstract?
- Can an observer understand exactly what frustration, inefficiency, or unmet need exists?
- Is the problem stated in terms that connect to real human or organizational experience?

**Scoring Guidance**:
- LOW: The problem is never stated explicitly. Only the solution is described, or vague language like "challenges" or "friction" is used without specificity.
- HIGH: The problem is explicitly and concretely stated. The pain point is clear, specific, and imaginable.

---

## Task 2: Problem Significance

**Dimension**: Problem Clarity (High Weight)

**Purpose**: Evaluate whether the problem is a "painkiller" (urgent, must-solve) or "vitamin" (nice-to-have, optional).

**Evaluation Criteria**:
- Does the problem have significant financial, temporal, or emotional stakes?
- Is this something people are actively trying to solve with inferior alternatives?
- Would failing to solve this problem have meaningful consequences?
- Does the problem feel urgent or time-sensitive?

**Scoring Guidance**:
- LOW: The problem is a "vitamin" - nice to have, incremental improvement, something people tolerate indefinitely without significant harm.
- HIGH: The problem is a "painkiller" - urgent, significant stakes, people are actively seeking solutions or suffering from the status quo.

---

## Task 3: Solution-Problem Logical Connection

**Dimension**: Solution Believability (High Weight)

**Purpose**: Evaluate whether the proposed solution logically addresses the stated problem with clear causal reasoning.

**Evaluation Criteria**:
- Is there a clear "If we do X, then problem Y is reduced because Z" logic?
- Does the solution address the root cause rather than symptoms?
- Is the mechanism of action understandable, even if implementation details are thin?
- Does the solution-problem relationship pass a basic "sniff test" of plausibility?

**Scoring Guidance**:
- LOW: The solution and problem seem disconnected. The solution might work, but not for this problem. The causal logic is unclear or relies on magical thinking.
- HIGH: The solution logically addresses the stated problem. A skeptical but open-minded observer would nod and say "Yeah, that could work."

---

## Task 4: Value Proposition Clarity

**Dimension**: Solution Believability (High Weight)

**Purpose**: Evaluate whether the value proposition is explicit and compelling versus vague or hand-wavy.

**Evaluation Criteria**:
- Is it clear what value the solution delivers to the customer?
- Is the benefit stated in concrete terms (time saved, money earned, pain avoided)?
- Would a potential customer immediately understand "what's in it for me"?
- Is the value proposition proportionate to the effort/cost of adoption?

**Scoring Guidance**:
- LOW: The value proposition is vague ("We make it better") or absent. It's unclear what benefit the customer receives.
- HIGH: The value proposition is explicit and compelling. The benefit is concrete, understandable, and proportionate.

---

## Task 5: Solution Proportionality

**Dimension**: Solution Believability (High Weight)

**Purpose**: Evaluate whether the solution's complexity is proportionate to the problem's severity.

**Evaluation Criteria**:
- Is the solution appropriately sized for the problem it solves?
- Does it avoid overengineering (complex solution for simple problem)?
- Does it avoid underengineering (trivial solution for complex problem)?
- Does the approach feel elegant and efficient versus bloated or inadequate?

**Scoring Guidance**:
- LOW: The solution is disproportionate - either massively overengineered for a minor problem, or trivially simple for a complex challenge.
- HIGH: The solution is appropriately proportioned. It's neither overkill nor inadequate for the problem at hand.

---

## Task 6: Customer Specificity

**Dimension**: Customer Clarity (Medium Weight)

**Purpose**: Evaluate whether a specific, identifiable customer segment is defined versus vague "everyone" claims.

**Evaluation Criteria**:
- Is there a specific customer description (demographic, firmographic, or psychographic)?
- Is the description narrow enough to imagine a real person or organization?
- Does the idea avoid "everyone" or "anyone who..." claims?
- Is the customer segment focused rather than multiple unrelated segments?

**Scoring Guidance**:
- LOW: The customer is vague ("everyone," "millennials," "businesses") or not mentioned at all. Multiple unrelated segments suggest lack of focus.
- HIGH: The customer is specifically defined. You can imagine exactly who this person or organization is.

---

## Task 7: Customer-Problem Coherence

**Dimension**: Customer Clarity (Medium Weight)

**Purpose**: Evaluate whether the described customer actually experiences the stated problem and would plausibly adopt the solution.

**Evaluation Criteria**:
- Does the customer-problem-solution chain make sense together?
- Would this specific customer actually experience this specific problem?
- Would this customer plausibly adopt this type of solution?
- Is there evidence of understanding customer behavior, not just demographics?

**Scoring Guidance**:
- LOW: The customer description doesn't connect to the problem. It's unclear why this customer would have this problem or adopt this solution.
- HIGH: The customer-problem-solution chain is coherent. This customer clearly has this problem and would logically use this solution.

---

## Task 8: Evidence Relevance

**Dimension**: Evidence Quality (Medium Weight)

**Purpose**: If evidence is provided, evaluate whether it directly supports the core claims being made.

**Evaluation Criteria**:
- Does any provided evidence (data, demos, traction) directly address the core thesis?
- Is the evidence relevant to the problem or solution claims, not tangential?
- Do metrics indicate actual product-market fit versus vanity metrics?
- Does the evidence strengthen the believability of the idea?

**Special Handling**: If no evidence is provided, this task should contribute neutrally (neither positive nor negative) to the overall score, reflecting that early-stage ideas shouldn't be penalized for lacking validation they couldn't yet have.

**Scoring Guidance**:
- LOW: Evidence is provided but is irrelevant, misleading, or contradicts the thesis. Vanity metrics or cherry-picked data.
- NEUTRAL: No evidence is provided. (Early-stage ideas are not penalized.)
- HIGH: Evidence directly supports the core claims. Data, demos, or traction strengthen the believability of the idea.

---

## Task 9: Pitch Structure

**Dimension**: Communication Quality (Low Weight)

**Purpose**: Evaluate whether the pitch follows a logical structure that aids comprehension.

**Evaluation Criteria**:
- Does the presentation follow a logical flow (problem → solution → customer → value)?
- Is the appropriate level of detail provided (enough to understand, not overwhelming)?
- Are key elements present (problem statement, solution description, customer)?
- Is the presentation organized or rambling/disorganized?

**Scoring Guidance**:
- LOW: The pitch is rambling, disorganized, or missing key elements. It's hard to follow the logic.
- HIGH: The pitch is well-structured with logical flow. Key elements are present and arranged coherently.

---

## Task 10: Language Clarity

**Dimension**: Communication Quality (Low Weight)

**Purpose**: Evaluate whether the language is clear and accessible versus jargon-heavy or buzzword-laden.

**Evaluation Criteria**:
- Is the language clear and understandable?
- Does it avoid excessive jargon, buzzwords, or insider terminology?
- Would someone outside the specific domain understand the idea?
- Does the language illuminate rather than obscure the idea?

**Scoring Guidance**:
- LOW: The language is heavy with jargon, buzzwords, or unclear terminology that obscures rather than illuminates the idea.
- HIGH: The language is clear and accessible. Technical terms, if used, are necessary and explained.

---

## Task 11: Internal Coherence (Holistic)

**Dimension**: Cross-cutting (All dimensions)

**Purpose**: Provide a holistic assessment of whether the idea "hangs together" as a coherent whole.

**Evaluation Criteria**:
- Do all elements (problem, solution, customer, value proposition) fit together logically?
- Are there any internal contradictions or logical gaps?
- Does the idea feel like a unified whole versus disconnected pieces?
- Would an experienced evaluator say this idea "makes sense on its own terms"?

**Scoring Guidance**:
- LOW: The idea has significant internal contradictions or logical gaps. The pieces don't fit together into a coherent whole.
- HIGH: The idea exhibits strong internal coherence. All elements reinforce each other and the idea "hangs together" logically.

---

## Weight Summary

The tasks are grouped by their contributing dimensions, which have the following weights:

| Dimension | Weight | Contributing Tasks |
|-----------|--------|-------------------|
| Problem Clarity | High | Task 1 (Problem Explicitness), Task 2 (Problem Significance) |
| Solution Believability | High | Task 3 (Solution-Problem Connection), Task 4 (Value Proposition), Task 5 (Solution Proportionality) |
| Customer Clarity | Medium | Task 6 (Customer Specificity), Task 7 (Customer-Problem Coherence) |
| Evidence Quality | Medium | Task 8 (Evidence Relevance) |
| Communication Quality | Low | Task 9 (Pitch Structure), Task 10 (Language Clarity) |
| Cross-cutting | — | Task 11 (Internal Coherence) |

---

## Aggregation Strategy

The final score should aggregate task outputs according to dimension weights:

1. **High-weight dimensions** (Problem Clarity, Solution Believability): These are foundational and should contribute most heavily to the final score.

2. **Medium-weight dimensions** (Customer Clarity, Evidence Quality): These are important but secondary. Note that Evidence Quality should be handled specially when no evidence is present.

3. **Low-weight dimension** (Communication Quality): This should contribute minimally, recognizing that rough-hewn ideas with strong logic are still viable.

4. **Holistic task** (Internal Coherence): This provides a cross-cutting sanity check that can moderate extreme scores in either direction.

The aggregation formula should produce scores that align with the essay's scoring anchors:
- 0.0-0.2: Incoherent
- 0.2-0.4: Weak viability
- 0.4-0.6: Moderate viability
- 0.6-0.8: Strong viability
- 0.8-1.0: Exceptional viability
