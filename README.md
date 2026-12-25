<p><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="branding/hero.png">
  <img src="branding/hero.webp" alt="Obscura. A browser for agents, in Rust." width="100%">
</picture></p>

### A headless browser with its own engine, so your agent can read the web without Chrome.

Obscura loads the page, runs its JavaScript in V8 and does its own layout and painting. Then your agent, your script or your terminal can use the result.

<br>

## Three ways in

**From the terminal.** Open a page and ask it something.

```sh
./obscura fetch https://example.com --eval "document.title"
```

**From Puppeteer or Playwright.** Start the server and connect the code you already have. It covers part of the Chrome DevTools Protocol, so test your own scripts.

```sh
obscura serve --port 9222
```

```js
const browser = await chromium.connectOverCDP({
  endpointURL: 'ws://127.0.0.1:9222',
});
```

**From an AI agent.** `obscura mcp` offers 38 browser tools over MCP.

<br>

## Inside

<picture><source media="(prefers-reduced-motion: reduce)" srcset="branding/flow-still.svg"><img src="branding/flow.svg" alt="Your terminal, Playwright or your AI agent use Obscura, which returns text and data, a screenshot or a PDF." width="100%"></picture>

<br>

## Install

Linux x86_64:

```sh
curl -LO https://github.com/h4ckf0r0day/obscura/releases/latest/download/obscura-x86_64-linux.tar.gz
tar xzf obscura-x86_64-linux.tar.gz
```

Windows, with Scoop:

```powershell
scoop install https://raw.githubusercontent.com/h4ckf0r0day/obscura/main/scoop/obscura.json
```

The [releases page](https://github.com/h4ckf0r0day/obscura/releases) also covers macOS and Linux on ARM.

<br>

## Use it with care

- It ignores `robots.txt` unless you add `--obey-robots`. Add it, and follow each site's terms.
- There is an optional stealth mode that imitates Chrome. Use it only where you have permission.
- Page code runs without the process sandbox a desktop browser has. Run unknown sites inside a container.
- Private and internal network addresses are blocked by default.

<br>

## Licence and credits

[Apache-2.0](LICENSE).

Logan Knox edition, 25 December 2026: new covers, graphics and README, without the original automation files. Based on [h4ckf0r0day/obscura](https://github.com/h4ckf0r0day/obscura) by h4ckf0r0day, who wrote the software.

<br>

<a href="https://github.com/loganknox"><picture><source media="(prefers-reduced-motion: reduce)" srcset="branding/sign-still.svg"><img src="branding/sign.svg" alt="Logan Knox" width="100%"></picture></a>
