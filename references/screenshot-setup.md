# Screenshot Setup Guide

## By Platform

### Electron Apps

The gold standard. Electron's `webContents.capturePage()` captures the renderer content as a PNG — no OS permissions needed, no window management issues, works on transparent windows.

**Full dev test server (recommended):**

```typescript
// Add to your Electron main process (dev only)
if (!app.isPackaged) {
  const http = require('http');
  const fs = require('fs');

  // Define your app's states/screens
  const triggers: Record<string, () => void> = {
    '/home': () => navigateTo('home'),
    '/settings': () => navigateTo('settings'),
    '/profile': () => navigateTo('profile'),
    // Add all your screens/states here
  };

  http.createServer(async (req, res) => {
    const url = (req.url || '/').split('?')[0];

    // Screenshot endpoint
    if (url === '/screenshot') {
      try {
        const image = await mainWindow.webContents.capturePage();
        const png = image.toPNG();
        const outPath = `/tmp/capture-${Date.now()}.png`;
        fs.writeFileSync(outPath, png);
        res.writeHead(200, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({ path: outPath, size: image.getSize() }));
      } catch (err) {
        res.writeHead(500, { 'Content-Type': 'text/plain' });
        res.end(`Failed: ${err.message}`);
      }
      return;
    }

    // State endpoint
    if (url === '/state') {
      res.writeHead(200, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ state: getCurrentState() }));
      return;
    }

    // Trigger endpoints
    const trigger = triggers[url];
    if (trigger) {
      trigger();
      res.writeHead(200, { 'Content-Type': 'text/plain' });
      res.end(`ok: ${url}`);
    } else {
      res.writeHead(404, { 'Content-Type': 'text/plain' });
      res.end(`Unknown: ${url}\nAvailable: ${Object.keys(triggers).join(', ')}, /screenshot, /state`);
    }
  }).listen(9999);
}
```

**Usage from Eyes & Ears:**
```bash
# Trigger a state and capture
curl -s localhost:9999/settings
sleep 1.5
SHOT=$(curl -s localhost:9999/screenshot | python3 -c "import sys,json; print(json.load(sys.stdin)['path'])")
# Eyes & Ears reads the PNG at $SHOT
```

### Web Apps (Next.js, React, Vue, etc.)

**Option A: Puppeteer script**
```javascript
// scripts/capture-screens.js
const puppeteer = require('puppeteer');

const screens = [
  { name: 'home', url: 'http://localhost:3000/' },
  { name: 'dashboard', url: 'http://localhost:3000/dashboard' },
  { name: 'settings', url: 'http://localhost:3000/settings' },
  { name: 'login', url: 'http://localhost:3000/login' },
];

(async () => {
  const browser = await puppeteer.launch();
  const page = await browser.newPage();
  await page.setViewport({ width: 1440, height: 900 });

  for (const screen of screens) {
    await page.goto(screen.url, { waitUntil: 'networkidle0' });
    await page.screenshot({
      path: `/tmp/capture-${screen.name}.png`,
      fullPage: false,
    });
    console.log(`Captured: ${screen.name}`);
  }

  await browser.close();
})();
```

**Option B: macOS screencapture**
```bash
# Capture the focused window
screencapture -x /tmp/capture.png
```

### Mobile Apps (React Native / Flutter)

**iOS Simulator:**
```bash
xcrun simctl io booted screenshot /tmp/ios-capture.png
```

**Android Emulator:**
```bash
adb exec-out screencap -p > /tmp/android-capture.png
```

## Tips

- **Wait after state change.** Animations need time to complete. 1-1.5 seconds is usually enough.
- **Capture at consistent viewport size.** Different window sizes produce different layouts. Standardize.
- **Capture both light and dark mode** if your app supports both.
- **Capture empty states AND populated states.** The empty state is often the first thing a new user sees.
- **Clean up captures.** Delete `/tmp/capture-*.png` after the review session.
