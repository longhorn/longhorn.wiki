The investigation is a comparison report between 4 candidates:
1. ISCSI + v1 volume
2. UBLK + v1 engine
3. NVMe-oF + v2 engine
4. UBLK + v2 engine

The metrics that we will compare are:
1. [IO Performance](#IO-Performance)
2. [CPU and RAM consumption](#CPU-and-RAM-consumption)
3. [The possible bottleneck of each candidate](#Possible-Bottleneck)
4. [Suitable real-world use-case](#Suitable-Real-world-Use-case) (e.g., small machine/big machine, new kernel/popular kernel)

Related GitHub ticket https://github.com/longhorn/longhorn/issues/9552

## Cluster Setup
* Longhorn version `v1.7.1`
* Kubernetes version `v1.30.4+rke2r1`
* Node spec:
  * Single node cluster
  * Equinix metal machine [m3.large.x86](https://deploy.equinix.com/product/servers/m3-large/)
  * 64 vCPUs
  * 256 GiB RAM
  * OS: `Ubuntu 24.04 LTS`
  * Kernel version: `6.8.0-36-generic`
* Disk spec:
  * `Micron_9300_MTFDHAL3T8TDP`

## Testing Method
We use [kbench](https://github.com/longhorn/kbench) tool with a few customized parameters:
| Parameter| Default value | Customized value | Reason |
|---------------|----------------|----------------|----------------|
| ramp_time  | 5s   | 10s   | Make the result number more stable |
| runtime  | 20s   | 60s   | Make the result number more stable |
|group_reporting| empty | 1 | Run the fio with multiple jobs to push the disk to its max limit. Need this parameter to group the result of the jobs |
| test size  | 10GiB   | 200GiB   | To avoid caching effect |
| bandwidth iodepth  | 64   | 16   | Bandwidth seems to peak at 16 queue depth for `NVMe-oF` front end. We don't understand why yet |

Besides these parameters, we are going to adjust the following parameters dynamically for each candidate to find the max performance of the candidate:
* `numjobs`: can vary from 1 to 40. This will be mentioned in each test case
* `cpus_allowed`: specify which CPUs fio jobs are allowed to run on. This will be mentioned when turned on in a test case

Finally, we are testing fio directly on the block device to bypass possible filesystem effects. The block device is prefilled with data to avoid the spare file initial write penalty. For example, prefilling with this command `sudo dd if=/dev/zero of=/dev/sdc bs=1M count=256000`

## IO Performance
![Screenshot from 2024-10-28 18-37-53](https://github.com/user-attachments/assets/3bc613a7-240d-4227-bf38-a628ab4fa7cd)

**Comments:**
1. There is a big performance increase from `ISCSI + v1 volume` to `UBLK + v1 engine`:
   * 4x IOPs
   * 3x sequential read bandwidth 
   * 13x sequential write bandwidth 
   * Latency cut by around 80 us
1. There is a big performance increase from `UBLK + v1 volume` to `NVMe-oF + v2 engine` except for the bandwidth:
   * The write bandwidth reaches the native disk capability so it is expected that there is little difference
   * The read bandwidth of `NVMe-oF + v2 engine` is capped around 2321 MiB/s might be due to the potential bottleneck explained in [section below](#v2-engine) 
1. Generally, `UBLK + v2 engine` has better performance than `NVMe-oF + v2 engine` by up to 37% in some metrics

## CPU and RAM Consumption

![image](https://github.com/user-attachments/assets/ee547242-bd19-4309-9f80-f8deb0e07860)

**Comments:**
1. `UBLK + v1 engine` is more CPU efficient than `ISCSI + v1 volume`
   * RAM consumption are about the same
   * CPU per IO of `ISCSI + v1 volume` is 2x of `UBLK + v1 engine`
   * CPU per write MiB/s of `ISCSI + v1 volume` is 2x of `UBLK + v1 engine`
   * CPU per read MiB/s of `ISCSI + v1 volume` is 4x of `UBLK + v1 engine`
1. `v2 engine` candidates use more RAM than `v1 engine` due to a requirement of fixed initial allocated memory.
1. `v2 engine` candidates always consume 4 CPUs even if there is no IOs due to polling design and the fact that we set CPU mask `0x0F` 
1. When pushing Longhorn volumes to their maximum capability, `v2 engine` candidates have much cheaper CPU per IO and cheaper CPU per MiB/s bandwidth 
1. `UBLK + v2 engine` candidate uses slightly less RAM than `NVMe-oF + v2 engine` candidate

## Possible Bottleneck 
### ISCSI + v1 volume
* The ISCSI + TGTD frontend has severe bottleneck for IOPs and write bandwidth. See more details at https://github.com/longhorn/longhorn/issues/3037#issuecomment-2221946094
* Even though `scsi-mq` is already enabled, looks like Longhorn device only have 1 software queue. It seems that we would have to run multiple `TGTD` and use multipath on the `ISCSI` initiator side if we want to increase this. Too complicated 

### UBLK + v1 volume
* Looks like the bottleneck is in the engine process. It is doing too many memory copies and buffer allocation. We should investigate how to reduce these operations

### v2 engine
The bottleneck seems to be the NVMe-oF layer inside Longhorn `v2 engine` stack. When exporting a `bdev` target and connecting to it on the same spdk server. It seems that the NVME initiator and target are competing for the same CPU pool which leads to performance drop. Ref https://github.com/spdk/spdk/issues/3540#issuecomment-2377639576

We did an experiment increasing the number of NVMe-oF layers to verify this theory:
* [Setup D1](https://github.com/PhanLe1010/workspace/blob/master/longhorn-v2-perf/test-setup/setup-d1.sh) : 2 layers
* [Setup D1-2](https://github.com/PhanLe1010/workspace/blob/master/longhorn-v2-perf/test-setup/setup-d1-2.sh): 3 layers
* [Setup D1-3](https://github.com/PhanLe1010/workspace/blob/master/longhorn-v2-perf/test-setup/setup-d1-3.sh): 4 layers
* [Setup D1-4](https://github.com/PhanLe1010/workspace/blob/master/longhorn-v2-perf/test-setup/setup-d1-4.sh): 10 layers

![image](https://github.com/user-attachments/assets/33ddecb7-e1e2-4745-acf0-1ff711c18a43)

The data agrees with our theory that NVMe-oF layers introduce perf drop. More specifically:
* Each additional NVMe-oF layer introduces 30% IOPs/Bandwidth drop
* Each additional NVMe-oF layer introduces 30us more latency

Another experiment on `null bdev` also agrees with this theory 
![image](https://github.com/user-attachments/assets/837d0267-0f77-4cb6-9996-36ba05a1a1dd)


* The behavior is pretty similar to the real disk case: It agrees with our theory that NVMe-oF layers introduce perf drop
* Notice that the actual number on `null bdev` is pretty close to the actual number on the real disk tests when the number of NVMe-oF layers are the same. Because `null bdev` cannot be the bottleneck of the flow, it must be the NVMe-oF layer

## Suitable Real-world Use-case
### ISCSI + v1 volume
* Seems to be suitable for edge use-case in which the machines don't have a lot of cores to play with because by default it consume minimal CPU and RAM when there is no IO or small IO load
* Old kernel/OS version due to the popularity of ISCSI stack

### UBLK + v1 volume
* Seems to be suitable for edge use-case in which the machines don't have a lot of cores to play with because by default it consume minimal CPU and RAM when there is no IO or small IO load
* Require kernel >= 6.0 which limits the possible environments 

### NVMe-oF + v2 engine
* Suitable for fast machines with more CPUs and fast SSDs


### UBLK + v2 engine
* Best candidate if users want to achieve maximum IO performance
* Suitable for fast machines with more CPUs and fast SSDs
* Require kernel >= 6.0 which limits the possible environments 

## Additional Tests
We did some further tests to test the capability of `NVMe-oF` front end vs `UBLK` front end on top of the `null bdev`
![image](https://github.com/user-attachments/assets/1105fccc-d711-4831-b106-167ddc1c85be)

**Comments:**
* `UBLK` front end blows the `NVMe-oF` front end out of the water. Perf increases by upto 500% in some metrics reaching 5.5 million IOPs and 75.9 GiB/s bandwidth
* It means UBLK is a bit more future proof. When user have faster and faster NVME disk, UBLK front end can keep up with it and not become a bottleneck of the stack

