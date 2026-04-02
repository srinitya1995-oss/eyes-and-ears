---
name: shipcheck
description: Product shipping readiness audit. Use when preparing to launch, monetize, or go public with any software product. Runs a 35-item gap analysis across engineering, product, and quality. Triggers on "ready to ship?", "can I launch?", "what am I missing?", "pre-launch audit", "ship checklist", "go-to-market readiness", or any question about whether a product is ready for users.
license: CC BY-NC-SA 4.0
metadata:
  author: srinitya
  version: "1.0.0"
---

# Shipcheck — Are You Actually Ready to Ship?

Every founder thinks they're 90% done. They're usually 40% done on the things that matter and 100% done on the things that don't.

Shipcheck is a 35-item audit that tells you exactly what's missing before you can put this in front of real users — and what's missing before you can charge money for it.

It's the checklist a Big4 consultant and a senior Netflix engineer would run on your product before letting you ship.

## How to Use

### Full Audit
Run all 35 items. Score each as Done, Partial, or Missing. The result is a clear picture of where you actually are.

> "Run a full Shipcheck audit on this project. Read the codebase, check for each item, and give me the honest status."

### Targeted Check
Check a specific tier before a milestone.

> "Run Shipcheck Tier 1 only — am I safe to do a private beta?"

### Pre-Launch Gate
Use as a go/no-go decision framework.

> "I want to launch next week. Run Shipcheck and tell me what will embarrass me."

---

## Tier 1: Must-Fix Before Any Public Release

These are the items that, if missing, will cause real problems — data loss, crashes users can't report, security holes, or unmaintainable code that blocks future progress.

### 1.1 Test Suite
- [ ] Unit tests for core business logic (state machines, data transformations, validation rules)
- [ ] Integration tests for critical paths (user signup → first action → result)
- [ ] Target: 80%+ coverage on core logic, not vanity coverage on utility functions

**Why it matters:** Without tests, every change is a dice roll. You will ship regressions. Users will hit bugs you can't reproduce. Your refactoring ability drops to zero.

**What to test first:** The state machine. Whatever controls "what happens when the user does X" — that's your highest-risk code. Then data persistence. Then API integrations.

**Recommended tools:** Vitest (fast, TypeScript-native), Jest (ecosystem), Playwright (e2e). Pick one and commit.

### 1.2 CI/CD Pipeline
- [ ] Automated type checking on every push
- [ ] Automated lint on every push
- [ ] Automated tests on every push
- [ ] Automated build on tagged releases
- [ ] Build artifacts published to distribution channel

**Why it matters:** Manual builds break. You will forget to run tests before pushing. CI catches what you miss.

**Minimum viable CI:** GitHub Actions with 4 steps: install → typecheck → lint → test. Add build on tags. This is 20 lines of YAML.

### 1.3 Data Migration System
- [ ] Versioned schema (numbered migrations or version field)
- [ ] Migration runner on app launch (apply unapplied migrations)
- [ ] Tested: what happens when a user with v1 schema opens v3 app?

**Why it matters:** You WILL change your data schema. Without migrations, existing users' data breaks on update. They lose everything. They leave a 1-star review.

**Minimum viable migration:** A `schema_version` integer in your database. On launch, check version, run any migrations between current and latest. Each migration is a function that transforms the schema.

### 1.4 Linting & Formatting
- [ ] ESLint or equivalent configured with project-appropriate rules
- [ ] Prettier or equivalent for consistent formatting
- [ ] Pre-commit hook (optional but recommended)

**Why it matters:** Inconsistent code style makes review harder, merges messier, and AI-generated code unpredictable. 10 minutes of setup, permanent returns.

### 1.5 Core Architecture Hygiene
- [ ] No god files (>400 lines handling multiple concerns)
- [ ] Clear separation: state management, UI rendering, business logic, data access
- [ ] Each module has one clear responsibility and a well-defined interface

**Why it matters:** A 500-line App.tsx that handles routing, state, IPC, and keyboard shortcuts is a single point of failure. One bad merge breaks everything. Refactoring is terrifying.

**The test:** Can you explain what each file does in one sentence? If not, it's doing too much.

### 1.6 Bundle Size Audit
- [ ] Measured: what is the total size of the shipped artifact?
- [ ] Budget set: what's acceptable for your distribution channel?
- [ ] Heavy dependencies identified and justified

**Why it matters:** A 300MB Electron app for a simple utility is a bad first impression. A 15MB React bundle kills mobile performance. Know your numbers.

**Benchmarks:** Electron app: <150MB. Web app: <500KB JS bundle. Mobile: <30MB initial download.

### 1.7 Startup Performance
- [ ] Measured: time from launch to first usable screen
- [ ] Budget set: target threshold
- [ ] Critical path identified and optimized if over budget

**Why it matters:** Users judge your app in the first 3 seconds. If it takes 5 seconds to show anything, 30% of users close it before they start.

**Benchmarks:** Desktop app: <2s cold start. Web app: <1.5s First Contentful Paint. Mobile: <3s to interactive.

### 1.8 Privacy Policy
- [ ] Written document covering: what data is collected, where it's stored, who can access it, how to delete it
- [ ] Hosted publicly (website or in-app)
- [ ] Accurate — actually reflects what the code does

**Why it matters:** App Store requires it. GDPR requires it. Users increasingly check. "We don't collect data" is a valid privacy policy — write it down.

### 1.9 Terms of Service
- [ ] Basic ToS covering: license grant, limitation of liability, no warranty
- [ ] Hosted publicly

**Why it matters:** Legal protection. Without ToS, you're implicitly making guarantees you can't keep.

### 1.10 Input Validation
- [ ] All user inputs validated before processing
- [ ] All IPC/API boundaries have type checking (not just TypeScript — runtime validation)
- [ ] No `as unknown as` casts on data from external sources

**Why it matters:** A malformed input from a compromised client (or a bug) can corrupt your database, crash your server, or create security vulnerabilities. Trust boundaries must have runtime guards.

**Tools:** Zod (TypeScript runtime validation), Joi, io-ts. Or manual checks — just don't trust `as string`.

### 1.11 Data Backup & Restore
- [ ] Export: users can get their data out (JSON, CSV, or equivalent)
- [ ] Import: users can restore from an export
- [ ] Delete: users can wipe their data completely

**Why it matters:** Users who can't get their data out feel trapped. Users who lose data on reinstall feel betrayed. GDPR mandates data portability and deletion.

---

## Tier 2: Must-Fix Before Charging Money

These items aren't blocking a free beta, but they're blocking revenue. No one pays for a product that looks generic, has no retention mechanism, or can't explain why it's better than the alternative.

### 2.1 Visual Quality
- [ ] The product does NOT look AI-generated (see anti-patterns in Soul skill)
- [ ] Distinctive font — not system defaults
- [ ] Color palette with intentional temperature — not generic dark mode
- [ ] Background depth — texture, grain, layers — not flat surfaces
- [ ] Consistent visual language across all screens

**Why it matters:** Visual quality is the first signal of product quality. If it looks like a template, users assume it IS a template. No one pays premium for generic.

**Recommended companion:** Use the [Soul](https://github.com/srinitya1995-oss/soul) skill to score emotional quality.

### 2.2 Distinctive Visual Identity
- [ ] A first-time user can identify this app from a screenshot with no text
- [ ] The visual style is documented (design reference, design tokens)
- [ ] All screens share one clear visual thread

**Why it matters:** If your app looks like it could be any app, it's not a product — it's a prototype. Identity is what makes people remember and return.

### 2.3 Retention Mechanism
- [ ] Documented answer to: "Why does a user come back on day 7?"
- [ ] At least one of: progression/milestones, streaks, evolving content, personalization that deepens over time, daily/weekly value delivery
- [ ] Measured: what's the day-7 retention rate? (If you can't measure, that's also a problem)

**Why it matters:** Acquisition without retention is a leaky bucket. Every dollar spent getting users is wasted if they leave after day 3.

### 2.4 Content & Value Depth
- [ ] Enough content/functionality to sustain daily use for 30+ days
- [ ] Mechanism to add new content without shipping an app update
- [ ] Content doesn't become repetitive (variety, rotation, personalization)

**Why it matters:** Shallow products hit a wall. The user has "seen everything" by week 2. Depth is what separates a tool from a product.

### 2.5 Competitive Positioning
- [ ] Written doc answering: "Why this over [top 3 alternatives]?"
- [ ] At least one defensible differentiator (not just "better design")
- [ ] Positioning reflected in marketing copy and onboarding

**Why it matters:** "It's like X but better" isn't positioning. Users need to understand what makes you different in one sentence. If you can't articulate it, they can't either.

### 2.6 Monetization Strategy
- [ ] Pricing model defined (free, freemium, subscription, one-time)
- [ ] Free vs paid boundary defined (what's behind the paywall?)
- [ ] Price point researched (what do competitors charge? What's the user's willingness to pay?)

**Why it matters:** Bolting on monetization after launch is 10x harder than designing for it from the start. The pricing model shapes the product.

### 2.7 User Feedback Mechanism
- [ ] In-app way for users to signal satisfaction/dissatisfaction
- [ ] Feedback data is collected and reviewed regularly
- [ ] At least one channel for qualitative feedback (email, Discord, form)

**Why it matters:** Without feedback, you're guessing what to build next. You'll optimize the wrong things. The features users love might not be the ones you expect.

### 2.8 User Acquisition Strategy
- [ ] Documented plan for first 100 users
- [ ] At least one distribution channel identified (App Store, Product Hunt, organic, paid)
- [ ] Landing page or listing with clear value proposition

**Why it matters:** "Build it and they will come" is not a strategy. Every product needs a plan for how users discover it.

### 2.9 Onboarding Conversion
- [ ] New user → first value moment in under 2 minutes
- [ ] Onboarding can be skipped by power users
- [ ] Drop-off points identified and minimized

**Why it matters:** 40-60% of users who start onboarding don't finish. Every step is a filter. The faster you deliver value, the more users survive to become customers.

### 2.10 Analytics & Measurement
- [ ] Core metrics defined (activation, retention, engagement, revenue)
- [ ] Instrumentation in place to measure them
- [ ] Privacy-respecting (opt-in, no PII, or clearly disclosed)

**Why it matters:** You can't improve what you don't measure. But measure the RIGHT things — not vanity metrics (page views) but behavior metrics (did the user complete the core action?).

---

## Tier 3: Should-Fix for Quality

These items separate good products from great ones. They won't block your launch, but they'll determine whether users recommend you or forget you.

### 3.1 Error Handling
- [ ] Every screen has a graceful error state (not blank screen, not console error)
- [ ] Network failures show user-friendly messages
- [ ] Data corruption is handled (fallback, recovery, or clear error)

### 3.2 Performance Under Load
- [ ] Tested with realistic data volumes (not just empty states)
- [ ] Memory usage monitored over extended use (no leaks)
- [ ] CPU usage acceptable during idle (not draining battery)

### 3.3 Crash Reporting
- [ ] Crash/error reports collected (opt-in, privacy-respecting)
- [ ] Reports are actionable (stack traces, not just "something crashed")
- [ ] Process for reviewing and prioritizing crash reports

### 3.4 Accessibility
- [ ] Keyboard navigation for all core flows
- [ ] Screen reader tested (VoiceOver, NVDA, or TalkBack)
- [ ] Color contrast meets WCAG AA
- [ ] Reduced motion respected

### 3.5 Platform Coverage
- [ ] Primary platform tested and stable
- [ ] Secondary platforms identified and prioritized
- [ ] Platform-specific bugs documented

### 3.6 Auto-Update
- [ ] Update mechanism exists (in-app, App Store, or manual download prompt)
- [ ] Updates don't break user data (see 1.3 migrations)
- [ ] Users know what changed (release notes, changelog)

### 3.7 Feature Flags
- [ ] Ability to enable/disable features without shipping a new build
- [ ] Used for: gradual rollouts, A/B testing, or kill switches

### 3.8 Internationalization
- [ ] All user-facing strings extractable to locale files
- [ ] Even if launching English-only, the infrastructure is there
- [ ] Date, time, number formatting is locale-aware

### 3.9 Documentation
- [ ] User-facing: what is this, how does it work, how to get help
- [ ] Developer-facing: how to set up, build, test, deploy
- [ ] Both are findable (in-app, website, or README)

### 3.10 Security Audit
- [ ] Dependencies scanned for known vulnerabilities
- [ ] Secrets not hardcoded (no API keys in source)
- [ ] Authentication (if applicable) follows current best practices

### 3.11 Offline Resilience
- [ ] App functions without network (or clearly communicates what's unavailable)
- [ ] Data sync handles conflicts when coming back online
- [ ] No silent data loss during offline periods

### 3.12 User Customization
- [ ] Users can adjust key behaviors (notifications, appearance, frequency)
- [ ] Preferences persist across sessions
- [ ] Defaults are sensible (users who never customize still have a good experience)

### 3.13 Release Process
- [ ] Documented: how to cut a release
- [ ] Versioning strategy (semver or equivalent)
- [ ] Changelog maintained

### 3.14 Support Process
- [ ] Users know how to get help (visible in app or website)
- [ ] Response time expectations set
- [ ] Common issues documented (FAQ or knowledge base)

---

## Scoring Your Readiness

After running the audit, count your status:

| Status | Meaning |
|--------|---------|
| **Done** | Fully implemented and verified |
| **Partial** | Started but incomplete or untested |
| **Missing** | Not implemented at all |

### Go/No-Go Thresholds

**Private Beta (friends & family):**
- Tier 1: 7+ Done, no Missing on 1.1, 1.3, 1.8
- Tier 2: Not required
- Tier 3: Not required

**Public Beta (open signups):**
- Tier 1: All Done
- Tier 2: 5+ Done, including 2.1, 2.3, 2.7
- Tier 3: 3.1, 3.4 Done

**Paid Launch (charging money):**
- Tier 1: All Done
- Tier 2: All Done
- Tier 3: 8+ Done

**Funding/Demo (showing investors):**
- Tier 1: 1.1, 1.5, 1.6 Done (proves engineering competence)
- Tier 2: 2.1, 2.2, 2.5, 2.6 Done (proves product thinking)
- Tier 3: Nice-to-have

---

## Companion Skills & Agents

Shipcheck tells you WHAT's missing. These tools help you FIX what's missing:

| What Shipcheck finds | Recommended tool |
|---------------------|-----------------|
| 2.1 Visual quality is low | [Soul](https://github.com/srinitya1995-oss/soul) — emotional quality scoring |
| 1.1 No tests | Vitest + TDD skill (superpowers:test-driven-development) |
| 1.2 No CI/CD | GitHub Actions template (included in references) |
| 1.5 God files | Decomposition checklist (in references/decomposition.md) |
| 2.5 No competitive positioning | Positioning canvas (in references/positioning.md) |
| 2.3 No retention mechanism | Retention playbook (in references/retention.md) |

---

## Philosophy

Most products fail not because the features are missing, but because the foundation is missing. Tests, migrations, legal docs, performance budgets — these aren't exciting. They're not features you can demo. But they're the difference between a product that survives contact with real users and one that doesn't.

The three tiers reflect three levels of risk:
- **Tier 1** prevents damage (data loss, legal exposure, unrecoverable bugs)
- **Tier 2** prevents irrelevance (no differentiation, no retention, no revenue)
- **Tier 3** prevents mediocrity (poor accessibility, no offline support, no customization)

Ship in order. Skip at your own risk.
