* 🟢 install `recommenders[gpu,examples]` on MI100 docker environment.
* 🔴 run `smoke/test_notebook_gpu.py` but failed mainly due to tensorflow lib version compatibility.
* 🟡 develop the test bench that follows the convention of ROCm.
  * 🟢 use `tests/ci/azureml_tests/test_groups` to find the test bench that runs the nightly build on GPU devices.
    🟢 * run `tests/ci/azureml_tests/run_groupwise_pytest.py` with arguments like `--testkind` to be `nightly` and `--testgroup` to be `group_gpu_001`.
    🟡 * a few unit tests can be the starting points (**NOTE** the elapsed time is captured on the Azure STANDARD_NC6S_V2 VM with 6vCPU, 112 GB memory, and 1 nVIDIA Tesla P100 GPU:
         * `tests/ci/azureml_tests/run_groupwise_pytest.py --testkind unit --testgroup group_gpu_001  # total elapsed will be 492.62 seconds`.
         * `tests/ci/azureml_tests/run_groupwise_pytest.py --testkind unit --testgroup group_gpu_002  # total elapsed will be N/A`.
         * `tests/ci/azureml_tests/run_groupwise_pytest.py --testkind unit --testgroup group_notebooks_gpu_001  # total elapsed will be 563.35 seconds`.
         * `tests/ci/azureml_tests/run_groupwise_pytest.py --testkind unit --testgroup group_notebooks_gpu_002  # total elapsed will be 241.15 seconds`.
  * 🟡 pick up the `torch`-based algorithms which are stable.
  * 🟡 run the gpu test groups on MI100.
