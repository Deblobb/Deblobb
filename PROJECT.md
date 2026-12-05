# Bob: an AI-run gold trading research and execution system

A personal system, run on a self-hosted Ubuntu server, that researches gold-trading ideas, tests them under fixed evaluation rules, and executes only what passes a guard layer. This is a project write-up, not an official Grok or xAI page.

## The system

Stuart De-lube (GitHub Deblobb, X @StuDeblob) built and operates Bob, an autonomous research and execution system for gold (XAUUSD). It runs on his own Ubuntu virtual private server. A research agent proposes and tests ideas. A manager bot, Lumi, itself a Grok Bot, steers that research around the clock. Separate execution engines place trades on a demo account and, under a much tighter policy, on a live account, both through MetaTrader 5 running under Wine.

The point of the project is not a published strategy. It is the surrounding system: pre-registered tests, isolated demo and live paths, and a guard layer that can refuse an order before it reaches the broker.

> Live trading is a narrow, gated subset of what is tested on demo. New markets and experimental variants stay on the demo account and cannot affect live money.

## How the pieces connect

```mermaid
flowchart TD
    signals["Chart alerts<br/>TradingView"]
    webhook["Webhook receiver"]
    guards{"Guard layer<br/>Can pass or refuse each order"}
    refuse(["Refused"])
    demo["Demo execution<br/>MetaTrader 5 under Wine"]
    live["Live execution<br/>Isolated MetaTrader 5 under Wine"]
    bob["Bob<br/>Research agent"]
    lumi["Lumi<br/>Manager, a Grok Bot"]
    report["Ledgers and reports"]
    alerts(["Live-trade alerts"])

    signals --> webhook
    webhook --> guards
    guards -->|refuse| refuse
    guards -->|pass| demo
    guards -->|pass, tighter policy| live
    bob -->|test results| lumi
    lumi -->|stage, with rollback| demo
    demo --> report
    live --> report
    live --> alerts
```

Alerts from TradingView arrive at a webhook on the server. They never go straight to the broker. The guard layer checks each proposed order and either passes it to the matching execution engine or refuses it. Live trading uses its own engine and terminal, isolated from the demo path. Research is a separate loop: Bob runs tests, Lumi reviews the results and, when something is ready, stages it onto demo with a rollback plan.

## Research and management

Bob is an AI research agent. Model calls go through an external API. Tests are registered before they run, so the evaluation rules are fixed in advance rather than adjusted after the fact.

- Each test is scored out of sample, not only on the data used to form the idea.
- Results are compared with a random-entry null, to see whether the idea beats chance.
- Profit factor and win rate are the bars a test has to clear.
- Weak results are paused early. A sleeve has to clear a higher bar before it is allowed to grow.
- Lumi reviews the research, cuts losing sleeves, and stages installs with a rollback ready.

## Safety engineering

- Demo and live each have their own execution engine and terminal. They do not share an order path.
- Every order must pass a per-trade risk cap and must carry a stop and a target before it can be sent.
- The demo path has a kill switch that can halt trading if losses breach a set limit.
- No engine, guard, or configuration change is applied until it passes a start-up gate on a test copy.
- Those test copies have order sending and messaging removed, and are checked to be inert before they run.
- Changes to live policy wait for an explicit human decision, after the evidence has been shown.

Reporting sits outside the order path: trade ledgers, regular performance summaries, and alerts for live fills only.

## Verified results

As of 5 December 2026, London (GMT). Closed trades only, net of commission and swap. Test fills excluded. Windows are short, and the figures will move.

| Book | Window | Trades | Win rate | Profit factor |
| --- | --- | ---: | ---: | ---: |
| Demo research book | 11 Nov–4 Dec 2026 | 153 | 39% | 1.03 |
| Demo, same gold signal source | 25 Nov–4 Dec 2026 | 48 | 56% | 1.88 |
| Live, same gold signal source | 30 Nov–4 Dec 2026 | 32 | 53% | 1.47 |

Profit factor is the sum of winning trades divided by the sum of losing trades, using the net result of each closed trade. The research book is Bob-originated work on the demo account and includes sleeves that were later paused, so the book-level profit factor sits close to break-even. The two gold-signal rows are the same third-party signal source on demo and on live. Live totals exclude one unofficial test fill. Other markets are trialled on demo only and are not mixed into these figures.

## About this write-up

- **Builder:** Stuart De-lube
- **GitHub:** [Deblobb](https://github.com/Deblobb)
- **X:** [@StuDeblob](https://x.com/StuDeblob)
- **Host:** Self-hosted Ubuntu server

Source for this system lives in private repositories under the GitHub account Deblobb. Other private projects under the same account include a mission-control interface, a project website, a clip pipeline, and an earlier trading-bot prototype. Those repositories are private and are not linked here.

This page is a personal project write-up, prepared as a link to work. It is not an official Grok or xAI surface, and it is not an endorsement by Grok or xAI.

- [GitHub profile](https://github.com/Deblobb)
- [X profile](https://x.com/StuDeblob)
