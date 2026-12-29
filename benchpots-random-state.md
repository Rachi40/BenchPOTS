# What does this PR do?

The `random_state` of the preprocessing functions is documented as "Pass an int for reproducible missingness masks across runs". That did not work:

- With `pattern="point"`, the seed was ignored, so each run masked other values.
- With `pattern="subseq"` or `"block"`, seven functions (`preprocess_ett`, `preprocess_electricity_load_diagrams`, `preprocess_pems_traffic`, `preprocess_solar_alabama`, `preprocess_italy_air_quality`, `preprocess_beijing_air_quality`, `preprocess_nl_benchmarks`) stopped with `TypeError: seq_missing() got an unexpected keyword argument 'random_state'`.
- `preprocess_physionet2012`, `preprocess_physionet2019`, `preprocess_ucr_uea_datasets` and `preprocess_random_walk` never passed the seed on. Their splits were reproducible, but not the values that are held out for evaluation.

Now `create_missingness` takes `random_state`, and all eleven functions pass it. The PyGrinder functions draw from the global random generators, so `create_missingness` seeds these for the call and restores the state of the caller afterwards. The seed of the mask is derived from `random_state`. A mask that is drawn with the very seed that generated the data could depend on their values.

Without `random_state`, nothing changes. As the existing test expects, the train, validation and test sets get the same seed. `preprocess_random_walk` still masks its train set twice, with two different masks.

New tests check all three patterns for NumPy and PyTorch input, the state of the caller, that the mask does not depend on data with the same seed, and two patterns with five of the preprocessing functions on mock data. Those for the patterns and the preprocessing functions fail without the fix.

Tests ran on Linux with the versions of the CI workflow, Python 3.10 and 3.14. Six existing tests download datasets that my test machine cannot reach (`test_beijing_air`, `test_electricity`, `test_italy_air`, `test_nl_benchs`, `test_physionet2012`, `test_ucr_uea`), so I could not run those. All other tests pass, and so do `ruff check` and `ruff format --check`.

## Before submitting

- [ ] Was this discussed/approved via a GitHub issue? No, there is no issue for it.
- [x] I have commented my code, particularly in hard-to-understand areas.
- [x] I have written necessary tests and already run them locally.

Assisted by Claude Code
