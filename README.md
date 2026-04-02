# Eyes & Ears

**The design quality toolkit for AI-generated software.**

Your AI writes code that compiles. Tests pass. Types check. And the UI looks like every other AI-generated interface — technically correct, emotionally dead, forgettable.

Eyes & Ears is a unified toolkit that fixes the entire design quality pipeline: how you DESIGN (feel-first, not pixel-first), how you EVALUATE (emotional impact, not code compliance), how you TEST (screenshots of running apps, not code review), and how you know when to SHIP (product readiness, not feature completeness).

---

## The System

```
eyes-and-ears/
├── SKILL.md              ← Visual QA Agent (the core — screenshots + critiques)
└── skills/
    ├── soul-check/       ← Emotional quality scoring (7 tests)
    ├── soul-design/      ← Feel-first design workflow (7 questions → mockup → code)
    ├── soul-ship/        ← Product shipping readiness audit (35 items)
    └── soul-phantom/     ← Dev test server for programmatic UI testing
```

| Module | What it does | When to use |
|--------|-------------|-------------|
| **Eyes & Ears** | Screenshots your running app, evaluates the pixels, fixes what's wrong | After building UI — "does this look right?" |
| **Soul Check** | Scores UI on 7 emotional-impact dimensions | After any design work — "how does this make people feel?" |
| **Soul Design** | 7-question creative brief → HTML mockup → self-check → production code | Before building UI — "what should this feel like?" |
| **Soul Ship** | 35-item product audit across engineering, product, and quality | Before launching — "am I actually ready?" |
| **Soul Phantom** | HTTP endpoints to trigger UI states + capture screenshots | During development — "let AI agents see my app" |

## Install

```bash
# Claude Code — installs all modules
npx skills add srinitya1995-oss/eyes-and-ears

# Manual — copy into your project
cp -r . your-project/.claude/skills/eyes-and-ears/
```

## Usage

### "I just built a screen. Does it look good?"
```
> Run Eyes & Ears on the settings page. Screenshot and critique.
```
The agent captures a screenshot, runs the 7-step critique framework, identifies anti-patterns, and gives you 3 specific CSS fixes.

### "I'm about to build a new feature. How should it look?"
```
> Run Soul Design for the dashboard. Start with the feel-first brief.
```
The agent asks 7 questions about emotion, analogy, and memorable moments, generates an HTML mockup, self-checks against the Soul rubric, then builds production code.

### "Rate this UI honestly."
```
> Run a Soul Check on this screen. Score all 7 tests.
```
Returns: Breath 7/10, Living 4/10, Continuity 8/10, Repetition 5/10, Sound 2/10, Time 3/10, Choreography 6/10. **Overall: 5.3/10.** With specific guidance on the weakest dimensions.

### "Am I ready to launch?"
```
> Run Soul Ship. Full audit.
```
Returns: 35-item checklist across 3 tiers (Must-Ship, Must-Monetize, Must-Polish) with go/no-go thresholds for beta, public launch, and paid launch.

### "Set up programmatic testing."
```
> Run Soul Phantom. Add the dev test server to my Electron app.
```
Adds HTTP endpoints: `curl localhost:9999/settings` (trigger state) + `curl localhost:9999/screenshot` (capture PNG). Works with transparent windows, Electron overlays, and any state machine.

---

## Architecture

```
                    ┌─────────────────────┐
                    │    Soul Design      │
                    │  (feel-first brief) │
                    └────────┬────────────┘
                             │ produces mockup
                             ▼
┌──────────────┐    ┌─────────────────────┐    ┌──────────────┐
│ Soul Phantom │───>│    Eyes & Ears      │───>│  Soul Check  │
│ (captures    │    │  (visual QA agent)  │    │ (7-test      │
│  screenshots)│    │  critiques pixels   │    │  scoring)    │
└──────────────┘    └────────┬────────────┘    └──────────────┘
                             │
                             ▼
                    ┌─────────────────────┐
                    │    Soul Ship        │
                    │ (shipping readiness)│
                    └─────────────────────┘
```

**The flow:**
1. **Soul Design** creates the UI with emotional intention
2. **Soul Phantom** captures screenshots of the running app
3. **Eyes & Ears** evaluates the screenshots against the critique framework
4. **Soul Check** scores the emotional quality on 7 dimensions
5. **Soul Ship** audits overall product readiness before launch

Each module works standalone. Together they form a complete design quality pipeline.

## The 7 Emotional-Impact Tests (Soul Check)

| Test | Weight | What it measures |
|------|--------|-----------------|
| **Breath** | 20% | Does the screen make you physically exhale in 2 seconds? |
| **Living** | 15% | Cover the text — is the screen still alive? |
| **Continuity** | 15% | Do multiple screens feel like one world? |
| **Repetition** | 10% | Is the 50th view still pleasant? |
| **Sound** | 15% | Mute and unmute — how much did you lose? |
| **Time** | 10% | Does 9am feel different from 9pm? |
| **Choreography** | 15% | Does a state change tell a micro-story? |

**Ship threshold: 7.0 overall, no single test below 5.**
**Premium threshold: 8.5 overall, no single test below 7.**

## 8 Anti-Patterns Detected

| Pattern | What it catches |
|---------|----------------|
| **Centered Void** | Everything centered, symmetrical, no visual surprise |
| **Token Trap** | Perfect design tokens, zero emotional quality |
| **Safe Palette** | Generic #1a1a2e + blue accent + Inter font |
| **Static Premium** | Beautiful first view, identical on 50th view |
| **Silent Treatment** | No sound design, visual-only interactions |
| **Flat Background** | Single color surface, no texture or depth |
| **Linear Robot** | All animations ease-in-out, no spring physics |
| **Component Quilt** | Good components, no compositional intention |

## Product Shipping Readiness (Soul Ship)

35 items across 3 tiers:

| Tier | Items | When needed |
|------|-------|-------------|
| **Must-Ship** | Tests, CI/CD, migrations, legal, architecture, performance | Before any public release |
| **Must-Monetize** | Visual quality, retention, positioning, pricing, feedback | Before charging money |
| **Must-Polish** | Errors, accessibility, i18n, offline, security, docs | Before recommending to friends |

Go/no-go thresholds for: private beta, public beta, paid launch, investor demo.

## Evaluation Framework

Eyes & Ears includes a golden dataset for calibrating visual QA accuracy:

| Metric | Target |
|--------|--------|
| Score calibration (vs human rating) | Within ±1 point |
| Anti-pattern detection rate | >85% |
| False positive rate | <10% |
| Fix actionability (specific CSS values) | >90% |

See `references/evaluation.md` for the full framework, edge cases, and guardrails.

## Known Limitations

1. **Animation quality** requires multi-frame capture. Single screenshots can't evaluate motion.
2. **Sound design** is code-evaluated, not heard. The agent reads the implementation.
3. **No physical interaction.** Can trigger states via HTTP but can't click, scroll, or hover.
4. **Taste baseline** is calibrated to premium consumer apps. Specify your benchmark if different.
5. **Color accuracy** depends on screenshot format and display profiles.

## Observability

Every review session produces structured data for tracking quality over time:

```json
{
  "mode": "live",
  "screenshots_captured": 6,
  "soul_scores": { "home": 7.2, "settings": 6.8 },
  "anti_patterns_detected": ["centered_void", "flat_background"],
  "fixes_suggested": 12,
  "ship_readiness": { "tier1": "9/11", "tier2": "6/10", "tier3": "3/14" }
}
```

## Roadmap

- [ ] Playwright integration for automated web app capture
- [ ] CI integration — run visual QA on every PR that touches UI
- [ ] Score history — track quality over git commits
- [ ] Video capture — evaluate animations from recorded clips
- [ ] Click simulation — AppleScript/Accessibility API for real interaction testing
- [ ] Moodboard-to-code — inspo images → design language extraction → production code

## What's Inside

```
eyes-and-ears/
├── SKILL.md                              # Visual QA Agent — 4 modes, 7-step critique
├── skills/
│   ├── soul-check/
│   │   ├── SKILL.md                      # 7 emotional-impact tests
│   │   └── references/
│   │       ├── rubric.md                 # Detailed 1-10 scoring per test
│   │       ├── anti-patterns.md          # 8 AI-generated UI traps
│   │       └── examples.md              # Before/after across 3 app types
│   ├── soul-design/
│   │   └── SKILL.md                      # Feel-first design workflow
│   ├── soul-ship/
│   │   ├── SKILL.md                      # 35-item shipping readiness audit
│   │   └── references/
│   │       ├── ci-template.md            # GitHub Actions CI/CD templates
│   │       ├── decomposition.md          # God file splitting guide
│   │       ├── retention.md              # Retention mechanism playbook
│   │       └── positioning.md            # Competitive positioning canvas
│   └── soul-phantom/
│       └── SKILL.md                      # Dev test server setup
├── references/
│   ├── architecture.md                   # System design + prompt strategy
│   ├── evaluation.md                     # Golden dataset + metrics
│   └── screenshot-setup.md              # Platform capture guides
├── LICENSE
└── README.md
```

## Philosophy

The insight: **AI is bad at taste but good at rubrics.**

Tell an AI "make this look premium" and it generates the statistical average of premium. Give it 7 specific tests with detailed scoring criteria and it can honestly evaluate its own work.

Tell an AI "build a settings page" and it generates the safe default. Give it 7 questions about emotion and analogy and it produces something with intention.

The design quality problem isn't a generation problem — it's an evaluation problem. Fix the evaluation and the generation follows.

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) — Free for personal and open-source use. Commercial use requires permission.

## Author

Built by [@srinitya](https://twitter.com/srinitya) while building [Pebl](https://github.com/srinitya1995-oss/pebl), a desktop wellness companion. Born from the moment AI agents rated the UI 8/10 and the founder rated it 3/10. The agents were checking code. Nobody was checking pixels. Nobody was checking feelings.

Eyes & Ears checks both.
