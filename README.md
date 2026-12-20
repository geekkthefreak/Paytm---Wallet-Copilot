# Wallet Copilot

**An AI agent that gives people a reason to keep money in their Paytm wallet.**

Built for the Paytm AI Hackathon, Problem 2: *Wallet, use the Paytm wallet to gain market share.*

- **Live demo:** [add your GitHub Pages link here]
- **Demo video:** [add your Google Drive link here]
- **Idea proposal (one page):** `Wallet_Copilot_Idea_Proposal.pdf`
- **Pitch PDF:** `Paytm_Wallet_Copilot_Pitch.pdf`

---

## The problem

UPI made payments instant, but it also made the wallet invisible. Money moves from bank to merchant in one tap, so there is no reason to hold a balance in the wallet. People don't avoid wallets because they dislike them. They avoid them because a wallet gives them nothing UPI doesn't.

## Our idea

Wallet Copilot is an AI assistant inside the wallet that makes keeping money there useful. It does three things:

1. **Predicts.** Learns your spending rhythm (rent, bills, daily spends) and forecasts the next 30 days.
2. **Protects.** Keeps the wallet funded for what's coming, with auto top-ups from the bank before a bill is due, so payments don't fail.
3. **Progresses.** Spots idle money and suggests a next step, such as a liquid fund, a small credit line or micro-insurance, in English or Hindi.

> "Your electricity bill of ₹1,840 is due Friday. I've set the money aside and will pay it automatically. You also have ₹3,000 sitting idle for 40 days. Want to put it in a liquid fund and still access it anytime?"

## What the prototype does

| Screen | What you can try |
|---|---|
| **Home** | Wallet balance, a 30-day forecast with and without Copilot, auto top-up on/off, the next-bill message, and an idle-money nudge with an Invest button |
| **Bills** | Upcoming bills with a simulated Pay now button. Paying updates the balance and the forecast |
| **Copilot** | A chat in English and Hindi with suggested questions about bills, balance, why a recommendation was made, idle money, credit and insurance |
| **Impact** | Projected balance, wallet spend share, failed payments and nudge conversion for a simulated user base |

The language button at the top switches the whole app between English and Hindi.

## What is real and what is simulated

Being upfront about this:

| Part | Status |
|---|---|
| Forecast logic (recurring bills plus daily spend, projected 30 days) | **Working**, runs in the browser |
| Auto top-up rule (top up when the balance would fall below a buffer) | **Working** |
| Idle-money nudge (compares idle balance with the next 14 days of needs) | **Working** rule |
| Bill payments and investing | **Simulated.** No real money moves |
| Chat replies | **Rule-based** keyword matching. No LLM is connected yet |
| User and transaction data | **Synthetic.** One fake user, built to mirror typical Indian spending |
| Impact numbers | **Illustrative targets** from assumptions, not measured results |
| Credit and insurance suggestions | **Concept only** |

## How to run it

It is a single self-contained HTML file with no build step and no dependencies to install.

1. Download or clone this repo.
2. Open `index.html` (or `wallet-copilot.html`) in any modern browser.

It loads two fonts from Google Fonts, so it needs internet for the intended look. Without it, it falls back to system fonts and still works.

To host it free, enable **GitHub Pages** (Settings, Pages, deploy from the main branch).

## Tech

- HTML, CSS and vanilla JavaScript in one file
- Inline SVG for the forecast chart
- Light and dark mode that follow the device setting
- No backend, no database and no API keys

## How the AI would work in the full product

| Layer | Role |
|---|---|
| **Cashflow forecasting** | Time-series model on transaction history to predict upcoming spends and bill amounts. The prototype uses a simple rule-based version of this |
| **Recommendation logic** | Matches user behaviour to the right product (fund, credit, insurance) at the right moment |
| **LLM layer** | Writes every explanation conversationally in the user's language, so the user can ask "why?" and get a clear answer. The prototype's chat is where this plugs in |

## Responsible AI

- Users opt in and can see what data the Copilot uses.
- Every recommendation comes with a plain-language reason.
- Nothing moves without user-set limits and approvals.
- Designed to align with RBI guidelines on wallets, data and digital lending.

## Success metrics

Our proposed 45-day pilot (10,000 opted-in users, half with Copilot and half as control) is judged on one metric:

- **Wallet-holding rate:** the share of users who keep at least ₹500 in the wallet for 30 days. Target: 20% or more, and at least 2x the control group. If it falls below 1.3x control, we drop the idea.

Also tracked:

- Bill-forecast error of 15% or less
- Failed recurring payments down 50%
- Nudge-to-product acceptance of 4% or more

The targets are our assumptions, to be tested in the pilot.

## Roadmap

| Stage | Plan |
|---|---|
| **Now (hackathon)** | Working prototype on synthetic data |
| **Next** | Connect an LLM for the chat, then pilot with a small segment and measure balance held and conversion |
| **Later** | Extend to merchants and gig workers with instant payouts and earnings forecasting |

## Team

**Team Unemployed** (Paytm AI Hackathon, theme: Wallet)

- Prince Singh
- Rushil Pal
- Shubham Mishra

## License

[Add a license, for example MIT, or remove this section]
