Title: fix(italy_air_quality): treat the code -200 as missing
Repository: WenjieDu/BenchPOTS, into dev
Branch: fix/italy-missing-values

---

# What does this PR do?

In the Italy air quality data, "missing values are tagged with -200 value" ([UCI](https://archive.ics.uci.edu/dataset/360/air+quality)). TSDB keeps these raw values on purpose.

Before: `preprocess_italy_air_quality` treated -200 as a measurement. So it shifted the mean and the standard deviation of the scaler, models had to fill in or predict -200, and errors were calculated on it.

After: -200 becomes NaN before the split and the scaling, so these values count as missing.

This changes the scaled data and adds the originally-missing values to the samples, so results on this dataset are not comparable with those of earlier versions. Columns with tagged values now contain NaN in `*_X_ori` too.

The new test checks that the tagged values are NaN in all three splits, and that the scaler gives back the observed values. It fails without the fix.

Tests ran on Linux with the versions of the CI workflow, Python 3.10 and 3.14. Six existing tests download datasets that my test machine cannot reach (`test_beijing_air`, `test_electricity`, `test_italy_air`, `test_nl_benchs`, `test_physionet2012`, `test_ucr_uea`), so I could not run those. All other tests pass, and so do `ruff check` and `ruff format --check`.

## Before submitting

- [ ] Was this discussed/approved via a GitHub issue? No, there is no issue for it.
- [x] I have commented my code, particularly in hard-to-understand areas.
- [x] I have written necessary tests and already run them locally.

Assisted by Claude Code
