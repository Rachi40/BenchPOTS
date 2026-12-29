# What does this PR do?

Before: `preprocess_nl_benchmarks` has `validation_size = 0.2`, but used the first 20% of each sequence for training and the other 80% for validation. The scaler was fitted on these 20% as well.

After: the first 80% are for training and the last 20% for validation.

This changes `train_X`, `val_X` and the scaler, and through the scaler also the scale of `test_X`. So results on these datasets are not comparable with those of earlier versions. If the small train set was on purpose, please close this PR.

The new test checks the sizes and the content of both splits for two sequences. It fails without the fix.

Tests ran on Linux with the versions of the CI workflow, Python 3.10 and 3.14. Six existing tests download datasets that my test machine cannot reach (`test_beijing_air`, `test_electricity`, `test_italy_air`, `test_nl_benchs`, `test_physionet2012`, `test_ucr_uea`), so I could not run those. All other tests pass, and so do `ruff check` and `ruff format --check`.

## Before submitting

- [ ] Was this discussed/approved via a GitHub issue? No, there is no issue for it.
- [x] I have commented my code, particularly in hard-to-understand areas.
- [x] I have written necessary tests and already run them locally.

Assisted by Claude Code
