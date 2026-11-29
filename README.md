# FlagDesk — a feature-flagged AI support agent

**Toggle Wars submission (WeMakeDevs × Flagsmith) — Track 2: AI Agents and Feature Flags.**

FlagDesk is a small but real customer-support agent console. Everything the agent is
allowed to do — which tools it can call, which model route it uses, its greeting
variant, and whether the service is up at all — is controlled live by Flagsmith
feature flags, with no redeploy.

## Live demo

Open `index.html` in any browser, or serve the folder statically:

```bash
npx serve .        # or: python3 -m http.server
```

No build step. The only dependency is the Flagsmith JavaScript SDK, loaded from the
jsDelivr CDN.

## What it does

- Chat UI with a support agent that tracks orders and processes refund requests.
- Built-in **scripted agent** so anyone can run it with zero keys (demo orders:
  1001, 1002, 1003).
- Optional **live LLM mode**: paste any OpenAI-compatible base URL + API key in the
  settings card (stored only in your browser's localStorage). The model used for the
  call comes from the `model_route` flag, so the model can be swapped from the
  Flagsmith dashboard without touching code.

## How Flagsmith is used

| Flag | Type | What it controls |
| --- | --- | --- |
| `maintenance_mode` | boolean | Kill switch: shows a maintenance overlay and disables the composer |
| `tool_order_lookup` | boolean | Shows/hides the order-tracking tool and gates it inside the agent logic and the LLM tool list |
| `tool_refund` | boolean | Shows/hides the refund tool; the agent honestly refuses refunds while it is off |
| `new_greeting` | boolean | A/B greeting variant (A: formal, B: experimental), switched live |
| `model_route` | string (remote config) | Which model/route the live LLM mode calls |

- **Flagsmith Cloud** hosts the project (`Toggle Wars Agent Console`, org `Dan Lab`).
- The web SDK connects with the client-side environment key (safe for browsers) and
  `startListening(3000)` polls for updates: flipping a flag in the dashboard changes
  the running app within ~3 seconds, shown in the "Live flags" panel.
- `enableAnalytics` is on, so flag evaluations are counted in Flagsmith analytics.
- Flags gate behavior in two independent places (the UI and the agent's decision
  logic/LLM tool list), so a disabled tool is genuinely unavailable, not just hidden.

## Demo video

See the submission form for the demo video link. It shows: the agent working, a flag
flip in the Flagsmith dashboard, and the app reacting live (maintenance kill switch,
refund tool appearing, greeting variant swap).

## Files

- `index.html` — the whole app (markup, styles, logic).

## Notes

- The scripted agent and mock order data are intentionally simple: the point of this
  project is the Flagsmith wiring, not the NLP.
- Live LLM mode never ships a key in the repo; bring your own.
