

It is possible to run `longhorn-engine` without docker or kubernetes.  This may be useful for developers trying to isolate issues.

## Building without docker

It is possible to use `longhorn-engine` without using the Makefile which invokes docker, by just running this in the source directory:

````
go build
````

This will make a file called `longhorn-engine` in the root directory.

## Prerequisites

One of the things that the docker image made by the Makefile has is a custom version of `tgt` which supports longhorn block storage.  The docker image builds a debian package for the custom `tgt` and installs in the image.  We need to build this `tgt` and use it instead of any `tgt` that is on the system that we want to run the controller on.

### liblonghorn

First we need to build `liblonghorn` and install it so that the custom `tgt` can use it.

````
git clone https://github.com/rancher/liblonghorn
cd liblonghorn
make
sudo make install
````

### tgt

Then we need to build `tgt`.

````
git clone https://github.com/rancher/tgt
cd tgt
make
````

I didn't install `tgt`; later, I just add it to my `$PATH` when running `longhorn-engine`.  It is also possible to build the debian package and install that. 

## Running longhorn-engine

In my example, I'm running longhorn-engine for a 2GiB volume with two replicas.  I'm running the replicas and controller on the same system.  I ran these commands in screen; they all run in the foreground.   

### Replicas
To run the first replica:
````
mkdir replica1
./longhorn-engine replica --listen 127.0.0.1:4001 --size 2g ~/src/longhorn-engine/replica1/
````

The second replica:
````
mkdir replica2
./longhorn-engine replica --listen 127.0.0.1:5001 --size 2g ~/src/longhorn-engine/replica2/
````

### Controller
The controller process expects /host/proc to exist.  Also, it will execute `tgtd` if it isn't running;  I put the path to `tgtd` from the `tgt` that we build earlier in my `$PATH` so that `longhorn-engine` will execute that version.

````
sudo -s
ln -s / /host
export PATH=$PATH:$HOME/src/tgt/usr
./longhorn-engine controller --frontend tgt-blockdev --replica tcp://127.0.0.1:4001 --replica tcp://127.0.0.1:5001 local-vol
````

### Usage
If everything worked, we can now format and use the volume.

````
sudo -s 
mkfs.ext4 /dev/longhorn/local-vol
mount /dev/longhorn/local-vol /mnt
````

