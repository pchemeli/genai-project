# Qurus — Implementation and Ethics Write-Up

Peter Chemelil — ESTM 60244 Generative AI + Algorithmic Systems — Final Project

## Product judgment

I chose this problem because it is personal. In Kenya, USSD is how people get things done on a phone: dial a short code, pick from a text menu, done. No app, no account, no internet. When I came to the US, the pattern was the opposite — every small task wanted an install, an account, and a subscription. Qurus starts from a simple question: why should one small task cost an app and a monthly bill?

I gave the AI the role of navigator rather than the role of the interface itself. The interface already exists — the text menu — and it is cheap and universal. What it lacks is convenience: menus are tedious. So the agent's job is to take one plain-language sentence and press the menus for you. I prioritized that single loop over everything else: one task, two routes, visible cost counters, and clear refusals.

My understanding changed twice during the project. First, I started out wanting to *prove* that a USSD route saves AI credits. The one real test I ran (on the live Gemini API, before it broke) showed the USSD route using more tokens, not fewer. I had to downgrade my favorite claim from a selling point to a labeled hypothesis, and that is now the first thing the README says. Second, I learned that an honest simulation beats a broken live demo. Cutting the Gemini integration days before the deadline felt like a step backward, but it made every claim in the project checkable.

## Building with AI

AI assistance built most of this project: Replit's AI tools and ChatGPT wrote the app and the test runner, and Instinct ran the tests and wrote much of the documentation. That help was real — the six-scenario demo, the autoplay and click-through modes, and the automated test script all came out of that loop in days, not weeks.

AI also created problems. The Gemini integration it helped me build failed close to the deadline and had to be ripped out. And the checkpoint feedback showed that fast AI-generated work had outrun its own documentation: the TA could not find evidence of testing, because the tests existed only as a manual table, and took points off.

The concrete example where my own judgment mattered most: early in the build, the AI-drafted spec proposed a library-account scenario ("Shelf": renew and reserve books) with a polished visual style. I rejected both. Book renewals made the demo feel like a library tutorial, not a product pitch, so I switched the content to an anime watchlist, and I chose a plain black-and-white stickman look so the screens read as sketches of an idea rather than a finished app. I also overruled the framing that USSD is mainly about feature-phone access; the point of Qurus is "no more apps," with universal phone support as a side benefit. Those calls were about what the product means, and they were mine to make.

## Risks and trade-offs

**Misuse and harmful actions.** An agent that can press menus can also press the wrong ones: buy something, renew something, delete an account. In Qurus's model, the fee rides the user's phone bill, so a mistake is real money taken from someone who may have very little of it. The people most affected are exactly the people the product is meant to serve — users on tight budgets in markets like Kenya's. The demo takes this seriously in a small way: two of the six scenarios are refusals. Asked to buy a premium plan or delete the account, the agent declines and changes nothing, and the automated tests assert that no state changes in those runs.

**Over-reliance and misplaced trust.** A friendly agent that "handles it" invites users to stop watching. If the agent misreads a menu and the user has already tuned out, the failure is silent. This is worse in a text-menu setting where there is no rich screen to glance at. The demo's mitigations are modest but real: every step the agent takes is visible, click-through mode makes the viewer advance each step deliberately, and every scenario resets state so nothing carries over silently. What remains unresolved is the honest part: I have not tested with real users, so I do not actually know whether people watch the steps or trust the agent blindly. A related unresolved issue is error recovery — a real USSD session times out, and I do not yet know how the agent should explain a failed session to a user.

## Safeguards and limits

The safeguard already demonstrated is the refusal behavior: the agent declines purchase and deletion requests and leaves state untouched, verified by the automated tests. User control is the second safeguard: visible steps, click-through playback, and scenario resets. The third safeguard is disclosure — the demo, README, and video all label what is simulated and what the fixed numbers mean, so nobody mistakes the counters for measurements.

The limits are equally clear. The refusals are scripted; they show the *intended* behavior, not a learned safety property of a live model. A live model could misread a menu in ways my fixed scripts never do. And the central efficiency claim — that a text route costs fewer tokens — is untested against the one contradictory measurement I have.

## Two course connections

**Human judgment over algorithmic systems.** A recurring theme of the course is that algorithmic systems need a human control point, not just capability. Qurus is built around that idea: the agent navigates, but the user states the goal, watches each step, and the system refuses the two actions with irreversible consequences. The refusal scenarios are the course's human-in-the-loop argument reduced to two menu choices.

**The hidden costs of AI.** In the class environmental debates (my team argued for requiring AI companies to disclose Scope 3 emissions), the core point was that AI costs are real but invisible until someone measures them. The same discipline applies to my own project: "USSD saves credits" is a cost claim, and cost claims need measurement. The token counters in the demo are deliberately labeled as fixed illustrations, because presenting them as measured would repeat exactly the kind of unexamined claim we argued against in the debate.

## Entrepreneurial learning

The biggest lesson: evidence beats narrative, and the earlier you test your favorite claim, the cheaper the lesson. My favorite claim survived neither contact with a real API nor one data point, and the project got better — more honest, more testable — when I accepted that. I also learned that distribution can be the product: Qurus's whole bet is meeting users on rails they already use (USSD, the phone bill) instead of asking them to adopt new ones.

That applies directly to my ESTEEM capstone, Debriefing. The equivalent discipline there is measuring whether executives actually change a decision based on the weekly read, rather than assuming engagement means value — and meeting them in email, the rail they already live in, instead of asking for a new dashboard habit. In both projects the question is the same: what would I measure to prove this works, and what would I do if the measurement disagreed with me?

## AI-use disclosure

This write-up was drafted with AI assistance (Instinct), from my project's actual history: the failed Gemini integration, the October 30 manual tests, the November 21 automated test run, and the checkpoint feedback from classmates and the TA. The decisions, the rejected suggestions, and the lessons described are mine, and I reviewed the final text for accuracy.
