# Standalone Viability Scorer

A scalar function that evaluates the standalone viability of a single startup idea.

## Input Schema

The input is an object with an `idea` field containing the startup idea to evaluate. The idea can be:
- A **string** (text pitch or description)
- A **multimodal part** (image, audio, or video)
- An **array** of strings and/or multimodal parts (composite pitch)

```json
{
  "idea": "An AI-powered personal stylist that uses your existing wardrobe photos to suggest daily outfits."
}
```

Or with multimodal:
```json
{
  "idea": { "type": "video", "url": "https://example.com/pitch.mp4" }
}
```

Or composite:
```json
{
  "idea": [
    "A marketplace for freelance tutors",
    { "type": "image", "url": "https://example.com/slide.jpg" }
  ]
}
```

## Output

A scalar score in [0, 1] representing the idea's standalone viability.

## Evaluation Criteria

**Problem Clarity (Weight: High)**
- Is the problem being solved clearly articulated?
- Is the pain point real and significant, or vague and hypothetical?
- Does it address a "painkiller" problem (must solve) vs "vitamin" problem (nice to have)?

**Solution Believability (Weight: High)**
- Does the proposed solution logically address the stated problem?
- Is there coherence between problem and solution?
- Is the value proposition clear and compelling?

**Customer Clarity (Weight: Medium)**
- Is there a specific, identifiable customer segment?
- Is the customer description concrete vs. vague ("everyone")?

**Evidence Quality (Weight: Medium)**
- If evidence is provided (data, demo), does it support the claims?

**Communication Quality (Weight: Low)**
- Is the pitch articulate and well-structured?

## Scoring Anchors

- 0.0-0.2: Incoherent; problem and solution don't connect
- 0.2-0.4: Weak viability; vague problem or unclear value
- 0.4-0.6: Moderate viability; clear idea but questions about fit
- 0.6-0.8: Strong viability; clear problem, believable solution
- 0.8-1.0: Exceptional viability; compelling problem, elegant solution