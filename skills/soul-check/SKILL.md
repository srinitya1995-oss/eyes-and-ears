---
name: soul
description: Emotional quality scoring for AI-generated UI. Use when designing, reviewing, or critiquing any user interface. Replaces pixel-based evaluation with 7 emotional-impact tests. Triggers on "design", "review UI", "check quality", "does this look good", "rate this", "soul check", "vibe check", or any design critique request.
license: CC BY-NC-SA 4.0
metadata:
  author: srinitya
  version: "1.0.0"
---

# Soul — Emotional Quality for AI-Generated UI

AI writes code that compiles. It generates layouts that pass accessibility checks. It picks colors that meet contrast ratios. And the result looks like every other AI-generated interface: technically correct, emotionally dead.

Soul fixes the evaluation layer. Instead of asking "is the spacing right?" it asks "does this make someone exhale?"

## How It Works

Soul has two phases. Both are mandatory.

### Phase 1: Feel-First Brief

Before generating ANY visual output — HTML, CSS, React, mockup, anything — answer these 7 questions in writing:

1. **What moment is this screen?** Not what it does — what moment in the user's life does it represent? "A gentle pause in a stressful workday" is a moment. "A settings page" is not.

2. **What should the user FEEL?** Not see — feel. Name the emotion. "Warm relief" is a feeling. "Clean and modern" is not.

3. **What real-world analogy fits?** Ground the digital experience in something physical. "Opening a leather journal by candlelight" gives you warmth, texture, and intimacy. "A dashboard" gives you nothing.

4. **What makes this UNFORGETTABLE?** What specific visual moment will someone remember 10 minutes later? Not "it looked nice" — what sticks? "The counter pulsing with a warm glow when it changes" is unforgettable. "Rounded corners and good spacing" is forgettable.

5. **What spatial surprise exists?** Challenge the default centered-and-symmetrical layout. Could an element overlap? Break the grid? Use asymmetric spacing? Even one unexpected spatial choice makes the difference between "designed" and "generated."

6. **What does this screen SOUND like?** Even if you can't create audio, describe it. A soft chime? A breathing ambient? Silence? This shapes the sensory design intention.

7. **What's ALIVE when nothing is happening?** If a user stares at this screen for 10 seconds without interacting, what moves? What breathes? What shifts? If the answer is "nothing," the screen will feel dead.

Write these answers out. They become your creative brief. Every design decision traces back to them. If the final output doesn't evoke the feeling you described, it's wrong — no matter how polished the pixels are.

**Why this matters:** Without Phase 1, AI defaults to pattern-matching. It generates whatever "modern dark dashboard" or "clean settings page" looks like in its training data. Phase 1 forces it to think about the problem space before reaching for safe solutions. This is the difference between designing and generating.

### Phase 2: Soul Check

After generating the UI, evaluate it against 7 tests. Each is scored 1-10. The weighted average is the Soul Score.

**Ship threshold: 7.0 overall, no single test below 5.**
**Premium threshold: 8.5 overall, no single test below 7.**

See `references/rubric.md` for detailed scoring criteria.

#### The 7 Tests

**1. The Breath Test (20%)**
> Close your eyes. Open them. In 2 seconds, does this screen make you exhale?
- 10: Immediate physical relaxation. You want to keep looking.
- 5: Neutral. Could be any app.
- 1: Stressful. Information overload or cold colors.

**2. The Living Test (15%)**
> Cover the text. Is the screen still alive?
- 10: Multiple layers of gentle motion — particles, gradients, ambient shifts.
- 5: One element moves. Background is static.
- 1: Nothing moves. Dead screenshot.

**3. The Continuity Test (15%)**
> Navigate between screens. Does it feel like one world?
- 10: Colors evolve. Transitions tell a story. Visual thread connects everything.
- 5: Consistent palette but transitions feel mechanical.
- 1: Each screen looks like a different app.

**4. The Repetition Test (10%)**
> See this for the 50th time. Still pleasant?
- 10: Subtle variety — time-of-day shifts, copy evolution, micro-randomness.
- 5: Consistent but static. You don't mind it.
- 1: Actively annoying. Same thing every time.

**5. The Sound Test (15%)**
> Mute. Unmute. How much did you lose?
- 10: Sound is 40%+ of the experience. Distinct tones per action.
- 5: Sounds match actions. Not just beeps.
- 1: No sound or jarring notification sounds.

**6. The Time Test (10%)**
> Does 9am feel different from 9pm?
- 10: Palette, tone, and energy shift with time of day.
- 5: Minor color adjustments.
- 1: Identical at all hours.

**7. The Choreography Test (15%)**
> When something changes, does the transition tell a micro-story?
- 10: Multi-step sequence — element A reacts, background shifts, content arrives, sound plays.
- 5: Two-step transition. Fade and slide.
- 1: Instant cut. No animation.

### How to Use the Score

- **Below 5.0:** Fundamentally rethink the approach. Go back to Phase 1.
- **5.0-6.9:** The structure is there but it's emotionally flat. Focus on the lowest-scoring tests.
- **7.0-8.4:** Shippable. Users won't complain but won't screenshot it either.
- **8.5+:** Premium. This is the "I need to show someone" level.

## When to Use Soul

- **Before designing:** Run Phase 1 to set creative direction.
- **After generating UI:** Run Phase 2 to evaluate emotional quality.
- **During code review:** Score the UI changes, not just the code.
- **When something "looks fine but feels off":** The Soul Check will identify which emotional dimension is failing.
- **When comparing design options:** Score each variant. The numbers reveal what your gut already knows.

## What Soul is NOT

- Not a design system. No tokens, no components, no color palettes.
- Not a CSS framework. No utility classes or grid systems.
- Not tied to any aesthetic. Works for brutalist, minimalist, maximalist, dark mode, light mode, anything.
- Not a replacement for accessibility testing. WCAG compliance and emotional quality are different dimensions. You need both.

## Anti-Patterns Soul Catches

See `references/anti-patterns.md` for the complete list. The most common:

- **The Centered Void** — Everything centered, symmetrical, equidistant. Safe. Forgettable.
- **The Token Trap** — All design tokens perfect, spacing immaculate, colors from the system. But the screen has no soul. Consistency without intention.
- **The Safe Palette** — Dark gray background, blue or purple accents, Inter font. The "AI default." Technically fine, emotionally nothing.
- **The Static Premium** — Beautiful on first view. Identical on the 50th. No variety, no time-awareness, no life.
- **The Silent Treatment** — No sound design. Every interaction is visual-only. Missing 40% of the sensory experience.

## Integration

Soul works with any frontend framework and any AI assistant. The methodology is tool-agnostic:

1. Ask the 7 Phase 1 questions before designing
2. Generate the UI
3. Score with the 7 Phase 2 tests
4. Iterate on the lowest-scoring dimensions

For Claude Code specifically, Soul can be combined with other design skills:
- Use `frontend-design` for aesthetic generation, then `soul` for emotional evaluation
- Use `soul` Phase 1 before `brainstorming` to set creative direction
- Use `soul` Phase 2 after any UI implementation to score the result
