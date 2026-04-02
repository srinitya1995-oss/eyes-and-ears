# Anti-Patterns: Why AI-Generated UI Feels Dead

These are the specific traps that language models fall into when generating UI. They're not bugs — the code works fine. They're taste failures that no linter will catch.

---

## 1. The Centered Void

**What it looks like:** Every element centered horizontally. Card in the middle of the screen. Title above. Buttons below. Symmetrical spacing on all sides.

**Why AI does it:** Centering is the safest layout decision. It can't be "wrong." The model avoids asymmetry because asymmetry requires intention — and intention requires understanding the content.

**Why it fails:** Centering everything creates visual monotony. Every screen feels the same. Nothing draws the eye because nothing is unexpected. It's the visual equivalent of speaking in a monotone.

**The fix:** Introduce ONE asymmetric element. Offset a heading to the left. Let an illustration bleed off the edge. Place the primary action at a non-centered position. One surprise is enough.

---

## 2. The Token Trap

**What it looks like:** Perfect design token compliance. Every color from the palette. Every spacing value from the 8px grid. Every font weight from the type scale. Border radius consistent. Shadows consistent. And the result is completely lifeless.

**Why AI does it:** When given a design system, AI treats tokens as rules to follow rather than tools to express intention. It optimizes for consistency over communication.

**Why it fails:** Design tokens are vocabulary, not sentences. Having a consistent vocabulary doesn't mean you're saying anything interesting. A page where everything uses `space.md` and `colors.primary` is consistent but expresses nothing.

**The fix:** Use tokens as a FLOOR, not a ceiling. Consistency is the baseline. Then ask: what is this specific screen trying to SAY? The celebration screen should break the grid. The error state should use color differently than the success state. Tokens maintain coherence; intention creates meaning.

---

## 3. The Safe Palette

**What it looks like:** Dark gray background (#1a1a2e or #0f0f23). Blue or purple accents. Inter or system font. White text. The universal "dark mode AI output."

**Why AI does it:** This palette appears in thousands of training examples. It's the statistical center of "modern dark UI." Every AI converges on it because it's the median of what exists.

**Why it fails:** If every AI generates the same palette, every AI-generated app looks the same. There's no identity. You can't tell if you're looking at a fintech app, a developer tool, or a music player. The palette says nothing about what the product IS.

**The fix:** Start with a question: what TEMPERATURE should this app feel? Cold blue for clinical precision. Warm amber for comfort. Muted green for growth. The palette should be a direct expression of the product's emotional identity, not a default.

---

## 4. The Static Premium

**What it looks like:** Beautiful first impression. Careful gradients, polished typography, refined spacing. Looks great in a screenshot. Looks exactly the same on the 50th view.

**Why AI does it:** AI generates a single static state. It doesn't think about the user who sees this screen every day for a year. It optimizes for the first impression because that's what the prompt asks for.

**Why it fails:** Premium isn't a snapshot — it's an experience over time. The Calm app feels different in the morning than at night. Spotify's Daily Mix changes every day. Apple's watch faces shift with time. Static beauty becomes wallpaper, then noise, then annoyance.

**The fix:** Build in time-awareness. Even simple shifts — warmer colors in the evening, different copy on weekday vs weekend, randomized ambient details — prevent the "seen this" fatigue.

---

## 5. The Silent Treatment

**What it looks like:** Every interaction is purely visual. Buttons scale on hover. Modals fade in. Cards animate. But there's no sound. No audio feedback. No sonic identity.

**Why AI does it:** AI generates code. Code is visual. Sound requires either audio files (which AI can't generate) or Web Audio API synthesis (which AI rarely reaches for). It's a blind spot in the training data.

**Why it fails:** Sound is 30-50% of emotional experience in premium apps. The iPhone's keyboard click. Slack's "knock" notification. Duolingo's completion chime. Remove these sounds and the apps feel hollow. Every interaction that ONLY has visual feedback is missing half its emotional potential.

**The fix:** Start with three sounds: (1) a gentle chime for positive actions, (2) a soft tone for neutral transitions, (3) a completion resolve for finishing tasks. Web Audio API can synthesize these in 20 lines of code — no audio files needed.

---

## 6. The Component Quilt

**What it looks like:** A page assembled from components. A card here, a button there, a list below. Each component is well-designed individually. Together they feel like a patchwork, not a composition.

**Why AI does it:** AI thinks in components. "Add a card," "add a button," "add a table." It assembles interfaces from parts rather than composing them as wholes. It doesn't step back and look at the entire page as a single visual statement.

**Why it fails:** Good design isn't about good components — it's about the relationship between components. Spacing between elements communicates grouping. Visual weight creates hierarchy. Flow guides the eye. A page of perfect components with no compositional intention is a store shelf, not a living room.

**The fix:** After assembling components, zoom out. What does the eye see first? Where does it go next? Is there a visual rhythm? Try squinting at the screen — if you can't tell what's important from the blurred silhouette, the composition needs work.

---

## 7. The Flat Background

**What it looks like:** `background: #0a0a0a` or `background: linear-gradient(to bottom, #1a1a2e, #0a0a1a)`. A single flat color or a simple two-stop gradient. The background is a surface, not a space.

**Why AI does it:** Flat backgrounds are the simplest valid option. A gradient from dark to slightly-less-dark is "technically a gradient." The model satisfies the requirement without creating atmosphere.

**Why it fails:** The background IS the space the user inhabits. A flat background makes the interface feel like a poster taped to a wall. A textured, layered, breathing background makes it feel like a room you're sitting in. This is the difference between "looking at a screen" and "being somewhere."

**The fix:** Layer three elements: (1) a base color, (2) a subtle noise/grain texture at 4-8% opacity, (3) a radial gradient glow that shifts position slowly. This takes 10 lines of CSS and transforms the entire feel.

---

## 8. The Linear Robot

**What it looks like:** All animations use `ease-in-out` or `linear` timing. Elements fade in at constant speed. Modals slide up uniformly. Everything moves at the same rate, like a conveyor belt.

**Why AI does it:** `ease-in-out` is the default. It's the first easing function in every tutorial. Linear animation is the absence of an animation decision. The model picks the safe default.

**Why it fails:** Nothing in the physical world moves with constant easing. A ball bounces. A door swings with momentum. A hand gesture accelerates and decelerates. Linear and ease-in-out animations feel robotic because they are — they have no physical analogy.

**The fix:** Use spring physics. Spring animations have overshoot, settle, and damping — they feel like real objects with mass. Framer Motion's `type: "spring"` with `stiffness: 200, damping: 20` is a good starting point. Make exits faster than entrances (things leave quickly, arrive with anticipation).
