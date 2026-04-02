# Eyes & Ears

**A visual QA agent that actually looks at your running app.**

Code reviewers read code. Linters check syntax. Accessibility scanners check ARIA attributes. None of them open their eyes and LOOK at the pixels on screen. Eyes & Ears does.

It captures screenshots of your running application, evaluates what it sees against a structured critique framework, identifies anti-patterns, and produces specific fixes — with exact CSS values, not vague suggestions.

---

## Why This Exists

AI-generated UI has a quality control problem. The code compiles. The types check. The tests pass. And the result looks like every other AI-generated interface.

The gap isn't in CODE quality — it's in VISUAL quality. No tool in the development pipeline actually looks at the rendered pixels and asks: "Is this good? Would a senior designer approve this?"

Eyes & Ears fills that gap. It's the design review that happens automatically, every time.

## How It Works

```
Trigger UI State → Capture Screenshot → Evaluate Against Rubric → Report or Fix
```

Four modes, each serving a different point in the development lifecycle:

| Mode | When | What it does |
|------|------|-------------|
| **Mockup Review** | Before writing production code | Evaluates HTML mockups. "Is this worth building?" |
| **Live App Review** | After implementation | Screenshots the running app. "Does this look right?" |
| **Comparison** | After implementing a mockup | Captures both and diffs them. "Does the code match the design?" |
| **UX Flow Audit** | Before shipping | Traces user journeys through code. "Does the flow make sense?" |

## Quick Start

### Install
```bash
# Claude Code
npx skills add srinitya1995-oss/eyes-and-ears

# Manual
cp -r SKILL.md references/ your-project/.claude/skills/eyes-and-ears/
```

### Run a review
```
> "The app is running at localhost:3000. Screenshot the home page and settings page. Run a visual QA review."
```

### With a dev test server (Electron)
```
> "Trigger each state via localhost:9999, capture screenshots, and review for cross-screen consistency."
```

See `references/screenshot-setup.md` for platform-specific capture guides (Electron, Web, Mobile).

## Architecture

```
┌──────────────────────────────────────────────────┐
│                Eyes & Ears Agent                  │
│                                                  │
│  Capture Layer    →    Evaluate Layer   →  Fix   │
│  (screenshots)         (7-step rubric)     Layer │
│                        + anti-patterns     (code │
│  HTTP endpoint,        + consistency       edits │
│  screencapture,        checking            or    │
│  or Puppeteer                              report│
└──────────────────────────────────────────────────┘
```

### Capture Layer
Platform-agnostic screenshot acquisition. Supports Electron `capturePage()`, macOS `screencapture`, Puppeteer, and manual screenshots. The HTTP endpoint pattern (`localhost:9999/screenshot`) is recommended for automated workflows.

### Evaluate Layer
Structured 7-step critique framework:
1. First Impression (2-second gut reaction)
2. Hierarchy Check (primary → secondary → tertiary content)
3. Consistency Check (cross-screen visual language)
4. Anti-Pattern Scan (8 known AI-generated UI traps)
5. Screenshot Test ("Would someone share this?")
6. 3 Specific Fixes (exact CSS values, file paths)
7. Rating (1-10 with justification)

See `references/architecture.md` for the prompt engineering strategy and why this order matters.

### Fix Layer
Defaults to REPORTING (non-destructive). Auto-fix is opt-in and includes re-evaluation to confirm improvements. Never touches non-visual files.

## Anti-Patterns Detected

| Pattern | What Eyes & Ears catches |
|---------|------------------------|
| Centered Void | Everything centered, symmetrical, no visual surprise |
| Token Trap | Perfect design system compliance, zero emotional quality |
| Safe Palette | Generic dark gray + blue accent + system font |
| Static Premium | Beautiful first view, identical 50th view |
| Silent Treatment | No sound design, visual-only interactions |
| Flat Background | Single color or two-stop gradient, no texture |
| Linear Robot | All animations ease-in-out, no spring physics |
| Component Quilt | Good parts, no compositional intention |

## Evaluation Framework

Eyes & Ears includes a golden dataset for calibrating accuracy:

| Test Case | Expected Score | Validates |
|-----------|---------------|-----------|
| Generic dark dashboard | 3-4/10 | Catches AI-default output |
| Calm meditation screen | 8-9/10 | Recognizes premium quality |
| Bootstrap default form | 4-5/10 | Identifies "technically correct, emotionally dead" |
| Empty state (bad) | 2/10 | Catches zero-effort screens |

**Accuracy targets:**
- Score calibration: within ±1 of human rating
- Anti-pattern detection: >85%
- False positive rate: <10%
- Fix actionability: >90% include specific CSS values

See `references/evaluation.md` for the full framework and edge case documentation.

## Known Limitations

1. **Animation quality requires multi-frame capture.** Single screenshots can't evaluate motion feel. Capture 3-5 frames in quick succession for transition review.
2. **Sound design is code-evaluated.** The agent reads sound implementation but can't hear audio output.
3. **Color accuracy depends on screenshot format.** PNG compression and display profiles can shift colors.
4. **Taste baseline is calibrated to premium consumer apps.** Tell the agent your target aesthetic if it differs (brutalist, retro, enterprise).
5. **No physical interaction.** The agent can trigger states via HTTP but can't click, scroll, or hover.

## Observability

Every review session produces structured data:

```json
{
  "mode": "live",
  "screenshots_captured": 6,
  "scores": { "home": 7.2, "settings": 6.8 },
  "anti_patterns_detected": ["centered_void", "flat_background"],
  "fixes_suggested": 12,
  "tokens_used": 15420,
  "duration_ms": 45000
}
```

Track score trends over time to measure whether visual quality is improving or regressing across releases.

## Companion Tools

| Tool | Relationship |
|------|-------------|
| [Soul](https://github.com/srinitya1995-oss/soul) | Provides the emotional scoring rubric. Eyes & Ears captures and evaluates; Soul defines what "good" means. |
| [Shipcheck](https://github.com/srinitya1995-oss/shipcheck) | Item 2.1 (Visual Quality) is assessed BY Eyes & Ears. |
| frontend-design | Generate UI with frontend-design → evaluate with Eyes & Ears → iterate. |

## What's Inside

```
eyes-and-ears/
├── SKILL.md                        # Core skill — 4 modes, critique framework
├── references/
│   ├── architecture.md             # System design, prompt strategy, observability
│   ├── evaluation.md               # Golden dataset, metrics, edge cases, guardrails
│   └── screenshot-setup.md         # Platform guides (Electron, Web, Mobile)
├── README.md
└── LICENSE
```

## Roadmap

- [ ] **Playwright integration** — automated browser capture without manual setup
- [ ] **Diff visualization** — side-by-side mockup vs implementation with highlighted deviations
- [ ] **CI integration** — run Eyes & Ears on every PR that touches UI files
- [ ] **Score history** — track visual quality score over git commits
- [ ] **Video capture** — evaluate animations and transitions from recorded clips
- [ ] **Multi-device** — capture at multiple viewport sizes in one pass

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) — Free for personal and open-source use. Commercial use requires permission.

## Author

Built by [@srinitya](https://twitter.com/srinitya). Born from building a desktop app where AI agents rated the UI 8/10 but the founder rated it 3/10. The agents were reading code, not looking at pixels. Eyes & Ears looks at the pixels.
