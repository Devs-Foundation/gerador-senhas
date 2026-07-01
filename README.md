# Gerador de Senhas — Dev's Foundation

A **secure, single-file password generator** that runs 100% in your browser.
Works **offline** (just open the file) and **online** (host it anywhere). No server, no tracking.

**Live:** https://devs-foundation.github.io/gerador-senhas/

## Features

- 🔒 **Cryptographically secure randomness** — uses `crypto.getRandomValues`, never `Math.random`
- No modulo bias (rejection sampling)
- Length **8–64**; choose lowercase / UPPERCASE / digits / symbols
- Option to **avoid ambiguous characters** (`I l 1 O 0`)
- Guarantees at least one of each selected type + secure shuffle (Fisher–Yates)
- **Strength meter** (entropy in bits)
- One-click copy
- **Zero server, zero tracking** — everything runs on your device

## Use it offline

Download **`index.html`** and open it in any browser. That's it — no install, no internet needed.

## Use it online

It's a single static file — drop it on any host (GitHub Pages, Netlify, your own server) and it just works.

## License

**Public Domain** ([The Unlicense](LICENSE)) — free to use, adapt, and build upon.

---

Built by the **Dev's Foundation** team · https://devs.foundation
