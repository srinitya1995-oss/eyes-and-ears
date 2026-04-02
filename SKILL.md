---
name: eyes-and-ears
description: Visual QA agent that screenshots your running app and critiques the design. Not code review — pixel review. 4 modes - mockup preview, live app, before/after comparison, UX flow audit. Use when you want honest visual feedback on running software, when designs look "off" but you can't explain why, when checking if implementation matches mockup, or when auditing user flows for coherence. Triggers on "review the UI", "does this look right", "visual QA", "screenshot and critique", "eyes and ears", "check the design".
license: CC BY-NC-SA 4.0
metadata:
  author: srinitya
  version: "1.0.0"
---

# Eyes & Ears — Visual QA That Actually Looks at Your App

Code reviewers read code. Linters check syntax. Accessibility scanners check ARIA attributes. None of them LOOK at the actual pixels on screen.

Eyes & Ears does. It screenshots your running application, evaluates what it sees, and either fixes the issues or tells you exactly what's wrong — with specific CSS values, not vague feedback.

## Prerequisites

Eyes & Ears needs a way to capture screenshots. It supports three approaches:

### 1. Electron Apps (recommended)
Add a screenshot endpoint to your dev server:
```typescript
// In your Electron main process (dev only)
const http = require('http');
http.createServer(async (req, res) => {
  if (req.url === '/screenshot') {
    const image = await mainWindow.webContents.capturePage();
    const png = image.toPNG();
    const path = `/tmp/app-capture-${Date.now()}.png`;
    require('fs').writeFileSync(path, png);
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ path }));
  }
}).listen(9999);
```

Then Eyes & Ears captures with: `curl localhost:9999/screenshot`

### 2. Web Apps
Use the browser screenshot approach:
```bash
# macOS
screencapture -x /tmp/app-capture.png

# Or use Puppeteer/Playwright for headless capture
```

### 3. Any Platform
Take a manual screenshot and tell Eyes & Ears to read it:
> "Read /tmp/my-screenshot.png and run a visual QA review"

---

## The 4 Modes

### Mode 1: Mockup Review (pre-code)

**When:** You have an HTML mockup or design preview and want feedback BEFORE writing production code.

**How:**
> "Screenshot the mockup at localhost:3456 and review it. Is this worth building?"

**What it evaluates:**
- Does the layout have intentional hierarchy? (What does the eye see first, second, third?)
- Is the color temperature consistent? (All warm, all cool, or mixed?)
- Does the spacing breathe? (Generous padding, or cramped?)
- Would someone screenshot this and share it?
- Does it match any anti-patterns? (Centered void, flat background, safe palette)

**Output:** Rating + 3 specific fixes with exact CSS values + whether to proceed to production code.

### Mode 2: Live App Review

**When:** Your app is running and you want to evaluate the actual rendered UI.

**How:**
> "The app is running. Capture screenshots of each state and run a visual QA review."

For apps with a dev test server:
> "Trigger each state via the dev server, capture screenshots, and review them all for visual consistency."

**What it evaluates:**
- Cross-screen consistency — do all screens feel like one app?
- Color temperature — warm throughout, or cold colors snuck in?
- Typography hierarchy — heading/body/label sizes consistent?
- Card/panel consistency — same treatment everywhere?
- Spatial composition — any variety or everything centered?
- Anti-pattern check against common AI-generated UI traps

**Output:** Per-screen rating + cross-screen consistency score + top 5 fixes ranked by impact.

### Mode 3: Comparison (mockup vs implementation)

**When:** You built a mockup, then implemented it, and want to check for drift.

**How:**
> "Compare the mockup at localhost:3456 with the live app screenshot. Where does the implementation drift from the design?"

**What it evaluates:**
- Color differences (exact hex comparison)
- Spacing differences (padding, margins, gaps)
- Typography differences (font size, weight, line-height)
- Missing elements (things in the mockup that didn't make it to code)
- Added elements (things in the code that weren't in the mockup)
- Animation/motion differences (static mockup vs live transitions)

**Output:** Drift report with specific file:line references for each deviation.

### Mode 4: UX Flow Audit

**When:** You want to evaluate the entire user journey, not just individual screens.

**How:**
> "Audit the full user flow from first launch to daily use. Read the code to trace each journey and evaluate coherence."

**What it evaluates:**

**5 flow dimensions:**

1. **Coherence** — Does each transition make emotional sense? Are there jarring jumps between screens?

2. **Information Architecture** — Is the right information on the right screen? Anything shown too early (overwhelming) or too late (useless)?

3. **Cognitive Load** — How many decisions per screen? (Target: 1-2 max.) Is there a clear primary action? Could someone use this flow half-asleep?

4. **Accessibility** — Can every flow be completed with keyboard only? Is focus managed between screen transitions? Are screen reader users informed of changes?

5. **State Transition Quality** — Do animations between states tell a story? Are there dead moments with no feedback? Does the exit of one screen set up the entrance of the next?

**Output:** Per-flow rating (1-10) + critical issues that need immediate fixes + non-critical suggestions.

---

## How to Capture Screenshots

### Electron Apps with Dev Test Server

The most powerful setup. Add HTTP endpoints to trigger UI states:

```typescript
// Dev-only state triggers
const stateActions = {
  '/login': () => showScreen('login'),
  '/dashboard': () => showScreen('dashboard'),
  '/settings': () => showScreen('settings'),
  '/error': () => showScreen('error'),
  '/empty': () => showScreen('empty-state'),
};

// Screenshot endpoint using Electron's capturePage
app.get('/screenshot', async (req, res) => {
  const image = await mainWindow.webContents.capturePage();
  const path = `/tmp/capture-${Date.now()}.png`;
  fs.writeFileSync(path, image.toPNG());
  res.json({ path, state: currentState });
});
```

Then Eyes & Ears can:
```bash
curl localhost:9999/dashboard    # trigger state
sleep 1.5                        # wait for render
curl localhost:9999/screenshot   # capture
```

### Web Apps with Puppeteer

```javascript
const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.goto('http://localhost:3000/dashboard');
await page.screenshot({ path: '/tmp/dashboard.png', fullPage: true });
```

### Manual Screenshots

For any app, use OS screenshot tools:
```bash
# macOS — full screen
screencapture -x /tmp/capture.png

# macOS — specific window (by window ID)
screencapture -l <windowID> /tmp/capture.png
```

---

## What Eyes & Ears is NOT

- **Not a code linter.** It doesn't check TypeScript, ESLint, or code style. It checks pixels.
- **Not an accessibility scanner.** Use axe-core or Lighthouse for WCAG compliance. Eyes & Ears evaluates visual quality, not spec compliance.
- **Not a design tool.** It evaluates existing UI — it doesn't generate new designs.
- **Not automated testing.** It doesn't verify functionality. It verifies that the UI LOOKS right and FEELS right.

## What Eyes & Ears IS

- A **visual critic** with high standards. It compares your UI against premium benchmarks (Calm, Headspace, Apple, Notion) and tells you where you fall short.
- A **consistency checker** that catches when one screen uses different card styles, font sizes, or color temperatures from the rest.
- A **flow evaluator** that traces user journeys and identifies where the experience feels jarring, disconnected, or confusing.
- An **honest reviewer** that says "this is a 4/10" when it's a 4/10, not "looks great!" when it doesn't.

---

## Integration with Other Skills

| Skill | How it works with Eyes & Ears |
|-------|------------------------------|
| [Soul](https://github.com/srinitya1995-oss/soul) | Soul provides the scoring rubric (7 emotional-impact tests). Eyes & Ears captures the screenshots and applies the rubric to what it sees. |
| [Shipcheck](https://github.com/srinitya1995-oss/shipcheck) | Shipcheck item 2.1 (Visual Quality) is assessed BY Eyes & Ears. When Shipcheck says "visual quality is low," Eyes & Ears is what tells you exactly what's wrong. |
| frontend-design | Use frontend-design to generate UI, then Eyes & Ears to evaluate the result. Generate → Review → Iterate. |

---

## Configuration

Eyes & Ears adapts to your project. Tell it your context:

> "This is a fintech dashboard targeting enterprise users. The design benchmark is Linear and Notion, not Calm or Headspace. Review accordingly."

Or:

> "This is a children's learning app. Evaluate for warmth, playfulness, and accessibility. The benchmark is Duolingo and Khan Academy."

The agent adjusts its standards and comparison benchmarks based on context.

---

## The Critique Framework

When Eyes & Ears reviews a screenshot, it follows this structure:

1. **First Impression (2 seconds)** — What draws the eye? What's the immediate emotional response?
2. **Hierarchy Check** — Can you identify primary, secondary, tertiary content at a glance?
3. **Consistency Check** — Does this screen match the visual language of other screens?
4. **Anti-Pattern Scan** — Does this match any known AI-generated UI traps?
5. **The Screenshot Test** — Would someone share this on Twitter/LinkedIn? Why or why not?
6. **3 Specific Fixes** — Exact CSS/component changes, not vague suggestions. File paths and line numbers when possible.
7. **Rating** — Honest 1-10 with justification.

The agent then either implements the fixes directly (if it has write access) or reports them for manual implementation.
