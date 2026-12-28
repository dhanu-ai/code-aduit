# Sources

The rubric in this skill is a synthesis of the following public material. It is not a copy of any company's internal process.

## Design documents, readability, and scalability

- Malte Ubl, [Design Docs at Google](https://www.industrialempathy.com/posts/design-docs-at-google/) — design-doc anatomy, trade-offs, alternatives, 1–3 page mini design docs, and when not to write a doc.
- Google, [Site Reliability Engineering, Chapter 9: Simplicity](https://sre.google/sre-book/simplicity/) — simplicity, minimal APIs, modularity, versioning, and removing dead code.
- Amazon Working Backwards, [The PR/FAQ process](https://workingbackwards.com/concepts/working-backwards-pr-faq-process) — customer-outcome framing and FAQ questions such as "what must be true?" and "why might this fail?"
- Meta Engineering, [Move faster, wait less: Improving code review time at Meta](https://engineering.fb.com/2022/11/16/culture/meta-code-review-time-improving/) — every diff reviewed, review-time goals with quality guardrails.
- Meta Engineering, [Diff Risk Score](https://engineering.fb.com/2025/08/06/developer-tools/diff-risk-score-drs-ai-risk-aware-software-development-meta/) — predicting change risk and directing review effort.
- Gergely Orosz, [Scaling Engineering Teams via RFCs](https://blog.pragmaticengineer.com/scaling-engineering-teams-via-writing-things-down-rfcs/) — Uber's RFC template, including dependencies, SLAs, load testing, rollout, and monitoring.
- Microsoft Azure Well-Architected Framework, [Reliability checklist](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) and [Performance Efficiency checklist](https://learn.microsoft.com/en-us/azure/well-architected/performance-efficiency/checklist) — critical flows, failure-mode analysis, scaling, measurement, capacity planning, production-like testing.
- Alexis King, [Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) — turn boundary data into precise types; make illegal states unrepresentable.
- Hyrum Wright's [Hyrum's Law](https://hyrumslaw.com/) — with enough users, observable behavior becomes depended upon.
- Rob Pike, Go Proverbs — "The bigger the interface, the weaker the abstraction."
- [Rust API Guidelines: Flexibility](https://rust-lang.github.io/api-guidelines/flexibility.html) — generic and borrowed parameters where they make functions more usable.
- John Ousterhout, *A Philosophy of Software Design* — deep modules: simple interfaces, hidden implementation complexity; treating exception paths as part of the interface.
- Bertrand Meyer's design-by-contract — preconditions, postconditions, and invariants.

## Mission-critical and resilient practice

- Gerard J. Holzmann, [The Power of 10: Rules for Developing Safety-Critical Code](https://web.eecs.umich.edu/~imarkov/10rules.pdf) (NASA/JPL) — C-focused rules for analyzable, safety-critical code. See also the [Wikipedia summary](https://en.wikipedia.org/wiki/The_Power_of_10:_Rules_for_Developing_Safety-Critical_Code).
- [NIST Secure Software Development Framework (SSDF), SP 800-218](https://csrc.nist.gov/projects/ssdf) — outcome-based, risk-driven secure development practices.
- U.S. Department of Defense, [DoD Zero Trust Strategy](https://dodcio.defense.gov/Portals/0/Documents/Library/DoD-ZTStrategy.pdf) — "never trust, always verify explicitly," least privilege, assumption of breach.
- Palantir, [Operational Responsibility Is the Only Way to Deliver Software](https://blog.palantir.com/operational-responsibility-is-the-only-way-to-deliver-software-8331676a2163) — production ownership, actionable alerts, incident follow-through, operation on air-gapped networks.
- Microsoft Azure Well-Architected Framework, [Reliability checklist](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) — self-preservation, failure-mode analysis, resilience testing.
- Google SRE, [Simplicity](https://sre.google/sre-book/simplicity/) — simplicity as a prerequisite for reliability.

## Benchmarking and performance projection

- [Criterion.rs: Analysis Process](https://criterion-rs.github.io/book/analysis.html) — warm-up, repeated sampling, statistical comparison.
- Go [`testing.B`](https://pkg.go.dev/testing#B) and [`benchstat`](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat) — benchmarks with `-benchmem` and statistical A/B comparison.
- [pytest-benchmark usage](https://pytest-benchmark.readthedocs.io/en/latest/usage.html) — warm-up, calibrated rounds, saving and comparing results.
- [JMH](https://github.com/openjdk/jmh) — JVM warm-up, forking, dead-code elimination control.
- [Google Benchmark user guide](https://google.github.io/benchmark/user_guide.html) — `DoNotOptimize`, `ClobberMemory`, repetition and counters.
- [BenchmarkDotNet overview](https://benchmarkdotnet.org/articles/overview.html) — automatic warm-up and iteration selection; memory diagnosers.
- [tinybench](https://github.com/tinylibs/tinybench) — JavaScript benchmarking with automatic warm-up.
- [hyperfine](https://github.com/sharkdp/hyperfine) — command-line benchmarking with warm-up, repeated runs, and machine-readable export.
- [Grafana k6 documentation](https://grafana.com/docs/k6/latest/) and [Google Lighthouse](https://developer.chrome.com/docs/lighthouse/overview) — load and web-performance measurement.
- Google Abseil, [Performance Tip of the Week #75: How to microbenchmark](https://abseil.io/fast/75) and [Beware microbenchmarks bearing gifts](https://abseil.io/fast/39) — dead-code elimination, representative inputs, and the limits of microbenchmarks.
- [Amdahl's law](https://en.wikipedia.org/wiki/Amdahl%27s_law) — the basis for the `f`/`s` projection formula.
