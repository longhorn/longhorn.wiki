# Environment
- Cloud provider: Equinix
- Nodes: 3 (each node is a master and also a worker)
- Storage: 1 SSD (Micron_5300_MTFD)

# Benchmarking Tools
- Use [kbench](https://github.com/yasker/kbench) as the benchmarking tool.
- **kbench enables `--idle-prof` which is harmful for the storage performance, so the `--idle-prof` needs to be removed before benchmarking.**

# Result

The baseline of the data disk was also measured using [rancher/local-path-provisioner](https://github.com/rancher/local-path-provisioner). 
The benchmarking results are in [Performance Investigation: kbench tab]

## RWO Volume
- v1.2.4 ~ v1.4
  - Machine: Japan/m3.small.x86
  - OS: Ubuntu 22.04 / 5.15.0-33-generic
  - Network throughput between nodes (tested by iperf over 60 seconds): 15.0 Gbits/sec

  ![image](https://github.com/longhorn/longhorn/assets/12527233/0193ceea-9d4c-482b-8263-67a1b53cabd6)

- v1.5.0
  - Machine: Japan/m3.small.x86
  - OS: Ubuntu 22.04 / 5.15.0-33-generic
  - Network throughput between nodes (tested by iperf over 60 seconds): 15.0 Gbits/sec

  ![image](https://github.com/longhorn/longhorn/assets/12527233/589128fd-4fb0-4553-9799-cd4bf13c57c9)


- v1.6.0
  - Machine: Dallas/m3.small.x86
  - OS: Rocky Linux 9 / 5.15.0
  - Network throughput between nodes (tested by iperf over 60 seconds): 2## ## 5.0 Gbits/sec

  ![image](https://github.com/longhorn/longhorn/assets/12527233/eb09e76d-2b3a-437f-88fd-9882230cc07e)


## RWX Volume
**share-manager Pod and workload Pod are not located on the same node**
- v1.2.4 ~ v1.4

![image](https://github.com/longhorn/longhorn/assets/12527233/50d243dd-98b7-44a3-99ce-9ea06f27e28d)

- v1.5.0

![image](https://github.com/longhorn/longhorn/assets/12527233/81947dd6-fde2-46bd-8940-cca0a7008c6a)



# Reference
* https://github.com/longhorn/longhorn/issues/4002
* https://github.com/longhorn/longhorn/issues/3665

