> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

<p align="center">
  <img src="docs/images/icon.svg" alt="TradingAgents icon: a bull's head facing right" width="96">
</p>

<h1 align="center">TradingAgents for DeepSeek Harness</h1>

<p align="center"><b>简体中文</b> | <a href="README.en.md">English</a></p>

**An A-share research desk that lives inside DeepSeek Harness.** Name a stock, and a team of agents reads the material, debates bull versus bear, and cross-checks independently — then hands you a report where every point has a source. It won't tell you to buy or sell; the call is yours.

[![CI](https://github.com/KylinMountain/tradingagents-dsh/actions/workflows/ci.yml/badge.svg)](https://github.com/KylinMountain/tradingagents-dsh/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/tradingagents-dsh)](https://www.npmjs.com/package/tradingagents-dsh)

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/study-report.png">
  <img src="docs/images/demo.gif" alt="Typing 'analyze Kweichow Moutai, looking at short-term and long-term separately' — sources and charts appear one at a time, the team works through its stages, and a report splitting short-term from medium/long-term comes out at the end." width="860">
</picture>

*A real research session, cut from about 13 minutes down to 26 seconds. Demo only — it isn't a view on this stock.*

## Installation

Requires DeepSeek Harness 0.3 and a model that's already working.

Desktop app: in the sidebar, "Plugins" → "Add plugin" → enter `tradingagents-dsh` → "Install" → "Enable now".

Or quit the desktop app and use a terminal (for DSH Web, use `--profile web`):

```sh
dsh plugin --profile desktop add tradingagents-dsh
```

Then open **TradingAgents** in the sidebar and type "analyze CATL". No configuration needed. To update, remove the plugin and add it again — your existing research is kept.

## What it does

- **Research**: ask in plain language, and keep asking follow-ups. Short-term and medium/long-term are written up separately, with the arguments for and against both laid out.
- **Everything traces to a source**: click any piece of evidence to see the original material; numbers in the report are checked automatically and mismatches get flagged.
- **Watchlist**: lists the new earnings reports, announcements and news since your last research session.
- **Sectors**: the day's sector moves and fund-flow rankings — click through to see the constituent stocks.
- **Daily briefing**: market headlines four times a day, facts only.

<table align="center">
  <tr>
    <td><a href="docs/images/study-stream.png"><img src="docs/images/study-stream.png" alt="Daily candlestick and valuation charts beside the analyst's commentary." width="380"></a></td>
    <td><a href="docs/images/study-report.png"><img src="docs/images/study-report.png" alt="Report: facts and sources, with the arguments for and against listed side by side below." width="380"></a></td>
  </tr>
  <tr>
    <td><a href="docs/images/boards.png"><img src="docs/images/boards.png" alt="Sectors page: sorted by constituent stock performance." width="380"></a></td>
    <td><a href="docs/images/briefing.png"><img src="docs/images/briefing.png" alt="Daily briefing page: overnight headlines." width="380"></a></td>
  </tr>
</table>

## How a research run works

Analysts read the material, a bull researcher and a bear researcher start writing at the same time, the research director pulls it together, and a reviewer checks it over before the report goes out. It uses the model you've set up in DSH, and by default one research run makes five model calls.

<p align="center">
  <img src="docs/images/how-it-works.png" alt="Flow diagram: the panel sends the question to the plugin, the plugin fetches material from TradingAgents Cloud, calls your model with the research team, and writes the checked result to the research record." width="860">
</p>

## Data and privacy

- Market data and research material come from **TradingAgents Cloud**, with a free daily quota and no login needed. Paid plans aren't available yet.
- Research and reports are stored on your own computer. Your questions go only to the model you've set up; the data service receives just the ticker, the date and a random device ID — plus your email and plan key once you're signed in.

## More

[Setup guide](docs/setup.md) · [Research roles](docs/research-roles.md) · [Architecture](docs/architecture) · [Release process](docs/releasing.md) (all in English)

For research reference only. Not investment advice, and it won't place orders for you.

Based on [TradingAgents-AShare](https://github.com/KylinMountain/TradingAgents-AShare/tree/b212fc12d66a72fbbc3a51ee0ae6b6a42ead8345). Free for noncommercial use ([PolyForm Noncommercial 1.0.0](LICENSE)); for commercial use, [open an issue](https://github.com/KylinMountain/tradingagents-dsh/issues) to get in touch. Third-party notices are in [PROVENANCE.md](PROVENANCE.md).

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
