Title: fix(ucr_uea): put time steps on the second axis for ARFF data
Repository: WenjieDu/BenchPOTS, into dev
Branch: fix/ucr-uea-axes

---

# What does this PR do?

TSDB returns UCR/UEA data from TXT files as (samples, steps, features), but data from ARFF files as (samples, channels, steps), and it prefers ARFF when both are there. Its documentation says so.

Before: `preprocess_ucr_uea_datasets` took the second axis as the steps in both cases. So steps and features were swapped for ARFF data. With the ARFF training files of two datasets, used as both train and test set:

| dataset | real shape | `n_steps`, `n_features` before | after |
|---|---|---|---|
| ArrowHead | 251 steps, 1 feature | 1, 251 | 251, 1 |
| BasicMotions | 100 steps, 6 features | 6, 100 | 100, 6 |

After: ARFF data is transposed to (samples, steps, features) right after loading. TXT data always has one feature on the last axis, so it can be told apart and stays as it is.

This changes the shape of the result for ARFF data. Also, `subseq` and `block` missingness and forecasting now work along time for it.

The new test checks both layouts, with one and with several features. It fails without the fix.

Tests ran on Linux with the versions of the CI workflow, Python 3.10 and 3.14. Six existing tests download datasets that my test machine cannot reach (`test_beijing_air`, `test_electricity`, `test_italy_air`, `test_nl_benchs`, `test_physionet2012`, `test_ucr_uea`), so I could not run those. All other tests pass, and so do `ruff check` and `ruff format --check`.

## Before submitting

- [ ] Was this discussed/approved via a GitHub issue? No, there is no issue for it.
- [x] I have commented my code, particularly in hard-to-understand areas.
- [x] I have written necessary tests and already run them locally.

Assisted by Claude Code
