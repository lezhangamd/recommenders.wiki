* 🟢 install `recommenders[gpu,examples]` on MI100 docker environment.
* 🔴 run `smoke/test_notebook_gpu.py` but failed mainly due to tensorflow lib version compatibility.
* 🟡 develop the test bench that follows the convention of ROCm.
  * 🟢 use `tests/ci/azureml_tests/test_groups` to find the test bench that runs the nightly build on GPU devices.
  * 🟡 pick up the `torch`-based algorithms which are stable.
  * 🟡 run the gpu test groups on MI100.
