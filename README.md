# Standalone Viability Scorer

A scalar function that evaluates the standalone viability of a single startup idea, returning a score from 0 to 1.

## Purpose

This function provides an objective assessment of whether a startup idea "hangs together" as a coherent, viable concept. It evaluates the internal consistency and presentation quality of an idea based solely on the information provided, without requiring external market research or comparisons.

## Input

The function accepts a startup idea in multiple formats:
- **Text string**: A written pitch, description, or concept statement
- **Image**: A visual presentation (pitch deck slide, product mockup, diagram)
- **Video**: A video pitch, demo, or explainer
- **Audio**: A verbal pitch or description

### Example Inputs

```json
{"idea": "An AI-powered personal stylist that uses your existing wardrobe photos to suggest daily outfits based on weather, calendar, and personal style preferences."}
```

```json
{"idea": {"type": "video", "url": "https://example.com/pitch.mp4"}}
```

## Output

A scalar score in the range [0, 1] representing standalone viability:

| Score Range | Interpretation |
|-------------|----------------|
| 0.0 - 0.2 | Incoherent; problem and solution don't connect |
| 0.2 - 0.4 | Weak viability; vague problem or unclear value |
| 0.4 - 0.6 | Moderate viability; clear idea but questions remain |
| 0.6 - 0.8 | Strong viability; clear problem, believable solution |
| 0.8 - 1.0 | Exceptional viability; compelling problem, elegant solution |

## Evaluation Dimensions

The scorer evaluates ideas across 5 dimensions with 11 specific criteria:

### 1. Problem Clarity (High Weight)
- **Problem Explicitness**: Is the problem explicitly stated vs implied?
- **Problem Significance**: Is this a "painkiller" (must solve) vs "vitamin" (nice to have)?

### 2. Solution Believability (High Weight)
- **Solution-Problem Connection**: Does the solution logically address the problem?
- **Value Proposition Clarity**: Is the benefit to customers clear and concrete?
- **Solution Proportionality**: Is the solution appropriately sized for the problem?

### 3. Customer Clarity (Medium Weight)
- **Customer Specificity**: Is a specific customer segment identified?
- **Customer-Problem Coherence**: Does the customer actually have this problem?

### 4. Evidence Quality (Medium Weight)
- **Evidence Relevance**: If evidence is provided, does it support the claims?

### 5. Communication Quality (Low Weight)
- **Pitch Structure**: Is the presentation logically organized?
- **Language Clarity**: Is the language clear and accessible?
- **Internal Coherence**: Does the idea "hang together" as a whole?

## Methodology

The function uses charitable rigor: it gives credit for implied logic when clear, while requiring substance over buzzwords. A rough-hewn idea with strong internal logic scores higher than a polished pitch with contradictions.

## Current Limitations

- **Array/Composite Input**: The SPEC describes support for composite pitches (arrays of text and multimodal parts), but this is not currently supported due to Starlark expression limitations. Single-format inputs (text, image, video, or audio) are fully supported.

## Use Cases

- Pre-screening startup pitches before deeper analysis
- Providing rapid feedback on idea articulation
- Benchmarking pitch quality across a portfolio
- Training founders to better articulate their concepts
