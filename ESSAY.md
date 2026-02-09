# Standalone Viability Scorer: An Essay on Evaluating Startup Ideas in Isolation

## Purpose and Philosophy

The Standalone Viability Scorer exists to answer a deceptively simple question: *Does this startup idea make sense on its own terms?* This is not a question about market size, competitive landscape, or team capability—those are important, but they come later. The standalone viability question asks whether the idea, as articulated, possesses internal coherence and logical soundness. Can an observer understand what problem is being solved, for whom, and why the proposed solution might work?

This function serves as a first-pass filter in startup evaluation. It operationalizes the intuition that experienced investors develop when they say an idea "makes sense" or "doesn't hang together." By decomposing this intuition into evaluable dimensions, we can provide consistent, explainable assessments of startup ideas regardless of their domain, stage, or presentation format.

The philosophy underlying this scorer is one of **charitable rigor**. We evaluate ideas charitably—assuming good faith and giving credit for clarity even when execution details are thin. But we are rigorous in requiring that the fundamental logic be sound. An idea need not be fully formed to score well; it must simply demonstrate that its creator has thought clearly about the problem-solution relationship.

## Input: The Startup Idea

The input to this function is intentionally flexible. A startup idea can be expressed in many forms:

- **A text pitch**: A sentence, paragraph, or page describing the idea
- **A visual presentation**: A pitch deck slide, product mockup, or diagram
- **A video**: A recorded pitch, demo, or explainer
- **A composite**: Any combination of the above

This multimodal flexibility reflects the reality that startup ideas are communicated in diverse formats. A napkin sketch may capture an idea as well as a polished deck. The scorer must evaluate the idea itself, not the production quality of its presentation (though communication quality does factor in at a lower weight, as clarity of expression often reflects clarity of thought).

The key constraint is that we evaluate the idea **in isolation**. We do not consider who is presenting it, what resources they have, or how the market has evolved. We ask only: given what is presented here, does this idea exhibit standalone viability?

## Output: A Scalar Viability Score

The output is a single number between 0 and 1, representing the idea's standalone viability. This scalar simplicity is intentional. While the internal evaluation considers multiple dimensions, the final output collapses these into a single signal that can be used for:

- **Filtering**: Quickly separating coherent ideas from incoherent ones
- **Ranking**: Comparing multiple ideas on a common scale
- **Tracking**: Measuring how an idea's articulation improves over iterations

The scoring anchors provide interpretive guidance:

| Score Range | Interpretation |
|-------------|----------------|
| 0.0–0.2 | **Incoherent**: Problem and solution don't connect; idea lacks basic logical structure |
| 0.2–0.4 | **Weak viability**: Vague problem articulation or unclear value proposition |
| 0.4–0.6 | **Moderate viability**: Clear idea but significant questions about problem-solution fit |
| 0.6–0.8 | **Strong viability**: Clear problem, believable solution, identifiable customer |
| 0.8–1.0 | **Exceptional viability**: Compelling problem, elegant solution, strong internal coherence |

These anchors are not arbitrary cutoffs but reflect meaningful qualitative distinctions in how investors and evaluators experience startup ideas.

---

## The Five Dimensions of Standalone Viability

### 1. Problem Clarity (Weight: High)

**What we're evaluating**: Is the problem being solved clearly articulated? Is the pain point real and significant?

Problem clarity is the foundation of standalone viability. An idea without a clear problem is a solution in search of a purpose—a red flag that suggests the founder may be enamored with technology or cleverness rather than customer needs.

**Indicators of high problem clarity:**

- The problem is stated explicitly, not merely implied
- The pain point is specific and concrete ("Freelancers spend 10 hours/month chasing invoices") rather than abstract ("Freelancers have financial challenges")
- The problem is framed in terms of who experiences it and when
- The stakes are clear: what happens if this problem isn't solved?
- The problem feels **real**—an observer can imagine actual humans experiencing it

**Indicators of low problem clarity:**

- The problem is never stated, only the solution
- Vague pain language: "inefficiency," "friction," "challenges," without specificity
- The problem seems hypothetical or manufactured to justify a pre-existing solution
- Universal claims that strain credibility: "Everyone has this problem"
- The "problem" is actually a lack of the proposed solution (circular reasoning)

**The painkiller vs. vitamin distinction:**

A crucial sub-dimension is whether the problem is a "painkiller" (must solve, urgent, high stakes) or "vitamin" (nice to have, incremental improvement). This maps to:

- **Painkiller indicators**: Time-sensitive problems, significant financial or emotional stakes, problems people are already trying to solve with inferior alternatives
- **Vitamin indicators**: "Would be nice if..." framing, optimization rather than necessity, problems people tolerate indefinitely

Painkiller problems support higher viability scores because they suggest stronger demand and willingness to pay. However, a clearly articulated vitamin problem is still valuable—it demonstrates understanding of the customer, even if the market opportunity may be smaller.

### 2. Solution Believability (Weight: High)

**What we're evaluating**: Does the proposed solution logically address the stated problem? Is there coherence between problem and solution?

Solution believability is not about whether the solution will *work* (that requires execution and market validation) but whether it *could* work given the problem as stated. We evaluate logical connection, not technical or business feasibility.

**Indicators of high solution believability:**

- Clear causal logic: "If we do X, then Y problem is reduced because Z"
- The solution addresses the *root* of the problem, not a symptom
- The mechanism of action is understandable, even if details are thin
- The solution is proportionate to the problem (not a nuclear option for a minor annoyance)
- The value proposition is explicit and compelling

**Indicators of low solution believability:**

- Solution and problem seem disconnected—the solution would work, but not for this problem
- Magical thinking: the solution assumes away the hard parts
- Overengineering: the solution is vastly more complex than the problem warrants
- The mechanism of action is unclear or hand-wavy
- The value proposition is vague: "We make it better" without explaining how or why

**The coherence test:**

A useful frame is to ask: *Would a skeptical but open-minded observer, after hearing this idea, nod and say "Yeah, that could work"?* This doesn't require certainty—startups are inherently uncertain—but it requires plausibility. The idea should clear a basic "sniff test" of logical coherence.

**Solution elegance (a sub-factor):**

While not required for viability, solution elegance can push scores higher. An elegant solution is one that:

- Addresses the problem with minimal complexity
- Creates multiple forms of value from a single mechanism
- Has an "of course!" quality—seems obvious in retrospect
- Fits naturally into existing behaviors or systems

### 3. Customer Clarity (Weight: Medium)

**What we're evaluating**: Is there a specific, identifiable customer segment? Can we imagine who would buy this?

Customer clarity bridges problem and solution. A clear problem and believable solution still lack viability if we can't identify who would experience the problem and adopt the solution. Customer clarity is weighted medium because it's important but can sometimes be refined after the core idea is established.

**Indicators of high customer clarity:**

- Specific customer description: "Mid-sized manufacturing companies with 50-500 employees"
- Demographic, firmographic, or psychographic specificity
- The customer description is narrow enough to imagine a real person or organization
- There's evidence of understanding customer behavior, not just demographics
- The customer-problem-solution chain is coherent: this customer has this problem and would use this solution

**Indicators of low customer clarity:**

- "Everyone" or "anyone who..." claims that lack specificity
- Demographic-only descriptions that don't connect to behavior: "Millennials"
- Multiple unrelated customer segments suggesting lack of focus
- The described customer doesn't seem to have the stated problem
- No customer is mentioned at all

**The specificity paradox:**

There's a paradox in customer clarity: ideas that try to serve everyone often serve no one well, while ideas with narrow focus can expand later. Counter-intuitively, a very specific customer description ("Litigation attorneys at AmLaw 200 firms who handle document discovery") often signals *more* viability than a broad one ("Legal professionals"), because it suggests the founder has done real customer development.

### 4. Evidence Quality (Weight: Medium)

**What we're evaluating**: If evidence is provided (data, demonstrations, traction), does it support the claims being made?

Evidence quality is unique among our dimensions because it evaluates something that may or may not be present. An idea can have high standalone viability with no evidence—it's an evaluation of potential, not proof. But if evidence is provided, we evaluate whether it actually supports the thesis.

**Indicators of high evidence quality:**

- Quantitative data that's relevant to the problem or solution
- Demonstrations that show the solution working (even in prototype form)
- Traction metrics that indicate market validation (users, revenue, engagement)
- Third-party validation (press, partnerships, endorsements) that's relevant
- The evidence directly addresses the core claims, not tangential ones

**Indicators of low evidence quality:**

- Vanity metrics that don't indicate product-market fit
- Evidence that's impressive but irrelevant to the core thesis
- Cherry-picked data that doesn't represent the whole picture
- Claims of evidence without actually showing it
- Evidence that contradicts the stated thesis (a significant red flag)

**The absence of evidence:**

When no evidence is provided, this dimension contributes neutrally—it neither helps nor hurts the score. This reflects the reality that many viable ideas are evaluated at stages before evidence can exist. We don't penalize early-stage ideas for being early-stage; we simply don't give them the boost that supporting evidence would provide.

### 5. Communication Quality (Weight: Low)

**What we're evaluating**: Is the pitch articulate and well-structured? Does the presentation communicate the idea effectively?

Communication quality has the lowest weight because we're evaluating the idea, not the presentation. However, it merits inclusion because communication often reflects thinking. A muddled presentation frequently indicates muddled thinking, while a clear, well-structured pitch often signals that the founder has refined their thinking through iteration.

**Indicators of high communication quality:**

- Logical structure: problem → solution → customer → value proposition
- Appropriate detail: enough to understand, not so much as to overwhelm
- Clear language without excessive jargon or buzzwords
- Good use of the chosen medium (whether text, image, or video)
- The presentation is memorable—key points stick

**Indicators of low communication quality:**

- Rambling or disorganized presentation
- Missing key elements (no problem statement, no solution description)
- Excessive jargon that obscures meaning
- Misuse of the medium (e.g., text-heavy slides that should be spoken)
- Forgettable—no clear takeaway

**The "garage pitch" exception:**

Some of the best ideas in history were articulated crudely. "A computer in every home" didn't need a polished deck. We weight communication low to avoid penalizing rough-hewn ideas that nonetheless exhibit strong underlying logic. The other four dimensions matter more.

---

## Evaluation Philosophy: Charitable but Rigorous

Throughout evaluation, we maintain a stance of **charitable rigor**:

**Charitable** means:
- Giving credit for implied logic when explicit statements are absent
- Assuming the best reasonable interpretation of ambiguous statements
- Not penalizing for what's missing if what's present is strong
- Recognizing that early-stage ideas are necessarily incomplete

**Rigorous** means:
- Requiring logical coherence in the problem-solution relationship
- Not accepting buzzwords or hand-waving as substitutes for clear thinking
- Penalizing internal contradictions or obvious logical gaps
- Holding all ideas to the same standard regardless of domain or trend

This balance allows us to identify promising ideas that may be crudely expressed while filtering out polished presentations that lack substance.

---

## Use Cases

The Standalone Viability Scorer serves multiple purposes:

1. **Investor screening**: Quickly filter inbound deal flow to identify ideas worth deeper diligence
2. **Accelerator applications**: Provide consistent first-pass evaluation of applicant ideas
3. **Founder self-assessment**: Help founders understand how their idea reads to outside observers
4. **Iteration tracking**: Measure whether successive versions of a pitch improve in clarity
5. **Educational feedback**: In entrepreneurship courses, provide automated feedback on student ideas

In all cases, the scorer is a *complement* to human judgment, not a replacement. It provides a consistent baseline evaluation that humans can then interrogate, override, or build upon.

---

## What This Scorer Is Not

To clarify scope, this scorer explicitly does **not** evaluate:

- **Market size**: A viable idea might address a small market
- **Competitive landscape**: We evaluate the idea in isolation, not relative to competitors
- **Team capability**: Who's executing is out of scope
- **Timing**: Whether the market is ready is not assessed
- **Financial projections**: Revenue models and unit economics are not evaluated
- **Technical feasibility**: Whether it can be built is not assessed

These factors matter enormously for actual startup success, but they are out of scope for *standalone* viability. This scorer asks only: "Does this idea, as articulated, hang together logically?"

---

## Conclusion: The Value of First-Principles Evaluation

The Standalone Viability Scorer embodies a belief that good ideas have discernible structure. While startup success depends on countless factors beyond the idea itself, a clear and coherent idea is a necessary (if not sufficient) foundation. By decomposing viability into evaluable dimensions and scoring them consistently, we create a tool that:

- Surfaces the strongest ideas from a large pool
- Provides actionable feedback for idea refinement
- Establishes a shared vocabulary for discussing viability
- Enables systematic comparison across diverse ideas

In a domain often dominated by pattern matching and gut instinct, this scorer offers first-principles evaluation. It asks not "Does this look like past successes?" but "Does this make sense on its own terms?" That question, applied rigorously and charitably, is the foundation of all startup evaluation.
