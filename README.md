# Joel · software engineering & quantitative research

I build software in **Rust, Python and TypeScript**. My two current projects ask a similar question: when new information arrives, which decisions should change and which should stay fixed?

## [Builder OS Core](https://github.com/joelrietzle/builder-os-core) · renovation planning

A room grows from 20 to 24 m² after a customer accepts a quote and ten packs of flooring are ordered. The new plan needs twelve packs. The purchase list should say **two**, and the accepted price should stay the same until the customer approves a revision.

I’m building the broader prototype with Rust, React and PostgreSQL. The public Rust engine runs independently and models revisions, stock allocation and cost exposure using synthetic data.

[Run the terminal demo](https://github.com/joelrietzle/builder-os-core#run-the-case) · [Revision ledger](https://github.com/joelrietzle/builder-os-core/blob/main/src/ledger.rs) · [Tests](https://github.com/joelrietzle/builder-os-core/actions)

## [Quant Lab](https://github.com/joelrietzle/quant-lab) · financial data analysis

A company raises its annual revenue guidance. **Did its outlook for the remaining quarters improve?** A stronger quarter that already happened could explain the entire increase.

I use Rust to calculate the range of possible revisions and Python to check the arithmetic independently. A separate set of tests asks whether an estimate was available before a cutoff, even allowing for clock uncertainty. The public examples run offline on fictional disclosures.

[Run the replay](https://github.com/joelrietzle/quant-lab#run-the-examples) · [Interval engine](https://github.com/joelrietzle/quant-lab/blob/main/src/bin/envelope.rs) · [Python cross-check](https://github.com/joelrietzle/quant-lab/blob/main/oracle.py) · [Tests](https://github.com/joelrietzle/quant-lab/actions)

## How I review AI-assisted code

I use coding assistants in the terminal and review changes with Git, reproducible examples and regression tests. I look for a case where two plausible implementations give different answers.

In Builder OS, applying a future price increase to every pack looks correct until some packs are already bought. [This test](https://github.com/joelrietzle/builder-os-core/blob/main/tests/reference.rs#L455) checks that doubling future prices adds zero cost when everything is committed. In Quant Lab, [125 seeded comparisons](https://github.com/joelrietzle/quant-lab/blob/main/test_engines.py) check the Rust calculations against explicit enumeration of the endpoints.
