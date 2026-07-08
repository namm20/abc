# Prompt Logic — Task 1

## Prompt 1: Homepage Copy

**Prompt used:**
> You are an experienced website copywriter. Write homepage copy for [BUSINESS NAME], a [BUSINESS TYPE] located in [CITY]. The target audience is [AUDIENCE]. Tone should be [TONE]. Include: (1) a headline with a clear value proposition, (2) a 2-3 sentence subheadline expanding on it, (3) a short "why choose us" section with 3 bullet points, (4) a closing line that motivates action. Keep total copy under 150 words. Do not use generic phrases like "welcome to" or "we are passionate about."

**Why this prompt works:**
- Assigns a persona (copywriter) to anchor the writing style
- Forces a clear structure (headline → subheadline → proof → action) instead of a wall of text
- Explicitly bans generic filler phrases, which is the #1 failure mode of AI-generated web copy
- Word limit keeps output website-ready rather than essay-length

---

## Prompt 2: Service Page Descriptions

**Prompt used:**
> Write a service page description for [SERVICE NAME] offered by [BUSINESS NAME]. Audience: [AUDIENCE]. Tone: [TONE]. Structure: a one-line service summary, 3-4 sentences explaining what's included and the outcome/benefit (not just features), and one line addressing a common hesitation or objection. Keep it under 120 words.

**Why this prompt works:**
- Separates "features" from "outcomes" explicitly, which pushes the AI toward benefit-led copy instead of a feature list
- Including an objection-handling line makes the copy conversion-focused, not just descriptive

---

## Prompt 3: CTA Sections

**Prompt used:**
> Write 3 different CTA (call-to-action) section variants for [BUSINESS NAME]'s website: one for a "Contact Us" section, one for a "Book Now" section, and one for a "Free Enquiry" section. Each should have a short headline (under 8 words) and a 1-sentence supporting line. Tone: [TONE]. Make each CTA feel like a natural next step, not a hard sell.

**Why this prompt works:**
- Splitting into 3 named CTA types forces variety instead of one generic "Contact us today!" repeated everywhere
- The "natural next step, not a hard sell" instruction is what keeps local-business copy from sounding like a used-car ad

---

## Iteration Notes
- First-pass homepage outputs for the clinic initially sounded too similar to the café's tone. Added explicit tone descriptors ("clinical, reassuring, expert" vs "warm, casual, community-first") to the prompt variables, which fixed the tone bleed.
- Removed the phrase "state-of-the-art" after it appeared in 3 of 4 first-draft outputs — a sign of AI over-reliance on stock phrases. Re-prompted with "avoid buzzwords like 'state-of-the-art' or 'cutting-edge.'"
