# Qurus — Final Product Requirements Document

Peter Chemelil — ESTM 60244 Generative AI + Algorithmic Systems — Final Project

## The user and the problem

Qurus is for people who need one small thing from an app, once.

Today, doing one small thing means installing an app, creating an account, and often paying a monthly subscription that keeps billing after the one thing is done. In Kenya, where I am from, there is already a different pattern: USSD. You dial a short code, a text menu appears, you pick an option, and you are done. No app, no internet, and it works on any phone. People use it every day for mobile money and airtime.

The problem Qurus attacks: app sprawl and subscription fatigue for one-time tasks, and a second, related problem — AI agents burn a lot of tokens clicking through visual app interfaces that were designed for human eyes, not for agents.

## The central experience

You say what you want in plain language, for example "add Frieren to my watchlist." An AI agent then drives a USSD-style text menu for you, dialing the service code and replying with menu numbers until the task is done, and shows you the result.

The submitted prototype is a comparison demo. It runs the same task through two routes side by side on two phone screens:

- **Text / USSD-style route (left phone):** the agent dials the fictional code `*123#`, reads the text menu, and replies with one number at a time.
- **Visual / web route (right phone):** the agent taps through a normal app-style screen.

Both routes show counters for input tokens, output tokens, model calls, and credits, so a viewer can compare what each route "costs." The business idea behind the product is "delayed one-time use": pay a small one-time fee on the phone bill you already have, instead of a new app and a new subscription. That billing layer is an idea, not built.

## Feature status

| Feature | Status |
|---|---|
| Six fixed demo scenarios (add to watchlist, continue watching, cancel renewal, view watchlist, plus two refusals) | Functional, as scripted simulation |
| Refusal of a premium-plan purchase and of account deletion, with no state change | Functional, as scripted simulation |
| Autoplay and click-through playback, per-scenario reset | Functional in the browser |
| Automated scenario test runner (`scripts/test-scenarios.ts`), 6/6 passing | Functional |
| Live AI model calls | Not present. The Gemini API connection failed during the checkpoint build and was removed |
| Token, model-call, and credit counters | Simulated — fixed demo numbers, not measured |
| USSD carrier connection, real accounts, payments, subscriptions | Not present — no carrier, account, payment, or streaming service is connected |
| Free-typed user tasks | Planned — the demo only runs the six fixed prompts |
| Carrier-billing one-time fee | Planned — concept only |

## The AI role

- **Task:** map a plain-language request onto the steps of a text menu interface (dial, read options, reply with numbers), and decide when to refuse.
- **Inputs:** a short natural-language request and the menu text on screen.
- **Outputs:** the next menu action, and a final plain-language result or refusal for the user.
- **Place in the flow:** the agent sits between the user and the menu. The user states the goal once; the agent does the navigation.
- **Intended value:** no app to install, no menu to learn, and (as a hypothesis) far fewer tokens than driving a visual interface.
- **User control:** the user picks the scenario and playback mode, watches every step the agent takes, and the agent refuses actions that spend money or destroy data.

**Why AI instead of rules, search, or templates:** menus differ across services and the user's request arrives in free language. A template can replay one known menu; it cannot handle "cancel my renewal" versus "what is on my list" against menus it has not seen. A model that reads menu text and reasons about the goal is what makes the idea general. That is also exactly the part that is not built yet — in the demo, this reasoning is pre-written.

## Implementation overview

The demo is a React app in a small monorepo (`artifacts/qurus/`). The screen shows two phone frames. One data file (`src/demo-data.ts`) holds the six scripted scenarios: every menu, every agent reply, every counter value. The UI plays a scenario back step by step, in autoplay or click-through mode. An Express service exists but only exposes a health check. There are no API keys, no database, and no external calls. An automated test runner walks both routes of every scenario with `node:assert` and checks the final replies, the refusal behavior, the fixed counter values, and that no state leaks between scenarios.

Live demo: https://qurus-library-agent-demo.replit.app/

## Evidence and decisions

1. **The one real model test contradicted the pitch.** During the checkpoint build, an early version ran on the real Gemini API with a free key. In that test the USSD route used *more* tokens than the visual route, not fewer. That single result is why every credit claim in the project is labeled a hypothesis, not a measured result, and why the README leads with an honest-status section.
2. **The Gemini integration failed and I cut it.** The live connection stopped working shortly before the checkpoint deadline. Rather than ship something flaky, I removed it and rebuilt on scripted data, with an on-page note saying so. The simulation is eligible for full credit under the assignment, and honesty about it matters more than a broken live call.
3. **Peer and TA feedback changed the revision.** Checkpoint peers asked for click-through interactivity and a real model call. The TA took points off for undocumented tests and a weak README. The revision added the click-through mode, per-scenario reset labels, the automated test runner with its output, and a README that documents exactly what is real and what is fixed. Test evidence: the October 30 manual pass of all six prompts (table in the README) and the November 21 automated run, 6/6 passing including both refusals (output in the README).

**What the evidence supports:** the two-route comparison is understandable to viewers, the refusal behavior is consistent, and the scripted system is internally consistent and testable.

**What remains uncertain:** whether a live model on a USSD-style route actually costs fewer tokens than on a visual route. The only real measurement so far says the opposite, and one test is not enough either way. This is the claim a real version would have to test first.

## Limitations and next priorities

- The demo accepts only the six fixed prompts; it does not understand free-typed tasks.
- All numbers on screen are fixed illustrations, not measurements.
- Nothing touches a real carrier, account, or payment.

If I continued: first, one live model call on one scenario so the token comparison is measured rather than asserted. Second, a real USSD sandbox (for example a gateway like Africa's Talking) to test whether the menu route holds up outside a browser. Third, a real user test of the refusal and confirmation moments, since those are where trust is won or lost.

## AI-use disclosure

This project was built with AI assistance: Replit's AI tools and ChatGPT for the app and test code, and Instinct for testing, documentation, and the final write-ups. The narrated demo video uses a synthetic voiceover. All content was directed and reviewed by me, and the limitations described above are stated as I understand them.
