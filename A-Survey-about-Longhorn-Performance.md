The survey is a comparison report between 4 candidates:
1. ISCSI + v1 volume
2. UBLK + v1 engine
3. NVMe-oF + v2 engine
4. UBLK + v2 engine

The metrics that we will compare are:
1. IO Performance
2. CPU/RAM consumption consumption
3. Suitable real-world use-case (e.g., small machine/big machine, new kernel/popular kernel)
4. The possible bottleneck of each candidate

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
| bandwidth iodepth  | 64   | 16   | Bandwidth seems to peak at 16 queue depth for NVMe-oF front end. We don't understand why yet |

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
   * The read bandwidth of `NVMe-oF + v2 engine` is capped around 2321 MiB/s might be due to the potential bottleneck explained in below section. TOTO insert link here
1. Generally, `UBLK + v2 engine` has better performance than `NVMe-oF + v2 engine` by up to 37% in some metrics

## CPU/RAM Consumption

![image](https://github.com/user-attachments/assets/4dbf845a-3134-4de8-b9b5-e509f6bb38c7)

**Comments:**
1. There is a big performance increase from `ISCSI + v1 volume` to `UBLK + v1 engine`:
   * 
1. There is a big performance increase from `UBLK + v1 volume` to `NVMe-oF + v2 engine` except for the bandwidth:
   * section. TOTO insert link here
1. Generally, `UBLK + v2 engine` has better performance than `NVMe-oF + v2 engine` by up to 37% in some metrics

## Suitable Real-world Use-case
## Possible Bottleneck

## Conclusion
