# What does this PR do?

This fixes `sliding_window` and `inverse_sliding_window` for windows that overlap (`stride < window_size`).

`sliding_window` dropped `floor(window_size / stride)` windows at the end, which is often one too many. With 1,000 steps, a window of 24 and a stride of 1, it returned 976 windows instead of 977. It also refused a series that is exactly as long as one window. Now it returns every window that fits completely.

`inverse_sliding_window` had three problems:

- It stopped with a `ValueError` for some strides larger than half of the window, for example with a window of 24 and a stride of 20.
- With more than two windows over the same step, it averaged step by step, so later windows counted more. For the values 0, 3 and 9 it returned 5.25 instead of 4.
- It did not accept PyTorch tensors when windows overlap, although the signature allows them.

Now each step is the plain average over all windows that contain it, for NumPy arrays and PyTorch tensors.

The preprocessing functions use `stride = window_size`, so their results do not change, except that a split that is exactly one window long no longer raises an error.

The new tests compare both functions with a direct calculation for six combinations of length, window and stride. They fail without the fix.

Tests ran on Linux with the versions of the CI workflow, Python 3.10 and 3.14. Six existing tests download datasets that my test machine cannot reach (`test_beijing_air`, `test_electricity`, `test_italy_air`, `test_nl_benchs`, `test_physionet2012`, `test_ucr_uea`), so I could not run those. All other tests pass, and so do `ruff check` and `ruff format --check`.

## Before submitting

- [ ] Was this discussed/approved via a GitHub issue? No, there is no issue for it.
- [x] I have commented my code, particularly in hard-to-understand areas.
- [x] I have written necessary tests and already run them locally.

Assisted by Claude Code
