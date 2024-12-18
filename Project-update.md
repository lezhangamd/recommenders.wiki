* 🟢 install `recommenders[gpu,examples]` on MI100 docker environment.
* 🔴 run `smoke/test_notebook_gpu.py` but failed mainly due to tensorflow lib version compatibility.
* 🟡 develop the test bench that follows the convention of ROCm.
  * 🟢 use `tests/ci/azureml_tests/test_groups` to find the test bench that runs the nightly build on GPU devices.
  * 🟢 run `tests/ci/azureml_tests/run_groupwise_pytest.py` with arguments like `--testkind` to be `nightly` and `--testgroup` to be `group_gpu_001`.
  * 🟡 a few unit tests can be the starting points. See [here](https://github.com/lezhangamd/recommenders/wiki/Test-bench).
  * 🟡 run the gpu test groups on MI100.
