In order to deploy Longhorn on multiple hosts, you must access to an etcd server and a NFS server.

In the following steps, we will refer to the IP of etcd server as _[etcd_ip]_, IP of NFS server as _[nfs_ip]_, the directory for storing backups on the NFS server as _[nfs_path]_.
 
#### 1. On all hosts, enable Docker engine [swarm mode](https://docs.docker.com/engine/swarm/swarm-mode/). 
#### 2. On the first host, create an attachable overlay network called `longhorn-net`:
```
docker network create --attachable -d overlay longhorn-net
```
#### 3. Test the connectivity to etcd server inside the `longhorn-net` network, replace the _[etcd_ip]_ accordingly.
```
docker run --rm --net longhorn-net rancher/longhorn-manager curl http://[etcd_ip]:2379/v2/stats/leader
```
Make sure we see an output like `{"leader":"1baabbaa70b63cdf","followers":...}` and do not get stuck or a 404 error.

#### 4. Run Longhorn deploy scripts on every host, replace the _[etcd_ip]_ accordingly:
```
git clone https://github.com/rancher/longhorn
cd longhorn/deploy
./longhorn-deploy-node.sh -e [etcd_ip] -n longhorn-net
```
The script will produce output like this
```
Longhorn is up at port 8080
```
You can now access Longhorn UI on any host in the cluster: `http://<host_ip>:8080`.

#### 5. Check the connectivity to NFS server from the `longhorn-net` network, replace _[nfs_ip]_ and _[nfs_path]_ accordingly:
```
docker run --rm --net longhorn-net --privileged rancher/longhorn-manager /bin/bash -c "mount -t nfs4 [nfs_ip]:[nfs_path] /mnt && umount /mnt"
```
Make sure you do not see error here. If the command returns quietly, everything is fine.

After confirming connectivity, you can set `Backup Target` to `nfs://[nfs_ip]:[nfs_path]` in the Longhorn UI.

