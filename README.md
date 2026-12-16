# Joel · AI evaluation and reliability

I build evaluations for AI systems in Python and Rust. I’m interested in the cases where a plausible answer is easy to produce and hard to verify.

## When should a model decline to answer?

[**Evidence and abstention · 64 cases**](https://github.com/joelrietzle/evidence-abstention-eval)

Two model sessions selected quarterly revenue figures and reported whether revenue rose or fell. They both got the complete answer right on 48 of 50 positive cases and abstained on all 14 controls.

The most useful result was [case 28](https://github.com/joelrietzle/evidence-abstention-eval/blob/main/cases.jsonl#L28). Both sessions found **SEK 445 million** but declined to say whether sales had fallen. The reference said they had. The input preparation step had removed the prior-year figure. I kept the original score and documented why withholding the direction made sense given the evidence.

## Two more questions I’ve tested

| Question | What the evaluation shows |
| --- | --- |
| [Can a Swedish transcript be trusted?](https://github.com/joelrietzle/swedish-speech-eval) | Dropping *inte* (“not”) reverses a statement. I track errors in negations, amounts and other critical phrases separately from word error rate. The synthetic tests supported keeping manual review. |
| [Did the requested agents actually run?](https://github.com/joelrietzle/agent-routing-checks) | A parent model can summarize three opinions without delegating. This tool checks dispatch events, waits and role-specific replies, and explains what those signals can’t prove. |

Each project includes offline tests. The evaluation repositories include recorded measurements so you can inspect the scoring without an API key.

**Related work:** [alienctl](https://github.com/joelrietzle/alienctl.com) · public documentation and [sandbox evidence](https://github.com/joelrietzle/alienctl-proof-sandbox) for controls on AI-produced software changes.
