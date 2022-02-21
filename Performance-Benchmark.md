# Environment
- Kubernetes: v1.21.7+rke2r21 (1 control node and 3 worker nodes)
- Host: AWS EC2 instance: c5d.2xlarge: 16 GiB of memory, 8 vCPUs, 64-bit platform
- Storage: Each worker node has 35Gi for the root disk and 200Gi direct attached SSD for the data disk

# Longhorn Setup
- Version: v1.2.3
- Set up the Longhorn cluster using kubectl as the steps in https://longhorn.io/docs/1.2.3/deploy/install/install-with-kubectl

# Benchmarking Tools
- Use [kbench](https://github.com/yasker/kbench) a the benchmarking tool.
- **kbench enables `--idle-prof` which is harmful for the storage performance, so the `--idle-prof` needs to be removed before benchmarking.**

# Results
The baseline of the data disk was also measured using [rancher/local-path-provisioner](https://github.com/rancher/local-path-provisioner). 
The benchmarking results are in [Performance Investigation: kbench tab](https://docs.google.com/spreadsheets/d/1beL545UOoHduXBbH7il60gChpcCLXAzbsZ-lYBceTcU/edit#gid=137258630).

