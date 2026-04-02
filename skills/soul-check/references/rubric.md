# Soul Check — Detailed Scoring Rubric

## How to Score

For each test, evaluate honestly against the scale below. Don't inflate — a 7 means "good, ships fine." A 9 means "someone will screenshot this and share it." A 10 is rare and earned.

The weighted average is your Soul Score.

---

## 1. The Breath Test (Weight: 20%)

> Close your eyes. Open them. In 2 seconds, does this screen make you exhale?

This test measures immediate emotional impact — before you read any text, before you understand the layout, before you process the content. Pure gut reaction.

| Score | What it means | Example |
|-------|--------------|---------|
| 10 | Immediate physical relaxation. You want to keep looking. | Calm's meditation screen. Deep warm gradient with a soft-glowing element at center. |
| 9 | You exhale. The screen feels like a place, not an interface. | A dashboard where the background has subtle depth layers and warm ambient tones. |
| 8 | Pleasant. Your shoulders drop slightly. | Well-composed dark mode with intentional color temperature. |
| 7 | Comfortable. Nothing jars you. | Clean layout with good spacing and muted palette. |
| 6 | Neutral. You don't tense up but you don't relax either. | Standard component library output. Correct but bland. |
| 5 | Indifferent. Could be any app. | Generic Material UI or Bootstrap default. |
| 4 | Mild discomfort. Something feels off but you can't name it. | Slightly cold color temperature or cramped spacing. |
| 3 | You notice the UI negatively. | Competing visual elements, harsh borders, cold palette. |
| 2 | You want to look away. | Information overload, neon accents, visual noise. |
| 1 | Actively stressful. | Flashing elements, harsh contrast, aggressive layout. |

**How to improve a low Breath score:**
- Reduce visual elements. Less is calmer.
- Warm the color temperature. Even 5% warmer shifts the feeling.
- Add depth — layered backgrounds feel more like spaces than surfaces.
- Increase padding. Cramped layouts create tension.

---

## 2. The Living Test (Weight: 15%)

> Cover the text and buttons. Is the screen still alive?

This test measures ambient visual life — the feeling that the interface exists in time, not just space. Screens that pass the Living Test feel like places you're visiting, not documents you're reading.

| Score | What it means |
|-------|--------------|
| 10 | Multiple layers of gentle motion — particles drift, gradients breathe, ambient elements shift. The screen feels like a living environment. |
| 9 | Two distinct layers of motion — background breathes while a foreground element gently animates. |
| 8 | One clear ambient animation — an orb pulses, a gradient shifts, particles drift. |
| 7 | Subtle ambient motion — a slow opacity cycle or gentle color shift. |
| 6 | Motion only on interaction. Hover effects but no ambient life. |
| 5 | No ambient motion. Static layout that updates on data changes only. |
| 4-1 | Progressively more static. Pure text-on-background. |

**How to improve a low Living score:**
- Add a subtle gradient that shifts position over 20-30 seconds.
- Float particles upward at very low opacity (0.1-0.3).
- Make a key element "breathe" — slow scale oscillation at 3-5 second cycle.
- Time-of-day awareness: shift the ambient palette based on the hour.

---

## 3. The Continuity Test (Weight: 15%)

> Navigate between screens. Does it feel like one world?

This test measures whether multi-screen apps feel like a coherent experience or a collection of disconnected pages. It's about visual thread and transition quality.

| Score | What it means |
|-------|--------------|
| 10 | Colors evolve smoothly between screens. Shared visual elements persist. Transitions tell a story. You feel like you're moving through one continuous space. |
| 9 | Consistent palette with meaningful transitions. Shared component language. A clear visual thread. |
| 8 | Same design language everywhere. Transitions exist and feel intentional. |
| 7 | Consistent but transitions are mechanical (fade in/out). |
| 6 | Mostly consistent but 1-2 screens feel disconnected. |
| 5 | Each screen uses the same components but doesn't feel connected. |
| 4-1 | Progressively more disconnected. Each screen feels like a different app. |

**How to improve a low Continuity score:**
- Identify one visual element that persists across screens (logo, orb, accent color block).
- Make transitions multi-step: element A exits → background shifts → element B enters.
- Use the same background treatment across screens (same grain, same gradient angle).
- Ensure color temperature is identical. One cold screen in a warm app breaks everything.

---

## 4. The Repetition Test (Weight: 10%)

> See this screen for the 50th time. Still pleasant?

This test measures longevity — whether the design has enough subtle variety to stay fresh or becomes repetitive and annoying over time. Critical for apps users open daily.

| Score | What it means |
|-------|--------------|
| 10 | Subtle variety on every view — time-of-day palette shifts, copy that evolves with usage, randomized ambient elements. |
| 9 | Noticeable variety — color tone shifts with time, content rotates meaningfully. |
| 8 | Some variety — a few copy variants, minor visual randomness. |
| 7 | Consistent experience. Not annoying but identical every time. |
| 6 | Starting to feel familiar in a boring way. |
| 5 | You notice you've seen this exact thing before. |
| 4-1 | Progressively more repetitive. You dread opening the app. |

**How to improve a low Repetition score:**
- Time-of-day palette: shift colors based on morning/afternoon/evening/night.
- Copy evolution: different text after 1 day, 7 days, 30 days of use.
- Randomize non-critical visual elements: particle positions, gradient angles, ambient glow intensity.
- Seasonal or contextual variation: different feel on weekends vs weekdays.

---

## 5. The Sound Test (Weight: 15%)

> Mute the screen. Now unmute. How much did you lose?

This test measures audio design — the sounds that accompany interactions, transitions, and ambient states. Sound is 30-50% of emotional experience in premium apps.

| Score | What it means |
|-------|--------------|
| 10 | Rich audio landscape — distinct tones per action type, ambient soundscape option, completion sounds that feel like rewards. Muting loses half the experience. |
| 9 | Unique sounds per state transition. Audio enhances every key moment. |
| 8 | Sounds for major actions that match the visual tone (warm = warm sounds). |
| 7 | A few intentional sounds. Not comprehensive but what exists is good. |
| 6 | Generic notification sounds. Could be any app. |
| 5 | One or two default sounds. Functional but characterless. |
| 4-1 | No sound or jarring/inappropriate sounds. |

**How to improve a low Sound score:**
- Start with state transitions — a distinct, subtle tone for each major state change.
- Use Web Audio API to generate tones rather than loading audio files.
- Match audio warmth to visual warmth. Sine waves for calm, triangles for gentle energy.
- Add a completion sound that resolves upward — creates a feeling of accomplishment.

---

## 6. The Time Test (Weight: 10%)

> Does 9am feel different from 9pm?

This test measures temporal awareness — whether the interface acknowledges that users exist in time and their emotional context shifts throughout the day.

| Score | What it means |
|-------|--------------|
| 10 | Entire experience shifts — warmer gold in morning, standard palette in afternoon, deeper amber in evening, dim embers at night. Copy tone changes. Energy level adapts. |
| 9 | Noticeable palette shift and copy tone change across time phases. |
| 8 | Color temperature shifts subtly with time of day. |
| 7 | Copy acknowledges time ("Good morning" vs "Good evening"). |
| 6 | Minor time reference but visual experience is identical. |
| 5 | No time awareness at all. |

**How to improve a low Time score:**
- Define 4 time phases: morning (6-12), afternoon (12-18), evening (18-22), night (22-6).
- Shift accent color warmth per phase: brighter morning → standard afternoon → amber evening → muted night.
- Adjust glow intensity: brighter during day, dimmer at night.
- Change copy energy: energetic morning greetings, calm evening messages.

---

## 7. The Choreography Test (Weight: 15%)

> When something changes on screen, does the transition tell a micro-story?

This test measures transition design — whether state changes feel intentional and narrative or arbitrary and mechanical.

| Score | What it means |
|-------|--------------|
| 10 | Multi-step choreographed sequence: element A reacts first (0ms), background shifts (150ms), content enters with spring physics (300ms), sound plays at the climax (400ms). Each step has narrative purpose. |
| 9 | 3-4 step transition with intentional timing. Clear cause-and-effect between steps. |
| 8 | 2-3 step transition. One element leads, another follows. Feels designed. |
| 7 | Single-step animation with spring physics. Smooth but not choreographed. |
| 6 | Fade in/out with easing. Functional but generic. |
| 5 | Linear fade. No character. |
| 4-1 | Instant cuts or janky transitions. |

**How to improve a low Choreography score:**
- Sequence transitions: don't animate everything at once. Stagger by 100-200ms.
- Use spring physics instead of linear or ease-in-out. Springs feel physical.
- Let one element "lead" the transition — the thing that causes the change should react first.
- Add sound at the emotional peak of the transition, not the beginning.
- Make exits faster than entrances. Arrivals are events; departures should be quick.
