# What does this PR do?

Before: with a `random_state`, `gene_complete_random_walk_for_classification` generated every class with the same seed. So sample `i` of class 1 was sample `i` of class 0 plus a straight line, with the same noise at every step. With `anomaly_rate > 0`, the anomalies were at the same places in each class too.

This also leaks information between the splits of `preprocess_random_walk`. With the default sizes and `random_state=42`, 64.5% of the test samples had such a twin in the train set.

After: all classes draw from one generator that is seeded once, so they are independent and the result is still reproducible.

Without `random_state`, nothing changes. With one, the generated data differ from those of earlier versions.

The new test checks with and without anomalies that the same seed gives the same data, and that the steps of the three classes are not correlated. It fails without the fix.

Tests ran on Linux with the versions of the CI workflow, Python 3.10 and 3.14. Six existing tests download datasets that my test machine cannot reach (`test_beijing_air`, `test_electricity`, `test_italy_air`, `test_nl_benchs`, `test_physionet2012`, `test_ucr_uea`), so I could not run those. All other tests pass, and so do `ruff check` and `ruff format --check`.

## Before submitting

- [ ] Was this discussed/approved via a GitHub issue? No, there is no issue for it.
- [x] I have commented my code, particularly in hard-to-understand areas.
- [x] I have written necessary tests and already run them locally.

Assisted by Claude Code
