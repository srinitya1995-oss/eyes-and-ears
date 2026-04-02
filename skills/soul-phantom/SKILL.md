---
name: soul-phantom
description: Dev test server for programmatic UI testing. Adds HTTP endpoints to trigger UI states and capture screenshots without clicking. Use when testing Electron apps, when AI agents need to interact with running UIs, or when setting up automated visual testing. Triggers on "phantom", "dev test server", "screenshot endpoint", "trigger UI state", "programmatic testing".
license: CC BY-NC-SA 4.0
metadata:
  author: srinitya
  version: "1.0.0"
---

# Soul Phantom — Programmatic UI Testing Without Clicking

AI agents can't click buttons. Automated tests struggle with transparent Electron windows. Manual testing is slow and unreliable.

Phantom adds an HTTP dev server to your app that lets anything — AI agents, curl commands, CI scripts — trigger UI states and capture pixel-perfect screenshots.

```bash
curl localhost:9999/settings          # show settings screen
curl localhost:9999/screenshot        # capture what's on screen
curl localhost:9999/state             # get current state as JSON
```

## Setup

### Electron Apps

Add to your main process (dev only):

```typescript
if (!app.isPackaged) {
  const http = require('http');
  const fs = require('fs');

  // 1. Define your app's triggerable states
  const triggers: Record<string, () => void> = {
    '/home': () => setState('home'),
    '/settings': () => setState('settings'),
    '/onboarding': () => setState('onboarding'),
    '/error': () => setState('error'),
    '/empty': () => setState('empty'),
    // Add every state/screen your app has
  };

  // 2. Create the server
  http.createServer(async (req, res) => {
    const url = (req.url || '/').split('?')[0];

    // Screenshot endpoint — captures renderer content as PNG
    if (url === '/screenshot') {
      const image = await mainWindow.webContents.capturePage();
      const png = image.toPNG();
      const path = `/tmp/phantom-${Date.now()}.png`;
      fs.writeFileSync(path, png);
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ path, size: image.getSize() }));
      return;
    }

    // Raw PNG endpoint — viewable in browser
    if (url === '/screenshot.png') {
      const image = await mainWindow.webContents.capturePage();
      res.writeHead(200, { 'Content-Type': 'image/png' });
      res.end(image.toPNG());
      return;
    }

    // State query endpoint
    if (url === '/state') {
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ state: getCurrentState() }));
      return;
    }

    // Dismiss/reset endpoint
    if (url === '/dismiss') {
      dismissCurrentState();
      res.writeHead(200, { 'Content-Type': 'text/plain' });
      res.end('ok: dismissed');
      return;
    }

    // State trigger endpoints
    const trigger = triggers[url];
    if (trigger) {
      trigger();
      res.writeHead(200, { 'Content-Type': 'text/plain' });
      res.end(`ok: ${url}`);
    } else {
      res.writeHead(404, { 'Content-Type': 'text/plain' });
      res.end([
        `Unknown: ${url}`,
        `Available: ${Object.keys(triggers).join(', ')}`,
        `Special: /screenshot, /screenshot.png, /state, /dismiss`,
      ].join('\n'));
    }
  }).listen(9999, () => {
    console.log('Phantom: http://localhost:9999');
  });
}
```

### Web Apps

For web apps, add a dev-only API route:

```typescript
// Next.js: app/api/phantom/[action]/route.ts (dev only)
// Express: app.get('/phantom/:action', ...)
// The pattern is the same — HTTP endpoint → state trigger
```

For screenshots, use Puppeteer:

```typescript
if (url === '/screenshot') {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  await page.goto(`http://localhost:3000${currentRoute}`);
  const buffer = await page.screenshot();
  await browser.close();
  res.end(buffer);
}
```

## Usage Patterns

### Manual testing from terminal
```bash
# Cycle through all states and visually inspect
for state in home settings profile error empty; do
  curl -s localhost:9999/$state
  sleep 1
  open "http://localhost:9999/screenshot.png"  # opens in browser
  read -p "Press enter for next state..."
done
```

### AI agent visual review
```bash
# Eyes & Ears integration
curl -s localhost:9999/settings > /dev/null
sleep 1.5
PATH=$(curl -s localhost:9999/screenshot | jq -r .path)
# Agent reads the PNG and evaluates
```

### Automated visual regression
```bash
# Capture baseline screenshots
for state in home settings profile; do
  curl -s localhost:9999/$state > /dev/null
  sleep 1
  curl -s localhost:9999/screenshot | jq -r .path | xargs -I{} cp {} baseline/$state.png
done

# After code changes, capture and diff
for state in home settings profile; do
  curl -s localhost:9999/$state > /dev/null
  sleep 1
  curl -s localhost:9999/screenshot | jq -r .path | xargs -I{} cp {} current/$state.png
  # Compare with ImageMagick or similar
  compare baseline/$state.png current/$state.png diff/$state.png
done
```

### Full functional test
```bash
# Test every state transition
echo "=== Testing all states ==="
for state in home settings onboarding error empty; do
  echo "--- $state ---"
  curl -s localhost:9999/$state
  sleep 1
  RESULT=$(curl -s localhost:9999/state)
  echo "State: $RESULT"
  curl -s localhost:9999/dismiss > /dev/null
  sleep 0.5
done
echo "=== All states OK ==="
```

## Why Phantom Exists

The specific problem: **Electron transparent windows break every testing tool.**

- Playwright can't target transparent overlay windows
- AppleScript `click at` needs Accessibility permissions
- screencapture captures the full screen — transparent content blends into the desktop
- Spectron is deprecated

Phantom solves this by using Electron's own `webContents.capturePage()` — which captures the renderer content perfectly, even on transparent windows with no background. The HTTP endpoint makes it accessible to any tool.

## Endpoints Reference

| Endpoint | Method | Returns | Description |
|----------|--------|---------|-------------|
| `/{state}` | GET | `ok: /{state}` | Triggers a UI state |
| `/screenshot` | GET | `{"path": "/tmp/...", "size": {...}}` | Captures PNG, returns path |
| `/screenshot.png` | GET | PNG binary | Captures PNG, returns image directly |
| `/state` | GET | `{"state": "current"}` | Returns current state |
| `/dismiss` | GET | `ok: dismissed` | Dismisses/resets current state |

## Security

Phantom runs on `localhost:9999` in dev mode only. The `if (!app.isPackaged)` guard ensures it NEVER runs in production builds. No authentication is needed because it's localhost-only.

**Never** ship Phantom to production. It exposes your app's internal state machine to HTTP requests.
