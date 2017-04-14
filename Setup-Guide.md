# Requirement:
1. Docker 17.03, Ubuntu 16.04
2. `iscsiadm` executable on the host.

# Single node environment set up:
Setup Longhorn for an environment contains only one node is simple:
```
git clone https://github.com/rancher/longhorn
cd longhorn/deploy
./longhorn-setup-single-node-env.sh
```
The script will setup the etcd server, longhorn-manager, and longhorn-ui automatically on the host for you.

After the script completes, it produces output like this
```
Longhorn is up at port 8080
```
Congratulation! Now you have one Longhorn node running.
You can use `http://<host_ip>:8080` to access the Longhorn UI.

[Optional]Longhorn's backup feature requires an NFS server or S3 endpoint. You can setup a simple NFS server on the same host and use that to test Longhorn's backup feature.

Make sure you have `nfs-kernel-server` package installed on the host.
```
cd longhorn/deploy
./deploy-example-nfs.sh
```
This NFS server won't save any data after you delete the container. It's for development/testing only.
After this script completes, you will see:
```
Use the following URL as the Backup Target in the Longhorn:
nfs://10.0.0.5:/opt/backupstore
```
Open Longhorn UI, go to `Setting`, fill the `Backup Target` field with the URL above, click `Save`. Now you should able to use the backup feature of Longhorn.

# Multinode Longhorn setup:
In order to deploy Longhorn for multiple nodes, you must have an etcd server deployment and a NFS server ready as well.

In the following steps, we will refer to the IP of etcd server as _etcd_ip_, IP of NFS server as _nfs_ip_, the directory you're going to use for backups in NFS server as _backupstore_path_.
 
#### 1. Enable Docker Engine [swarm mode](https://docs.docker.com/engine/swarm/swarm-mode/). 
#### 2. On the first node, create an attachable overlay network called `longhorn-net`:
```
docker network create --attachable -d overlay longhorn-net
```
#### 3. Check the connectivity to etcd server in the network.
#### 4. Run Longhorn deploy scripts on every nodes, replace the `[etcd_ip]` accordingly:
```
git clone https://github.com/rancher/longhorn
cd longhorn/deploy
./longhorn-deploy-node.sh -e [etcd_ip] -n longhorn-net
```
After it successes, it will have output like this
```
Longhorn is up at port 8080
```
Congratulation! Now you have one Longhorn node running.
Now check it by using `http://<host_ip>:8080` to access the Longhorn UI.
#### 5. Check the connectivity to NFS server in the network.
After confirm the connectivity, you can use `nfs://<nfs_ip>:<backupstore_path>` as `Backup Target` in the Longhorn setting, to enable the backup feature.
