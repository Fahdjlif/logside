# Logside: console.log output and network requests next to your code in WebStorm and IntelliJ IDEA

Logside is a plugin for **WebStorm** and **IntelliJ IDEA** that shows what your running **Node.js** app or browser page logs at the end of the line that logged it, while you work in the editor. Server and browser output arrive in one Console, in time order. No browser developer tools on a second screen.

![Logside: console output and network requests next to the code in WebStorm](https://www.lingway.io/images/products/hero-logside.webp)

**[Install from JetBrains Marketplace](https://plugins.jetbrains.com/plugin/36650-logside)** · [Product page](https://www.lingway.io/products/logside?utm_source=github) · [Getting started](https://www.lingway.io/logside-getting-started?utm_source=github) · [Troubleshooting](https://www.lingway.io/logside-troubleshooting?utm_source=github) · [Video](https://www.youtube.com/watch?v=8ZFpD-FaYJQ)

This repository holds the documentation and the issue tracker. Logside is made by [Lingway](https://www.lingway.io/?utm_source=github).

## What it does

- **Values next to the code**: each `console.log`, `warn`, `error` and the other console calls show their latest value at the end of their line, with a count when the line runs again.
- **Errors on the line that threw**: uncaught errors and unhandled rejections appear on their line, with the message.
- **Hover for the whole value**: as a tree, with the time, the process and the call stack as links to your code.
- **One Console for server and browser**: filters for text, level and source, and a search that looks inside logged values.
- **Node.js with no setup**: programs started from the IDE's terminal or from Node.js and npm run configurations are captured. Nothing in your project or `node_modules` is changed.
- **Browser pages**: **Open in Logside Browser** starts a Chromium-based browser with its own profile, or Logside attaches to a browser you started with a debugging port.
- **Network tab (Logside Pro)**: requests made by your Node.js code and your pages, with method, status, timing, headers and bodies, and the line that made each one. Failed requests are marked on their lines. Copy a request as cURL or fetch, or save it as an HTTP Client file.

## Privacy

- Everything Logside captures stays on your computer. No account, no telemetry.
- Authorization headers, cookies, API keys, tokens and passwords are masked by default.
- It reads pages on localhost, the address you opened from Logside and hosts you list in the settings, nothing else.
- A process started with `NODE_ENV=production` is left alone. Add `LOGSIDE_DISABLE=1` to keep Logside out of one run.

## Requirements

IntelliJ IDEA Ultimate or WebStorm **2026.1 or newer**. Tested on macOS; Windows and Linux are not tested yet.

## Install

1. In your IDE open **Settings | Plugins | Marketplace**, search for **Logside**, click **Install** and restart the IDE.
2. Start your app as usual: `npm run dev` or `node index.js` in the IDE's terminal, or a Node.js or npm run configuration.
3. Read the values in the editor. For a browser page, click **Open in Logside Browser**.

## Price

Free: values next to the code, errors, the hover and the Console tab, with no time limit. **Logside Pro** adds the Network tab for $2.90 a month for individuals or $5.90 for organisations, with a 7-day trial, on [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/36650-logside).

## Support

Open an [issue](../../issues) for bugs and feature requests, or write to contact@lingway.io.

Logside is an independent plugin by Lingway, not made by JetBrains. IntelliJ IDEA and WebStorm are trademarks of JetBrains s.r.o.
