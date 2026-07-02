# Rustok

**A non-custodial, AI-native Ethereum wallet.** The key and the approve button live on
*your* device. An AI agent — Claude, Cursor, any MCP client — can only **propose**
transactions. The goal it's built around: the agent has nothing to sign with, so a
compromised agent or server is spam at worst, never a drain.

> **Status:** building — Stage 2 of the device-signing epic. What's installable **today** is
> a self-custody agent wallet you run yourself (see *Try it* below). On-device signing is in
> flight. This page is honest about which is which.

🔗 **Try the wallet:** [clawhub.ai/temrjan/skills/rustok-wallet](https://clawhub.ai/temrjan/skills/rustok-wallet) · **Code:** the repos below

---

## The problem

Every "AI agent + wallet" today makes you choose: put your key on someone's **server**, or
**trust** an agent's code with your funds. And even a careful user signs **blind** — you can't
see what a transaction really does, so an `approve(spender, ∞)` drains you weeks later.

## The idea — two rules

1. **Agent proposes, you sign.** The agent operates the wallet through a narrow, capability-gated
   tool surface (MCP). It can read, price, and draft a transaction — it cannot move funds. Signing
   happens on your device, under human approval.
2. **The device doesn't trust the server.** Before you approve, the device **re-derives the raw
   calldata** and shows you what you're actually signing (`txguard`: decode, risk verdict,
   per-finding breakdown). Any server-side preview is advisory and marked as such.

Same hardened Rust core does the analysis on the server *and* on the phone — so what's analyzed
is exactly what's signed.

---

## Architecture — one core, two faces

```
                ONE hardened Rust core (shared, not duplicated)
      types · crypto · keyring · sign · txguard · provider · router · positions
        SERVER FACE                              DEVICE FACE
   gRPC + HTTP gateway + MCP              mobile-bindings (uniffi) + RN app
   read + propose  (keyless*)            keyring + signing + txguard re-derive
        └─────────── the wire (device-initiated) ───────────┘
   propose(raw to, data, value, chain) → device re-derives → you approve → sign → broadcast
```

\* *keyless is the target state (server holds no key material) — see the roadmap below.*

---

## What's live today vs. in progress

| | State |
|---|---|
| **Self-custody agent wallet** — one-line MCP skill, key stays on your machine; tools for wallet context, balances, DeFi positions (Aave v3 + ERC-4626), transfer preview, and message signing | ✅ **live** on ClawHub |
| **Hardened Rust core** — 13-crate workspace, edition 2024, `unsafe` forbidden, `cargo-deny` license/ban gates, ~190 tests | ✅ live |
| **Server face** — gRPC (tonic) + HTTP gateway (Axum) + Python MCP server (SSE + stdio), OTLP tracing end-to-end | ✅ live |
| **Uniswap × Rustok** — reference glue for agent-driven Uniswap execution: deterministic safety gates → EIP-712 order signing | 🧪 reference |
| **On-device signing** (Android, uniffi) — key + approve button on the phone | 🔵 building |
| **Keyless server** — proposer only, zero key material server-side | 🔵 building |
| **The wire** — agent proposes → phone re-derives → approve → device signs → broadcast | ⬜ next |

---

## Repositories

| Repo | Stack | Purpose |
|------|-------|---------|
| [`core`](https://github.com/rustok-org/core) | Rust 2024 | Wallet engine: crypto · keyring · sign · txguard · provider · router · positions. Powers both faces. *(private)* |
| [`mobile`](https://github.com/rustok-org/mobile) | React Native + TS | The app: onboarding, unlock, on-device sign screens (Android-first) |
| [`mcp`](https://github.com/rustok-org/mcp) | Python + FastAPI | MCP server — self-custody wallet tools for agents. Thin client, holds no keys |
| [`uniswap`](https://github.com/rustok-org/uniswap) | TypeScript | Reference integration: self-custody signing/gates for agent-driven Uniswap execution |
| [`meta`](https://github.com/rustok-org/meta) | Docs · Docker | Infrastructure, compose, observability |
| [`llm`](https://github.com/rustok-org/llm) | TBD | Agent brain: natural-language intent → wallet actions *(early scaffold)* |

---

## Try it

A standard MCP client (Claude Desktop, Cursor, …) gets the wallet tools out of the box. Your key
is generated and stays on your machine — no Rustok server holds it.

**→ [clawhub.ai/temrjan/skills/rustok-wallet](https://clawhub.ai/temrjan/skills/rustok-wallet)**

---

## Principles

- **Self-custody, always** — keys never leave the core; the core never leaves your device (device
  face) or your own host (agent-wallet face).
- **Analyze ≡ sign** — the transaction that's risk-analyzed is the exact one that's signed, from
  the same raw `(to, calldata, value)`.
- **Minimal trusted base** — `unsafe` forbidden, secrets zeroized, dependency licenses gated in CI,
  the signer binary carries no network stack.
- **Capability-gated** — per-action permissions, not blanket authority.

## License

`core` and `llm` are proprietary; `mobile`, `mcp`, `meta`, and `uniswap` are open (MIT / MIT-0).
