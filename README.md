# Gift Advisor

A modular AI skill that helps people choose thoughtful, recipient-specific gifts and turn the decision into a purchase-ready shortlist.

## What it does

Gift Advisor guides the user through a lightweight, conversational process:

1. Understand the recipient, relationship, occasion, interests, preferences, and budget.
2. Capture what the recipient already owns and avoid duplicate or unwanted gifts.
3. Generate gift concepts tailored to the person.
4. Research real products from relevant retailers.
5. Compare like-for-like prices, availability, delivery, and seller conditions.
6. Rank options using a transparent recommendation framework.
7. Present a clear recommendation with purchase links and caveats.
8. Write a natural one- or two-line personalized message grounded in details the buyer shared.

The guiding principle is **thoughtfulness before shopping**. The skill should optimize for personal relevance and recipient delight—not simply the lowest price.

## Repository structure

```text
gift-advisor/
├── SKILL.md
├── README.md
├── modules/
│   ├── recipient-profiler.md
│   ├── gift-ideation.md
│   ├── product-research.md
│   ├── price-comparison.md
│   ├── gift-ranking.md
│   └── personalized-message.md
├── knowledge/
│   ├── gift-categories.md
│   ├── retailer-strategy.md
│   └── recommendation-framework.md
├── templates/
│   ├── recipient-profile.md
│   ├── gift-shortlist.md
│   └── price-comparison.md
└── examples/
    └── sample-gift-workflow.md
```

## Getting started

Read [`SKILL.md`](SKILL.md) first. It defines the main workflow, conversation behavior, research rules, and output format.

The six files in [`modules/`](modules/) describe focused capabilities that the main skill orchestrates. The [`knowledge/`](knowledge/) directory contains reusable reference material, while [`templates/`](templates/) provides structured working formats.

## Core modules

| Module | Responsibility |
|---|---|
| Recipient profiler | Build a compact profile from conversational answers |
| Gift ideation | Generate and filter relevant gift concepts |
| Product research | Find actual products and verify product details |
| Price comparison | Compare equivalent offers across retailers |
| Gift ranking | Explain trade-offs and recommend the best fit |
| Personalized message | Write a concise, personal note without inventing memories |

These are modular capabilities within one Gift Advisor skill—not six independent agents. They can be split into specialized agents later if scale or workload warrants it.

## Default recommendation framework

| Criterion | Weight |
|---|---:|
| Personal relevance | 30% |
| Usefulness / experience value | 25% |
| Quality and confidence | 20% |
| Value for money | 15% |
| Distinctiveness | 10% |

Weights can change based on the user's priorities. Scores should never disguise missing evidence.

## Research integrity

- Never invent prices, ratings, availability, delivery estimates, discounts, or retailer links.
- Compare the same model and variant wherever possible.
- Disclose shipping, tax, membership, coupon, and marketplace-seller conditions.
- Check fewer than five stores if fewer than five credible retailers are relevant; never pad results.
- Clearly distinguish confirmed facts from assumptions and unverified details.

## Example prompt

> I need a Christmas gift for my wife. My budget is around $150. She enjoys reading and gardening, but already owns lots of books and gardening tools.

Gift Advisor should ask a useful follow-up, explore ideas that avoid duplicates, research actual products only after narrowing the direction, compare current retailer offers, and prepare a short personal note.

See [`examples/sample-gift-workflow.md`](examples/sample-gift-workflow.md) for an illustrative walkthrough.

## Development roadmap

- [x] Initial modular skill and workflow
- [x] Recipient profiling and progressive questioning
- [x] Gift ideation and shortlist framework
- [x] Product research and price-comparison rules
- [x] Ranking and personalized-message modules
- [ ] Persistent recipient profiles and gift history
- [ ] Live retailer research integrations and validation tests
- [ ] Occasion reminders and last-minute delivery workflows

## Status

Version 1 is an initial skill specification and set of reusable modules. It is not yet a deployed shopping application. Live product research depends on the browsing and retailer capabilities available in the environment where the skill runs.

## License

No license has been selected yet. Add a license before accepting external contributions or reuse under explicit terms.
