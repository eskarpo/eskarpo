# Danilo Alarcón

**Director of Software Quality · Digital banking · Bogotá, Colombia**

I built the software quality function at Lulo Bank from the ground up. I lead quality engineering across mobile apps, backend services and financial workflows. I also mentor software engineers and work as a consultant with LIDR, where I teach teams how to test software with AI and how to challenge what an agent tells them.

The question behind my current work is simple. **When a payment screen says “success”, what else would we have to see before we believe it?**

## Featured project

### [FINRES-AI](https://github.com/eskarpo/FINRES-AI)

A transfer simulator and verification toolkit for exploring false confirmations, duplicate postings and missing evidence. It checks what the customer sees against the API receipt, journal entries and balances. An optional model can propose the next investigation step. A human reviewer decides what to do with it.

[Run the experiment](https://github.com/eskarpo/FINRES-AI#run-the-demo) · [Inspect the rules](https://github.com/eskarpo/FINRES-AI/blob/main/docs/method.md) · [Reproduce the comparison](https://github.com/eskarpo/Banking-Quality-Benchmark)

## Three questions I test

| Question | Working example |
| --- | --- |
| Can two agreeing sources share the same error? | [Cross-verification of AI claims](https://github.com/eskarpo/AI-Testing-Cross-Verification) |
| Which regression tests fit a seven-minute window? | [Risk-based test selection](https://github.com/eskarpo/Risk-Based-Testing-AI) |
| Which transfer defects escape a screen-to-API check? | [Banking quality benchmark](https://github.com/eskarpo/Banking-Quality-Benchmark) |

## Teaching and experiments

These are my contributions to forks of AI4Devs training projects.

- [A Playwright test with three oracles](https://github.com/eskarpo/AI4Devs-qa-202506/blob/session11-run2/frontend/tests/e2e/positions.spec.ts) checks the interface, HTTP response and persisted state, including a simulated write failure.
- [Property-based testing and mutation analysis](https://github.com/eskarpo/AI4Devs-qa-202602/pull/1) documents test design, a validation defect and unresolved contract questions.
- [Model-based testing with Playwright](https://github.com/eskarpo/AI4Devs-qa/blob/main/frontend/tests/e2e/positions.mbt.spec.ts) explores paths through a candidate selection workflow.

I welcome reproducible counterexamples, especially cases where apparently independent checks agree and the system is still wrong. Please use synthetic data.

*These experiments reflect my own work and views. All financial examples in the four projects above are synthetic.*
