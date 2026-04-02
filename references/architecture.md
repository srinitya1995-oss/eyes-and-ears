# Architecture & Prompt Engineering Strategy

## System Design

```
┌─────────────────────────────────────────────────────┐
│                   Eyes & Ears Agent                  │
│                                                     │
│  ┌──────────┐   ┌──────────┐   ┌────────────────┐  │
│  │ Capture  │──>│ Evaluate │──>│ Fix / Report   │  │
│  │ Layer    │   │ Layer    │   │ Layer          │  │
│  └──────────┘   └──────────┘   └────────────────┘  │
│       │              │                │             │
│  Screenshots    7-Point Rubric    Code Edits or    │
│  via HTTP,      + Anti-Pattern    Detailed Report  │
│  screencapture, Detection         with file:line   │
│  or Puppeteer                     references       │
└─────────────────────────────────────────────────────┘
         │                                │
    ┌────┴────┐                   ┌───────┴────────┐
    │ Running │                   │ Source Code    │
    │ App     │                   │ (for fixes)   │
    └─────────┘                   └────────────────┘
```

## The Three Layers

### 1. Capture Layer
**Responsibility:** Get a pixel-accurate representation of the current UI state.

**Decision: Why not browser automation (Playwright/Puppeteer)?**
Browser automation works for web apps but fails for:
- Electron transparent windows (overlay content composites with desktop)
- Native apps (no browser runtime)
- Custom renderers (game engines, canvas-heavy apps)

`webContents.capturePage()` for Electron and `screencapture` for native apps are more universal. The HTTP endpoint pattern (`/screenshot`) abstracts the capture mechanism so the evaluation layer doesn't care how the screenshot was obtained.

**Guardrail:** The capture layer NEVER modifies the app. It's read-only. Even triggering states via HTTP endpoints is optional — the agent can evaluate whatever screenshot it's given.

### 2. Evaluate Layer
**Responsibility:** Look at the screenshot and produce a structured assessment.

**Prompt Engineering Strategy:**

The evaluation prompt is structured in 7 steps (the Critique Framework):

1. **First Impression** — What does the eye see in 2 seconds? This forces the model to respond to the image viscerally before analyzing it. Without this step, the model jumps to structural analysis and misses emotional impact.

2. **Hierarchy Check** — Identifies primary, secondary, tertiary content. Catches the "everything has equal weight" anti-pattern.

3. **Consistency Check** — Compares against other screenshots from the same app. Catches color temperature drift, font size inconsistency, card style variation.

4. **Anti-Pattern Scan** — Matches against 8 known AI-generated UI traps. This is pattern-matching, which models are good at.

5. **Screenshot Test** — "Would someone share this?" Forces an honest quality judgment. The model can't say "yes" for generic dark mode dashboards.

6. **3 Specific Fixes** — Requires concrete CSS values, not vague suggestions. "Change padding from 12px to 24px" not "add more spacing."

7. **Rating** — Final 1-10 score with justification that references the above steps.

**Why this order matters:** Steps 1-2 are emotional/intuitive. Steps 3-4 are analytical. Step 5 is a synthesis judgment. Steps 6-7 are actionable output. This mirrors how a senior designer reviews — gut reaction first, then analysis, then recommendations.

**Guardrail:** The evaluation layer doesn't hallucinate fixes. If it can't determine the exact CSS value, it says "approximately 24px" rather than inventing a number. If it can't identify the file path, it describes the component by its visual location rather than guessing a filename.

### 3. Fix Layer
**Responsibility:** Either apply fixes directly (dev environment) or produce a detailed report.

**Decision: Auto-fix vs report?**
Eyes & Ears defaults to REPORTING, not auto-fixing. Auto-fix is opt-in because:
- Visual changes have side effects that aren't obvious from a screenshot
- Changing padding in one component might break layout in another
- The agent should RECOMMEND, the developer should DECIDE

When auto-fix IS enabled, the agent:
1. Reads the source file
2. Identifies the exact style property to change
3. Uses the Edit tool to make the change
4. Re-captures and re-evaluates to confirm the fix improved the score
5. Reverts if the score didn't improve

**Guardrail:** Auto-fix never touches files outside the project directory. Never modifies tests, configs, or backend code. Only visual/style changes.

## Prompt Versioning

The evaluation prompt is the core intellectual property of Eyes & Ears. It should be versioned and tracked:

```
references/
├── evaluation.md      # Evaluation framework + golden dataset
├── architecture.md    # This file — system design + prompt strategy
├── screenshot-setup.md # Platform-specific capture guides
└── prompts/
    └── v1.md          # Current evaluation prompt template
```

When the prompt changes significantly (new anti-patterns added, scoring weights adjusted, new evaluation steps), increment the version. This allows:
- Tracking score drift over time (did v2 rate things differently than v1?)
- Rolling back if a prompt change degrades quality
- A/B testing prompt variations

## Observability

### Structured Logging

Every review session should log:

```json
{
  "session_id": "uuid",
  "timestamp": "2026-04-01T12:00:00Z",
  "mode": "live",
  "screenshots_captured": 6,
  "screens_reviewed": 6,
  "scores": {
    "home": 7.2,
    "settings": 6.8,
    "dashboard": 7.5
  },
  "anti_patterns_detected": ["centered_void", "flat_background"],
  "fixes_suggested": 12,
  "fixes_applied": 0,
  "tokens_used": 15420,
  "duration_ms": 45000
}
```

### What to Monitor

- **Score trends over time:** Is the product's visual quality improving or regressing?
- **Anti-pattern frequency:** Which traps does the team fall into most often?
- **Fix acceptance rate:** What % of suggested fixes are actually implemented?
- **Token efficiency:** Are reviews getting more expensive over time? (Indicates prompt bloat)
