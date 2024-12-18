The following tests are performed on the Azure VMs. 
The times on GPU environment have been calculated on an Azure STANDARD_NC6S_V2
with 6 vCPUs, 112 GB memory, 1 NVIDIA Tesla P100 GPU.
The times on CPU and Spark environments have been calculated on an Azure
Standard_A8m_v2 with 8 vCPUs and 64 GiB memory.
   
 * `tests/ci/azureml_tests/run_groupwise_pytest.py --testkind unit --testgroup group_gpu_001  # total elapsed will be 492.62 seconds`.
 * `tests/ci/azureml_tests/run_groupwise_pytest.py --testkind unit --testgroup group_gpu_002  # total elapsed will be N/A`.
 * `tests/ci/azureml_tests/run_groupwise_pytest.py --testkind unit --testgroup group_notebooks_gpu_001  # total elapsed will be 563.35 seconds`.
 * `tests/ci/azureml_tests/run_groupwise_pytest.py --testkind unit --testgroup group_notebooks_gpu_002  # total elapsed will be 241.15 seconds`.