# Joel · software engineering and AI evaluation

I build software in **Rust, TypeScript and Python**. I use AI coding assistants in the terminal and work with Git, regression tests and small, reproducible examples to check what the proposed code actually does.

## Current project → [Builder OS Core](https://github.com/joelrietzle/builder-os-core)

A customer accepts a quote for a 20 m² room. Ten packs of flooring are ordered. Then the room changes to 24 m². **What should we buy, what can we charge, and what happens if prices move?**

I’m building a renovation planning prototype with a Rust backend, React and PostgreSQL. The [standalone Rust engine](https://github.com/joelrietzle/builder-os-core) lets you run the hard part without a server or a database. The revised plan needs twelve packs, but only two more need buying. The new proposal is SEK 2,230 higher. The accepted price hasn’t changed.

### A choice I’d make in code review

To simulate rising prices, should the engine increase the cost of **all materials** or only **what’s left to buy**? Both implementations can agree before the first order. After the order, only the second captures exposure to future price changes. [A regression test](https://github.com/joelrietzle/builder-os-core/blob/main/tests/reference.rs#L455) checks the boundary: once everything is committed, doubling future prices adds zero cost.

```sh
git clone https://github.com/joelrietzle/builder-os-core.git
cd builder-os-core
cargo run --quiet --locked -- 2 10  # two extra hours, 10% higher material prices
cargo test --locked
```

[Revision ledger](https://github.com/joelrietzle/builder-os-core/blob/main/src/ledger.rs) · [Cost simulation](https://github.com/joelrietzle/builder-os-core/blob/main/src/insight.rs) · [CI results](https://github.com/joelrietzle/builder-os-core/actions)

The public repository starts at the extraction of the engine and uses synthetic data. Next I want to handle partial deliveries and cancellations without counting stock twice when a delivery event is replayed.

## More work on AI reliability

- **[Evidence and abstention](https://github.com/joelrietzle/evidence-abstention-eval)** · Two model sessions, 50 positive cases and 14 controls. In [case 28](https://github.com/joelrietzle/evidence-abstention-eval/blob/main/cases.jsonl#L28), both sessions withheld a comparison. The input preparation step had removed the figure they needed.
- **[Swedish speech evaluation](https://github.com/joelrietzle/swedish-speech-eval)** · Dropping *inte* (“not”) reverses a statement. I track errors in critical phrases separately from overall word error rate.
- **[Agent routing checks](https://github.com/joelrietzle/agent-routing-checks)** · Offline tests distinguish a parent model’s summary from recorded delegation events and role-specific replies.
- **[alienctl](https://github.com/joelrietzle/alienctl.com)** · Public documentation and [sandbox evidence](https://github.com/joelrietzle/alienctl-proof-sandbox) for controls on AI-produced software changes.
