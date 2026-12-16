# Joel · software engineering & quantitative research

I build software in **Rust, Python and TypeScript**. My two current projects ask a similar question: when new information arrives, which decisions should change and which should stay fixed?

| [Builder OS Core](https://github.com/joelrietzle/builder-os-core) | [Quant Lab](https://github.com/joelrietzle/quant-lab) |
| --- | --- |
| [![Room finishes and delivery schedule](https://raw.githubusercontent.com/joelrietzle/builder-os-core/main/docs/planner.png)](https://github.com/joelrietzle/builder-os-core#try-the-interactive-planner) | [![Disclosure replay with revision bounds and journal](https://raw.githubusercontent.com/joelrietzle/quant-lab/main/docs/replay.png)](https://github.com/joelrietzle/quant-lab#replay-a-minute-of-disclosures) |
| **Rust · JavaScript** · Explore 40 combinations of room size, finish and delivery conditions. | **Python · Rust · SQLite** · Replay a minute of fictional disclosures at four different cutoffs. |
| [Run the planner](https://github.com/joelrietzle/builder-os-core#try-the-interactive-planner) · [Test runs](https://github.com/joelrietzle/builder-os-core/actions) | [Run the replay](https://github.com/joelrietzle/quant-lab#replay-a-minute-of-disclosures) · [Test runs](https://github.com/joelrietzle/quant-lab/actions) |

Both projects include a standalone browser demo generated locally from synthetic data. Neither needs an account, hosted service or API key.

## Two decisions behind the demos

**Builder OS · What should the customer pay?** A room grows from 20 to 24 m² after a customer accepts a quote and ten packs of flooring are ordered. The new plan needs twelve packs. The purchase list should say **two**, and the accepted price should stay the same until the customer approves a revision. The public engine separates the [revision ledger](https://github.com/joelrietzle/builder-os-core/blob/main/src/ledger.rs) from the [workday scheduler](https://github.com/joelrietzle/builder-os-core/blob/main/src/planning/schedule.rs). The wider prototype uses Rust, React and PostgreSQL.

**Quant Lab · What was knowable at the time?** In the demo, an amendment arrives at +51 seconds. The new view flags the original filing, but replaying +36 seconds still shows what was known then. The [SQLite journal](https://github.com/joelrietzle/quant-lab/blob/main/journal.py) preserves receipt order; [the replay](https://github.com/joelrietzle/quant-lab/blob/main/research.py) recalculates the view at each cutoff.

## How I review AI-assisted code

I use coding assistants in the terminal and review changes with Git, reproducible examples and regression tests. I look for a case where two plausible implementations give different answers.

In Builder OS, applying a future price increase to every pack looks correct until some packs are already bought. [This test](https://github.com/joelrietzle/builder-os-core/blob/main/tests/reference.rs#L455) checks that doubling future prices adds zero cost when everything is committed. In Quant Lab, [125 seeded comparisons](https://github.com/joelrietzle/quant-lab/blob/main/test_engines.py) check the Rust calculations against explicit enumeration of the endpoints in Python.
