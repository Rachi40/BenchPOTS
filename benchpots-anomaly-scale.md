Title: fix(random_walk): let anomaly_scale_factor widen the range of anomalies
Repository: WenjieDu/BenchPOTS, into dev
Branch: fix/anomaly-scale

---

# What does this PR do?

`gene_complete_random_walk_with_anomalies` draws anomaly points from a range around the normal values, and `anomaly_scale_factor` should say how much wider it is.

Before: the width was calculated as `min_val - max_val`, so it was negative and the two limits moved towards each other. With normal values between -4.7 and 3.8:

| `anomaly_scale_factor` | anomalies before | after |
|---|---|---|
| 0.5 | all -0.4 | -8.9 to 8.1 |
| 1 | -4.7 to 3.8, like the normal values | -13.1 to 12.3 |
| 2 (default) | -13.1 to 12.3 | -21.6 to 20.8 |

So with a factor of 1, the "anomalies" could not be told apart from normal values.

After: the range is extended by `anomaly_scale_factor` times its width on both sides, and the docstring says so.

This also changes the default data of `preprocess_random_walk` with `anomaly_rate > 0`: the anomalies are larger, and 20% instead of 33% of them lie within the normal range.

The new test checks the range for four factors. It fails without the fix.

Tests ran on Linux with the versions of the CI workflow, Python 3.10 and 3.14. Six existing tests download datasets that my test machine cannot reach (`test_beijing_air`, `test_electricity`, `test_italy_air`, `test_nl_benchs`, `test_physionet2012`, `test_ucr_uea`), so I could not run those. All other tests pass, and so do `ruff check` and `ruff format --check`.

## Before submitting

- [ ] Was this discussed/approved via a GitHub issue? No, there is no issue for it.
- [x] I have commented my code, particularly in hard-to-understand areas.
- [x] I have written necessary tests and already run them locally.

Assisted by Claude Code
