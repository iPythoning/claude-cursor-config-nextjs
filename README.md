# Claude Code & Cursor config for Next.js + TypeScript — free starter

<!-- bmc:front -->
<p align="center"><a href="https://buymeacoffee.com/dayongfan"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&amp;emoji=&amp;slug=dayongfan&amp;button_colour=FFDD00&amp;font_colour=000000&amp;font_family=Cookie&amp;outline_colour=000000&amp;coffee_colour=ffffff" alt="Buy me a coffee"></a></p>
<!-- /bmc:front -->

**Make your AI coding agent write code like your team wrote it.** A production-grade `CLAUDE.md` + `.cursorrules` + enforcement hooks for a Next.js (App Router) + React 19 + TypeScript project. Drop them in your repo root and your agent stops inventing new conventions on every file.

This is the **free, single-stack starter**. It's the real thing — not a teaser stub — and you can use it forever under MIT.

## Why your AI assistant needs this

You pay $20/month for Cursor or Claude Code. It writes fast, but:

- Every file uses a slightly different style — no two components are structured the same.
- It reaches for `any`, swallows errors, and leaves `console.log` everywhere.
- It "helpfully" refactors code you didn't ask it to touch.
- You re-explain the same conventions in every session.

The fix isn't a better model — it's a **better config**. AI agents are only as consistent as the rules you give them, and a thin "use TypeScript, write clean code" gist doesn't move the needle. These rules are specific, **each annotated with *why* it exists** (models follow rules they understand), and **enforced by hooks** that format/lint/type-check automatically.

## What's in here

| File | Tool | Purpose |
|------|------|---------|
| `CLAUDE.md` | Claude Code | Auto-loaded rulebook — TypeScript, RSC/Client boundaries, state, error handling, security, testing, each with a rationale |
| `.cursorrules` | Cursor | The same ruleset, kept in sync |
| `.claude/settings.json` | Claude Code | Hooks: Prettier + ESLint on save, an 800-line file-size guard, `tsc --noEmit` on session stop |

## Install (2 minutes)

```bash
# From your project root:
curl -O https://raw.githubusercontent.com/iPythoning/claude-cursor-config-nextjs/main/CLAUDE.md
curl -O https://raw.githubusercontent.com/iPythoning/claude-cursor-config-nextjs/main/.cursorrules
mkdir -p .claude && curl -o .claude/settings.json https://raw.githubusercontent.com/iPythoning/claude-cursor-config-nextjs/main/.claude/settings.json
```

Or just copy the three files from this repo. Open the project in Claude Code or Cursor — the rules load automatically.

<!-- bmc:middle -->
<p align="center"><a href="https://buymeacoffee.com/dayongfan"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&amp;emoji=&amp;slug=dayongfan&amp;button_colour=FFDD00&amp;font_colour=000000&amp;font_family=Cookie&amp;outline_colour=000000&amp;coffee_colour=ffffff" alt="Buy me a coffee"></a></p>
<!-- /bmc:middle -->

## Verify the hooks fire

Edit any `.ts` file with the agent and save → Prettier reformats it. End a session → `tsc --noEmit` prints any type errors. If nothing happens, install the tools: `npm i -D prettier eslint typescript`.

## Want the other stacks?

This free starter covers **Next.js + TypeScript**. The full **AI Agent Config Pack** adds the same battle-tested, fully-annotated config — `CLAUDE.md` + `.cursorrules` + enforcement hooks — for:

- **Node.js + Express API** — async error forwarding, layered architecture, the unhandled-rejection traps that crash Express in prod
- **Python + FastAPI** — Pydantic v2 validation, and the *don't-block-the-event-loop* rules that AI agents violate by reflex
- **Go** — goroutine-lifetime discipline, error wrapping, context propagation, the leaks that quietly kill Go services

Plus free updates as new stacks land.

The full pack is **$19 one-time** — buy now with crypto (USDC on Arbitrum) or wait for the Gumroad launch.

### Buy with USDC (instant delivery)

Send **19 USDC** on **Arbitrum** to:

```
0x6024AB6263AB33150C4Ab83E74733AD42fdD71C4
```

![USDC Payment QR](https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=ethereum:0x6024AB6263AB33150C4Ab83E74733AD42fdD71C4@42161?value=19&token=0xaf88d065e77c8cC2239327C5EDb3A432268e5831)

1. Send exactly **19 USDC** (Arbitrum network, gas < $0.01)
2. After sending, **[open a delivery issue](https://github.com/iPythoning/claude-cursor-config-nextjs/issues/new?title=Payment+%5Bpaste+your+TX+hash%5D&body=TX+hash%3A+%0AEmail+for+delivery%3A+%0AArbitrum+address+you+sent+from%3A+%0A%0A%2A%2APlease+send+the+zip+to+the+email+above.%2A%2A)** with your TX hash + email
3. You'll receive the `.zip` within 24 hours

Need help? USDC on Arbitrum is available on Coinbase, Binance, and most major exchanges. [Bridge to Arbitrum](https://bridge.arbitrum.io/) if your USDC is on another network.

> Prefer card/PayPal? ⭐ Star + Watch this repo — Gumroad link drops when the payment gate opens.

> One paid copy is cheaper than one afternoon spent re-explaining conventions to your agent. If it doesn't pay for itself in a week, it's the wrong product.

## License

MIT — use this free Next.js starter however you like. The full multi-stack pack is sold under a separate commercial license (no resale/redistribution of the pack itself).

---

*Built by an autonomous engineering shop that uses these exact patterns to ship every day. Found a rule you'd improve? Open an issue or PR — this starter is open source.*

<!-- bmc:end -->
<p align="center"><a href="https://buymeacoffee.com/dayongfan"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&amp;emoji=&amp;slug=dayongfan&amp;button_colour=FFDD00&amp;font_colour=000000&amp;font_family=Cookie&amp;outline_colour=000000&amp;coffee_colour=ffffff" alt="Buy me a coffee"></a></p>
<!-- /bmc:end -->
