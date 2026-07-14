- [Benchmarking Tools](#introduction)
- [v1.11.0](#v1110)
- [v1.10.0](#v1100)
- [v1.9.0](#v190)
- [v1.8.0](#v180)
- [v1.7.0](#v170)
- [v1.6.0](#v160)

---

# Benchmarking Tools
- Use [kbench](https://github.com/yasker/kbench) as the benchmarking tool.
- **kbench enables `--idle-prof` which is harmful for the storage performance, so the `--idle-prof` needs to be removed before benchmarking.**

# Result

## v1.12.0

### Environment
|                |         |
| -------------- | ------- |
| Cloud Provider | Oracle Cloud Infrastructure (OCI) |
| Machine | VM.DenseIO.E5.Flex |
| CPU Model | AMD EPYC 9J14 96-Core Processor |
| OS | Canonical-Ubuntu-24.04-2026.02.28-0 (6.17.0-1007-oracle) |
| Number of Nodes | 3 |
| Storage | SAMSUNG MZWLR7T6HBLA-00AU3 |

### FIO Parameters

| Metric    | Parameters |
| --------- | ---------- |
| IOPS      | bs=4K, iodepth=128, numjobs=8, norandommap=1 |
| Bandwidth | bs=128K, iodepth=16, numjobs=4 |
| Latency   | bs=4k, iodepth=1 |

### Baseline

The baseline performance is measured with local-path-provisioner.

|       | IOPS (k) | Throughput (MiB/s) | Latency (us) |
|-------|----------|--------------------|--------------|
| Read  | 1468     | 7115               | 79           |
| Write | 686      | 3895               | 24           |

### V1 and V2 Volume Performance

#### RWO Volume

<img width="960"  alt="read_iops" src="https://github.com/user-attachments/assets/6c1707e0-0d18-4eb6-a11b-af99e59cafb1" />
<img width="960"  alt="write_iops" src="https://github.com/user-attachments/assets/58e04de1-e9fa-4a5b-b891-18b8654e31f8" />
<img width="960"  alt="read_bw" src="https://github.com/user-attachments/assets/3b211a84-6e7a-49ed-a8a0-96c9991d6866" />
<img width="960"  alt="write_bw" src="https://github.com/user-attachments/assets/a548d4f6-d2ed-4e00-bb79-4c35ad8cf033" />
<img width="960"  alt="read_lat" src="https://github.com/user-attachments/assets/2e0a59b4-c6db-446f-88a1-a4e0f5c8c2d2" />
<img width="960"  alt="write_iops" src="https://github.com/user-attachments/assets/7986d5e5-0ab2-47ab-8d32-6ffac794bce4" />

#### RWX Volume
<img width="1184" height="395" alt="read_iops" src="https://github.com/user-attachments/assets/534d520b-ff05-4107-9213-830c0b51be18" />
<img width="1184" height="395" alt="write_iops" src="https://github.com/user-attachments/assets/fa1caaa0-f8cf-4f24-9205-d9d3e7110fcb" />
<img width="1201" height="395" alt="read_bw" src="https://github.com/user-attachments/assets/9f9e1f89-9f97-4561-97b2-c268f2b6d59f" />
<img width="1201" height="395" alt="write_bw" src="https://github.com/user-attachments/assets/cfbf6a70-46c4-4909-8acb-03d3103aff43" />
<img width="1188" height="395" alt="read_lat" src="https://github.com/user-attachments/assets/71cb7594-2e04-459c-b091-02f56664e416" />
<img width="1201" height="395" alt="write_lat" src="https://github.com/user-attachments/assets/db4eae7c-7893-487e-b21f-aef37243a57b" />


#### RWX Volume

Note: kbench Pod and share-manger Pod are on different nodes.

<img width="960" alt="image" src="https://github.com/user-attachments/assets/93cb8651-7aaa-4099-bbdd-381acf20f62b" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/564be56f-8981-4f29-9368-b17d151ce1bd" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/9b239ea5-198e-4400-aa02-821c963616a5" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/42fb73b8-778e-40b9-830d-fc7df2d2afa6" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/699642cb-1771-4a55-aaff-789ba58fe40f" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/8e0c576c-a5b1-4ff4-a47e-e12ec7d3f8a0" />


---

## v1.11.0

### Environment
|                |         |
| -------------- | ------- |
| Cloud Provider | Oracle Cloud Infrastructure (OCI) |
| Machine | VM.DenseIO.E5.Flex |
| CPU Model | AMD EPYC 9J14 96-Core Processor |
| OS | Canonical-Ubuntu-24.04-2026.02.28-0 (6.17.0-1007-oracle) |
| Number of Nodes | 3 |
| Storage | SAMSUNG MZWLR7T6HBLA-00AU3 |

### FIO Parameters

| Metric    | Parameters |
| --------- | ---------- |
| IOPS      | bs=4K, iodepth=128, numjobs=8, norandommap=1 |
| Bandwidth | bs=128K, iodepth=16, numjobs=4 |
| Latency   | bs=4k, iodepth=1 |

### Baseline

The baseline performance is measured with local-path-provisioner.

|       | IOPS (k) | Throughput (MiB/s) | Latency (us) |
|-------|----------|--------------------|--------------|
| Read  | 1468     | 7115               | 79           |
| Write | 686      | 3895               | 24           |

### V1 and V2 Volume Performance

#### RWO Volume

<img width="960" alt="image" src="https://github.com/user-attachments/assets/4354ccb2-1746-4311-86f6-c9a6c4ef980c" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/49d61448-7d24-4899-a81c-a8f916aaf551" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/7fe56eab-1a64-4a0f-9959-ed79710d7b18" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/a1527cdc-e677-4672-8d3d-261efc08719d" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/f8dafa62-b9d4-4120-a783-967c4ed3793a" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/2b6d02fe-de84-419c-a531-e9caba6791b9" />

#### RWX Volume

Note: kbench Pod and share-manger Pod are on different nodes.

<img width="960" alt="image" src="https://github.com/user-attachments/assets/93cb8651-7aaa-4099-bbdd-381acf20f62b" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/564be56f-8981-4f29-9368-b17d151ce1bd" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/9b239ea5-198e-4400-aa02-821c963616a5" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/42fb73b8-778e-40b9-830d-fc7df2d2afa6" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/699642cb-1771-4a55-aaff-789ba58fe40f" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/8e0c576c-a5b1-4ff4-a47e-e12ec7d3f8a0" />


The complete benchmark data is available in this [spreadsheet](https://docs.google.com/spreadsheets/d/1efBRkwYoGeUSRcvrUgxcLmq654c48KOnVgvjJiZNB58/edit?gid=1869589488#gid=1869589488).

---

## v1.10.0

### Environment
|                |         |
| -------------- | ------- |
| Cloud provider | Equinix |
| Machine | m3.large.x86 |
| OS | Ubuntu 24.04 (6.8.0-87-generic) |
| Number of Nodes | 3 |
| Storage | 1 NVMe SSD (Micron_9300_MTFDHAL3T8TDP) |

### FIO Parameters

| Metric    | Parameters |
| --------- | ---------- |
| IOPS      | bs=4K, iodepth=128, numjobs=8, norandommap=1 |
| Bandwidth | bs=128K, iodepth=16, numjobs=4 |
| Latency   | bs=4k, iodepth=1 |


<img width="960" alt="image" src="https://github.com/user-attachments/assets/2d9078fb-51cd-4bfc-a521-513affde2c10" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/bdc2b099-f98e-4007-a303-8868f637e5d0" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/78a88859-1a17-4f0d-9a0d-83909a2b3243" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/51c8b0a5-36cb-4531-b24d-6e84eb796ddc" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/d1db3f0f-0cea-42e8-b7c7-1c9956e433f5" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/9274807d-b650-41ff-8b9a-5d707a2ce5be" />

---

## v1.9.0

### Environment
|                |         |
| -------------- | ------- |
| Cloud provider | Equinix |
| Machine | m3.large.x86 |
| OS | Ubuntu 24.04 (6.8.0-56-generic) |
| Number of Nodes | 3 |
| Storage | 1 NVMe SSD (Micron_9300_MTFDHAL3T8TDP) |


### FIO Parameters

| Metric    | Parameters |
| --------- | ---------- |
| IOPS      | bs=4K, iodepth=128, numjobs=8, norandommap=1 |
| Bandwidth | bs=128K, iodepth=16, numjobs=4 |
| Latency   | bs=4k, iodepth=1 |

### Results

<img width="960" alt="image" src="https://github.com/user-attachments/assets/2e088be1-3c03-4c5f-b774-db8be8099ed0" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/8b7442e7-598c-44fe-b466-14a38d80c722" />


<img width="960" alt="image" src="https://github.com/user-attachments/assets/94c279d9-b500-46e5-a376-adb6830f75b1" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/c9ec6a86-6105-41eb-9989-d8942f8e993a" />

<img width="960" alt="image" src="https://github.com/user-attachments/assets/6c42ed41-06a8-4345-8575-85847816bd85" />
<img width="960" alt="image" src="https://github.com/user-attachments/assets/e7224ad6-cbe8-460e-bcd0-7b520ec38e1f" />


> [!NOTE]
> In v1.9.0, the UBLK frontend uses a single I/O queue and disables zero-copy, with no option to adjust these settings. This limitation is the primary cause of the I/O performance bottleneck when using the UBLK frontend.


---

## v1.8.0

### Environment
|                |         |
| -------------- | ------- |
| Cloud provider | Equinix |
| Machine | m3.large.x86 |
| OS | Rocky Linux 9 (5.14.0-427.42.1.el9_4.x86_64) |
| Number of Nodes | 3 |
| Storage | 1 NVMe SSD ([Micron_9300_MTFDHAL3T8TDP](https://brochure.stebis.nl/Micron9300.pdf)) |


### FIO Parameters

| Metric    | Parameters |
| --------- | ---------- |
| IOPS      | bs=4K, iodepth=128, numjobs=8, norandommap=1 |
| Bandwidth | bs=128K, iodepth=16, numjobs=4 |
| Latency   | bs=4k, iodepth=1 |

### Results

<img width="936" alt="image" src="https://github.com/user-attachments/assets/546d5fdb-4f0a-4813-b5e4-fd603bfe96b9" />

<img width="1120" alt="image" src="https://github.com/user-attachments/assets/993ff92d-976e-42cc-92ca-ad22553ec77e" />
<img width="1116" alt="image" src="https://github.com/user-attachments/assets/f437443a-f206-4f3e-b505-5d4cbffae52a" />
<img width="1120" alt="image" src="https://github.com/user-attachments/assets/8f2b0432-9313-4e58-a732-aeb229098716" />

---

## v1.7.0

### Environment
|                |         |
| -------------- | ------- |
| Cloud provider | Equinix |
| Machine | m3.small.x86 |
| OS | Rocky Linux 9 (5.14.0-427.24.1.el9_4.x86_64) |
| Number of Nodes | 3 |
| Storage | 1 SATA SSD ([Micron_5300_MTFD](https://www.micron.com/products/storage/ssd/data-center-ssd/5400-sata-ssd)) |

### FIO Parameters

| Metric    | Parameters |
| --------- | ---------- |
| IOPS      | bs=4K, iodepth=128, numjobs=8, norandommap=1 |
| Bandwidth | bs=128K, iodepth=16, numjobs=4 |
| Latency   | bs=4k, iodepth=1 |


### Result

> [!Important]
> The `spdk_tgt` for the v2 data engine is currently running on a **single CPU core**, which is responsible for managing multiple I/O queues, leading to limited I/O performance compared to the v1 data engine as outlined in this report. Longhorn v1.8 will introduce two features aimed at optimizing computing resource usage for `spdk_tgt` to enhance I/O performance:
> - [Adjustable number of CPU cores for `spdk_tgt`](https://github.com/longhorn/longhorn/issues/8835)
> - [Dynamic Scheduler for `spdk_tgt`](https://github.com/longhorn/longhorn/issues/7064)
>
> The preliminary I/O performance results with 2 CPU cores are illustrated in the following figures.
> 
#### IOPS

** Higher is better
![image](https://github.com/user-attachments/assets/157813ea-731e-460c-b05c-893eb4bfdc02)

#### Bandwidth

** Higher is better
![image](https://github.com/user-attachments/assets/7de61b06-34ce-41cd-afc5-941e41dfcd87)


#### Latency

** Lower is better
![image](https://github.com/user-attachments/assets/dc360a56-fc80-4400-8262-78f75eba3735)


***

---

## v1.6.0
- Machine: Dallas/m3.small.x86
- OS: Rocky Linux 9 / 5.15.0
- Network throughput between nodes (tested by iperf over 60 seconds): 25.0 Gbits/sec

### RWO Volume

![image](https://github.com/longhorn/longhorn/assets/12527233/eb09e76d-2b3a-437f-88fd-9882230cc07e)


### RWX Volume

- share-manager Pod and workload Pod are not located on the same node

![image](https://github.com/user-attachments/assets/0a377355-ce9a-4de4-95ac-96b9e295e956)



***

## v1.5.0
- Machine: Japan/m3.small.x86
- OS: Ubuntu 22.04 / 5.15.0-33-generic
- Network throughput between nodes (tested by iperf over 60 seconds): 15.0 Gbits/sec

### RWO Volume
![image](https://github.com/longhorn/longhorn/assets/12527233/589128fd-4fb0-4553-9799-cd4bf13c57c9)

### RWX Volume

- share-manager Pod and workload Pod are not located on the same node

![image](https://github.com/longhorn/longhorn/assets/12527233/81947dd6-fde2-46bd-8940-cca0a7008c6a)



***



The baseline of the data disk was also measured using [rancher/local-path-provisioner](https://github.com/rancher/local-path-provisioner). 
The benchmarking results are in [Performance Investigation: kbench tab]

## V1.2.4 - v1.4
### RWO Volume
- Machine: Japan/m3.small.x86
- OS: Ubuntu 22.04 / 5.15.0-33-generic
- Network throughput between nodes (tested by iperf over 60 seconds): 15.0 Gbits/sec

![image](https://github.com/longhorn/longhorn/assets/12527233/0193ceea-9d4c-482b-8263-67a1b53cabd6)

### RWX Volume

- share-manager Pod and workload Pod are not located on the same node

![image](https://github.com/longhorn/longhorn/assets/12527233/50d243dd-98b7-44a3-99ce-9ea06f27e28d)

***

# Reference
* https://github.com/longhorn/longhorn/issues/4002
* https://github.com/longhorn/longhorn/issues/3665

