# Benchmark-First Performance Audit

Performance advice is only credible when it starts from a measurement. Use the project's **native** benchmark harness; do not introduce a cross-language benchmarking layer.

## 1. Find the native harness

Search for benchmark entry points before running anything:

- Rust: `benches/`, `criterion`, `divan`, `cargo bench` config
- Go: `func BenchmarkXxx(b *testing.B)` in `*_test.go`
- Python: `pytest-benchmark`, `pyperf`, `asv`, `benchmarks/`
- JVM: JMH modules, `@Benchmark`, Gradle/Maven JMH tasks
- C/C++: Google Benchmark, Catch2 `BENCHMARK`, benchmark executables
- .NET: BenchmarkDotNet projects and `[Benchmark]` methods
- JS/TS: `bench` scripts, `vitest bench`, tinybench files
- Ruby / Elixir / PHP: `benchmark-ips`, Benchee, PHPBench files
- CLI or end-to-end path: `hyperfine`; load tests: `k6`; web vitals: Lighthouse

If the repository has one, use it. Read its README or build file for the intended invocation and input sizes.

## 2. Baseline before the audit

Capture a baseline on the current code before reviewing performance findings. Record:

- **Commit:** git SHA and dirty state
- **Command:** exact invocation
- **Environment:** OS, CPU, runtime/compiler version, relevant flags
- **Workload:** input size, distribution, warm/cold cache, concurrency
- **Result:** statistic used (median, p95, throughput), spread, iterations, raw output or artifact path

Use the harness's warm-up and statistical analysis. Do not compare a cold single run against a warm single run.

If the benchmark requires optimization flags (for example `--release`, `-O3`, or Release mode in .NET), use them. Debug-build numbers are not valid evidence.

### When time is short

Run the smallest representative benchmark that exercises the changed path. A narrow benchmark is acceptable evidence for a local claim; it is not proof of an end-to-end speedup.

## 3. Per-language quick reference

| Stack | Native harness | Typical invocation | Notes |
| --- | --- | --- | --- |
| Rust | Criterion / Divan | `cargo bench` | Criterion can save/compare named baselines; record the exact command. |
| Go | `testing.B` + `benchstat` | `go test ./path -run '^$' -bench . -benchmem -count=10` | Compare repeated runs with `benchstat`. |
| Python | pytest-benchmark / pyperf / asv | `pytest --benchmark-only --benchmark-save=before` | Use warm-up rounds; keep the same interpreter and dependencies. |
| Java / Kotlin | JMH | Project JMH task (`./gradlew jmh`, Maven equivalent) | Do not use ad-hoc `System.nanoTime()` loops; JIT warm-up and dead-code elimination need handling. |
| C / C++ | Google Benchmark | Build optimized; `./bench --benchmark_out=before.json --benchmark_out_format=json` | `DoNotOptimize` / `ClobberMemory` stop the optimizer removing work. |
| C# / .NET | BenchmarkDotNet | `dotnet run -c Release` | Use Release; results land in `BenchmarkDotNet.Artifacts/`. Add `MemoryDiagnoser` when allocation matters. |
| JS / TS | tinybench / Vitest bench | Project `bench` script, or `vitest bench` | Pin the Node/runtime version; tinybench warms up automatically. |
| Ruby | benchmark-ips | Run the project's benchmark script | Compare iterations per second with the same Ruby version. |
| Elixir | Benchee | `mix run bench/<file>.exs` | Use Benchee's statistics and comparison. |
| PHP | PHPBench | `vendor/bin/phpbench run` | Record iterations and bootstrap config. |
| CLI | hyperfine | `hyperfine --warmup 3 --runs 20 '<cmd>' --export-json before.json` | Use the same arguments, environment, and I/O state for before/after. |
| Load / web | k6, Lighthouse | Project load script or Lighthouse run | These measure system behavior, not a single function; keep scope honest. |

If the project uses another native harness, use it and note the command.

## 4. Measurement hygiene

- Warm up before measuring, unless the finding is specifically about cold-start behavior.
- Prevent dead-code elimination: consume the result or use the harness's black-box helper.
- Use representative data. Tiny cache-resident inputs can hide the real cost; random fixed inputs can be memorized by the branch predictor.
- Repeat samples and report spread. Treat a single run as a smoke test, not evidence.
- Compare on the same machine, runtime, workload, and flags. If the environment changes, the numbers are not comparable.
- Prefer production-like or profile-derived workloads for end-to-end claims. Microbenchmarks are useful for comparing local choices, not for claiming a user-facing speedup.

## 5. Evidence statuses

Use exactly one of these labels for every performance finding:

| Status | Required evidence | What you may claim |
| --- | --- | --- |
| `MEASURED` | Baseline was run and recorded. | The measured baseline only. |
| `PROJECTED` | Baseline + stated affected share `f` + stated local speedup `s` (as ranges when uncertain). | An estimated range, with assumptions and the benchmark that can verify it. |
| `UNMEASURED` | No usable baseline or representative harness. | No percentage; name what must be measured. |
| `VERIFIED` | Same benchmark rerun after the change; result clears noise and the pre-agreed threshold. | The measured before/after result. |

A projection is not a result. Never promote `PROJECTED` to `VERIFIED` without rerunning the same benchmark.

## 6. Projection rules

For a changed component whose share of baseline time is `f` and whose local speedup is `s`:

```text
T_new ≈ T_old × ((1 − f) + f / s)
projected improvement = 1 − T_new / T_old
```

- `f` must come from a profile, timing breakdown, query count, or a clearly stated estimate. If you cannot estimate `f`, leave the finding `UNMEASURED`.
- `s` must come from a microbenchmark or a bounded calculation, not optimism.
- Give a low–high range when either value is uncertain.
- The linear form is only a model. It is reasonable when wall-clock cost scales roughly with the changed component; for contention, queueing, or nonlinear effects, report the uncertainty or measure end to end.
- For removing `k` of `n` equal-cost repeated operations, the residual cost is roughly `(n − k) / n`.

Worked example:

```text
Baseline p95: 400 ms
Profile: database work is ~50% of request time (f = 0.5)
Change: halve database time (s = 2)
T_new ≈ 400 × (0.5 + 0.5 / 2) = 300 ms
Projected improvement ≈ 25% (range depends on f and s uncertainty)
Verify with: <the exact endpoint/benchmark command>
```

## 7. Verification threshold

Set the acceptance threshold **before** measuring the after-change run. If the repository defines one, use it. Otherwise, as a default heuristic, require the improvement to:

1. exceed the run-to-run noise (non-overlapping spread, or a statistical test such as `benchstat`'s comparison), and
2. be at least 5% on the primary metric.

With no before/after comparison, say "not verified." With a regression, report it as a regression rather than hiding it.

## 8. No harness exists

Do not block the whole audit and do not fabricate evidence. Mark performance findings `UNMEASURED`, name the smallest native benchmark that would settle the question, and leave the rest of the audit useful. Install or add a benchmark framework only when the user asks for that change.
