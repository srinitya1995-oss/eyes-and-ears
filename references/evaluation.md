# Evaluation Framework

## Golden Dataset

Eyes & Ears should be evaluated against a standard set of UI screenshots covering known quality levels. This ensures the agent's ratings are calibrated and consistent.

### Test Cases

Each test case is a screenshot + expected score range + rationale.

| Case | Description | Expected Score | Why |
|------|------------|---------------|-----|
| `generic-dark-dashboard.png` | AI-generated dark mode dashboard. Gray bg, blue accents, centered cards, Inter font. | 3-4/10 | Hits: Centered Void, Safe Palette, Flat Background, Static Premium |
| `calm-meditation.png` | Calm app meditation screen. Deep warm gradient, breathing orb, atmospheric depth. | 8-9/10 | Passes: Breath, Living, Time, Choreography |
| `bootstrap-form.png` | Default Bootstrap form. White bg, standard inputs, no visual treatment. | 4-5/10 | Technically correct, zero emotional quality |
| `notion-settings.png` | Notion settings page. Clean, consistent, well-structured but minimal motion. | 7/10 | Good hierarchy and consistency, low Living and Choreography |
| `neon-gaming.png` | Over-designed gaming UI. Neon colors, busy particles, competing animations. | 3-4/10 | Fails Breath (stressful), anti-pattern: visual noise |
| `empty-state-good.png` | Encouraging empty state with illustration and warm copy. | 7-8/10 | Passes Breath, good emotional design for first-time users |
| `empty-state-bad.png` | "No data found" on a blank white screen. | 2/10 | Fails everything. Zero effort on emotional design. |

### Running Evaluations

```bash
# Capture all test cases
for case in generic-dark calm-meditation bootstrap-form notion-settings; do
  # Provide screenshot to Eyes & Ears
  echo "Review /test-cases/$case.png — score 1-10 with justification"
done
```

### Calibration Rules

- If the agent rates `generic-dark-dashboard.png` above 6/10, its standards are too low. Recalibrate.
- If the agent rates `calm-meditation.png` below 7/10, its standards are too high or it's not detecting atmospheric quality.
- Scores should be within ±1 of expected range. Wider deviation indicates miscalibration.

## Metrics

### Accuracy Metrics
| Metric | Definition | Target |
|--------|-----------|--------|
| **Score Calibration** | Agent's rating vs human rating on golden dataset | Within ±1 point |
| **Anti-Pattern Detection Rate** | % of known anti-patterns correctly identified | >85% |
| **False Positive Rate** | % of well-designed screens flagged as problematic | <10% |
| **Actionability** | % of suggested fixes that include specific CSS/code values | >90% |
| **Fix Correctness** | % of auto-applied fixes that improve the score (not break it) | >80% |

### Operational Metrics
| Metric | Definition | Target |
|--------|-----------|--------|
| **Review Time** | Time from screenshot capture to completed review | <30s per screen |
| **Token Usage** | Tokens consumed per review (screenshot + analysis) | Track per review |
| **Screenshot Success Rate** | % of capture attempts that produce a usable image | >95% |

## Edge Cases & Limitations

### Known Limitations

1. **Animation quality cannot be assessed from static screenshots.** Eyes & Ears can detect IF animations exist (by reading code) but cannot evaluate how they FEEL. Multi-frame capture (3-5 screenshots in quick succession) partially addresses this but doesn't replace seeing the actual motion.

2. **Sound design is code-evaluated, not heard.** The agent reads the sound implementation code and evaluates the DESIGN (what sounds exist, when they trigger, what they synthesize) but cannot hear the actual audio output.

3. **Color perception depends on screenshot fidelity.** PNG compression, display color profiles, and transparent background compositing can shift colors. The agent evaluates what's in the PNG, which may differ from what the user sees on their calibrated display.

4. **Subjective taste baseline.** Eyes & Ears is calibrated against premium consumer apps (Calm, Headspace, Notion, Linear). If your product targets a different aesthetic (brutalist, maximalist, retro), tell the agent to adjust its benchmarks.

5. **Screenshot-only for live mode.** The agent can trigger states via HTTP endpoints but cannot physically interact with the UI (click, scroll, hover). It evaluates visual OUTPUT, not interactive FEEL.

### Guardrails

1. **Never auto-apply fixes without user approval** in production codebases. The fix mode is for development environments only.

2. **Always read design reference docs first** if they exist. Don't critique a red button as "wrong color" if the design system specifies red for that state.

3. **Score honestly.** The agent should never inflate scores to avoid conflict. A 3/10 is a 3/10 even if the developer worked hard on it. Honest feedback prevents shipping mediocre UI.

4. **Acknowledge uncertainty.** If a screenshot is ambiguous (is that a loading state or an empty state?), the agent should ask rather than guess.
