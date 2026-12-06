# Quote Room: Livspace quote-to-booking prototype

A clickable prototype for a product assignment: **get more Livspace customers to book after their first quote**, without discounts, cashback or a lower booking amount.

> Concept prototype. Not a Livspace product. Sample data only. No payment is taken.

## The problem

Livspace's first quote is a *tentative* estimate. Booking (10% of the quote, minimum ₹49,000) unlocks site measurement, detailed design and the final quote. A cash refund is possible only within 72 hours. Customers are asked to commit a large, mostly non-refundable sum against a price they're told will change, and many stall.

## The idea

Replace the static quote PDF and payment link with a **living quote page**:

| Feature | What it does | Pattern seen at |
| --- | --- | --- |
| Likely-final range | Gauge showing where the final price will probably land, based on similar homes; flags the items priced at measurement | HomeLane (states ±5–10%), Block Renovation (publishes quote accuracy) |
| Room-by-room tiers + budget line | Essential / Recommended / Premium per room, live total against your budget | HomeLane SpaceCraft live pricing, good-better-best proposals |
| Similar homes | First quote vs final for comparable projects | Block Renovation, Qanvast cost calculator |
| Decide together | Family link, per-room reactions, questions to the designer | Houzz Pro line-item approval |
| Booking, explained | What booking unlocks, 72-hour refund countdown, final quote explained line by line | West Shore Home, Block change-order review |
| Confidence ring | Fills as the customer explores, checks proof, involves family and reads the terms | Gamified progress, a prototype addition |

Each pattern works for a company in the same space. Whether it works for Livspace is tested with an A/B experiment, randomised by designer, with separate arms for each component.

## Run it

It's a single static file with no build step:

```bash
open index.html        # or double-click it
```

It works on phones (one column, bottom tab bar) and laptops (rounded app window, two-column room grid, floating tab bar).

To host it with GitHub Pages: **Settings → Pages → Deploy from branch → `main` / root**. The site will be at `https://amrita839.github.io/Livspace/`.

**Live prototype: https://my-livspaceproject.vercel.app/**

## Flow

1. **Splash:** open my quote
2. **Rooms:** switch finishes, drag the budget slider, watch the range gauge move
3. **Similar:** animated first-vs-final bars for comparable homes
4. **Family:** react per room, ask the designer a question
5. **Book:** read the steps, tick the acknowledgement, book, see confetti and a live 72-hour refund countdown

## AI use

Built with help from Claude (research, drafting, prototype code). Customer interviews were done by the author.

## Slide deck

An interactive, animated version of the submission is in [`deck/`](deck/): swipe or use the arrow keys, flip the cards, switch the toggle, and change the impact scenario. With GitHub Pages on, it's at `https://amrita839.github.io/Livspace/deck/`. The PDF version is in [`docs/`](docs/).
