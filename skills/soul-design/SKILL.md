---
name: soul-design
description: Feel-first design agent workflow. Use before building any UI — forces the AI to explore emotion, analogy, and memorable moments before touching pixels. Produces an HTML mockup, self-checks against the Soul rubric, then converts to production code. Triggers on "design this", "build a screen", "create a component", "soul design", "feel-first", or any UI creation request.
license: CC BY-NC-SA 4.0
metadata:
  author: srinitya
  version: "1.0.0"
---

# Soul Design — Feel First, Then Build

AI defaults to pattern-matching. Ask it to "build a settings page" and it generates whatever "settings page" looks like in its training data — centered, symmetrical, generic. The output compiles but communicates nothing.

Soul Design prevents this by requiring a creative brief BEFORE any visual output. The AI must think about what the screen should FEEL like before it thinks about what it should LOOK like.

## The Workflow

```
Phase 0: Feel-First Brief (mandatory)
    ↓
Phase 1: HTML Mockup (preview in browser)
    ↓
Phase 2: Self-Check (against Soul rubric)
    ↓ (fail? → iterate mockup)
Phase 3: Production Code
    ↓
Phase 4: Live Verification (screenshot + Soul Check)
```

## Phase 0: Feel-First Brief

Before touching ANY visual output, write answers to these 7 questions:

### 1. What moment is this screen?
Not what it does — what moment in the user's life does it represent?

- "A settings page" → BAD. That's a component, not a moment.
- "The moment you personalize your space — like arranging photos on your desk" → GOOD.
- "The morning coffee check before diving into work" → GOOD.

### 2. What should the user FEEL?
Not see — feel. Name the specific emotion.

- "Clean and modern" → BAD. That's an aesthetic, not a feeling.
- "Confident clarity — informed and in control without being stressed" → GOOD.
- "Warm relief — the day is done, you did enough" → GOOD.

### 3. What real-world analogy fits?
Ground the digital in the physical. The analogy gives you texture, warmth, weight.

- "A dashboard" → BAD. That's the same thing restated.
- "Opening a leather journal by candlelight" → GOOD. Gives warmth, texture, intimacy.
- "A well-organized workshop bench" → GOOD. Gives order, competence, tools at hand.

### 4. What makes this UNFORGETTABLE?
What specific visual moment will someone remember 10 minutes later?

- "It looked nice" → BAD. Forgettable by definition.
- "The counter pulses with a warm glow when it updates" → GOOD. Specific, visual, sticky.
- "The orb shrinks into the corner like it's going to sleep" → GOOD. Anthropomorphic, delightful.

### 5. What spatial surprise exists?
Challenge the default centered-and-symmetrical layout.

- "Everything centered with equal spacing" → BAD. That's the AI default.
- "The key metric breaks out of the card grid, sitting at 2x size, left-aligned" → GOOD.
- "The avatar overlaps the first settings section" → GOOD.

### 6. What does this screen SOUND like?
Describe the audio, even if you can't implement it. This shapes the sensory design.

- "A soft two-note chime when data refreshes"
- "Silence — this is a contemplative moment"
- "A warm click when each toggle switches"

### 7. What's ALIVE when nothing is happening?
If the user stares at this screen for 10 seconds without interacting, what moves?

- "Nothing" → BAD. The screen is dead.
- "Background gradient breathes slowly, particles drift upward" → GOOD.
- "The primary metric number has a gentle opacity pulse on a 4-second cycle" → GOOD.

## Phase 1: HTML Mockup

Generate a standalone HTML file. Preview it in a browser before writing any framework code.

**Why HTML first:**
- Faster iteration (no build step, no component dependencies)
- Framework-agnostic (works whether you're building React, Vue, Svelte, or vanilla)
- Reviewable by non-developers (designers, founders, stakeholders)
- Disposable (it's a mockup, not production code — throw it away after approval)

**The mockup must include:**
- Correct colors, fonts, spacing (not placeholders)
- Realistic content (not "Lorem ipsum" — actual copy from Phase 0)
- The "alive" element from question 7 (CSS animation or @keyframes)
- The spatial surprise from question 5

**Preview setup:**
```bash
# Simple: open the file
open mockup.html

# Or serve with live reload (any static server works)
npx serve .
```

## Phase 2: Self-Check

Before proceeding to production code, score the mockup against these questions:

- [ ] Does it evoke the FEELING from Phase 0? (Not "does it look right" — does it FEEL right?)
- [ ] Is something ALIVE on screen when idle?
- [ ] Does the layout contain the spatial surprise, or did it default to centered?
- [ ] Is the unforgettable moment present?
- [ ] Does it pass the Breath Test? (Close eyes → open → do you exhale?)
- [ ] Does it match any anti-pattern? (Centered Void, Safe Palette, Flat Background)
- [ ] Would someone screenshot this and share it?

**If ANY item fails:** Fix the mockup and re-check. Do not proceed to production code with a failing mockup.

## Phase 3: Production Code

Convert the approved mockup to your framework of choice. The mockup is the spec — match it exactly.

**Rules:**
- Use your project's design tokens/system (don't inline hex codes)
- Use spring physics for animations (not linear or ease-in-out)
- Wire sounds if applicable (from Phase 0, question 6)
- Test at multiple viewport sizes if responsive

## Phase 4: Live Verification

After building the production component, use Eyes & Ears to:
1. Screenshot the running implementation
2. Compare against the HTML mockup (Mode 3: Comparison)
3. Run a Soul Check on the live screenshot
4. Fix any drift between mockup and implementation

## What Soul Design Produces

For every screen, you get:
1. A creative brief (7 answers) — the WHY
2. An HTML mockup — the WHAT (visual truth)
3. Production code — the HOW (implementable)
4. A Soul Score — the VERDICT (emotional quality rating)

This is the full design-to-code pipeline, not just "generate a component."
