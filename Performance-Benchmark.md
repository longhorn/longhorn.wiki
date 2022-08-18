# Environment
- Cloud provider: Equinix
- Machine: m3.small.x86
- Kubernetes: v1.23.6+rke2r2
- Nodes: 3 (each node is a master and also a worker)
- OS: Ubuntu 22.04 / 5.15.0-33-generic
- Storage: 1 SSD (Micron_5300_MTFD)
- Network throughput between nodes (tested by iperf over 60 seconds): 15.0 Gbits/sec

# Longhorn Setup
- Version: v1.2.4, v1.3.0


# Benchmarking Tools
- Use [kbench](https://github.com/yasker/kbench) a the benchmarking tool.
- **kbench enables `--idle-prof` which is harmful for the storage performance, so the `--idle-prof` needs to be removed before benchmarking.**

# Result

The baseline of the data disk was also measured using [rancher/local-path-provisioner](https://github.com/rancher/local-path-provisioner). 
The benchmarking results are in [Performance Investigation: kbench tab]

## RWO
![](https://user-images.githubusercontent.com/12527233/176822271-25dd402c-43c7-4dbd-858a-e788c8c82456.png)

## RWX
![](https://user-images.githubusercontent.com/12527233/173339690-ad3bc9f1-7599-4540-9035-8b1537a76ae3.png)

# Reference
* https://github.com/longhorn/longhorn/issues/4002
* https://github.com/longhorn/longhorn/issues/3665

