# Contents

* [Overview and scope](#overview-and-scope)
* [# Application protocol dependent behavior](#application-protocol-dependent-behavior)
  * [TCP keepalives](#tcp-keepalives)
    * [longhorn-engine dataconn](#longhorn-engine-dataconn)
    * [gRPC](#tcp-keepalives-grpc)
  * [Dial timeouts](#dial-timeouts)
    * [gRPC](#dial-timeouts-grpc)

# Overview and scope

Longhorn v1 components use a number of different application layer protocols to communicate with each other. These application layer protocols generally operate on top of TCP at the transport layer. Almost all userspace code for these connections is implemented in Go standard or custom libraries.

Application layer examples:

* HTTP
  * Longhorn UI -> longhorn-manager
* gRPC (on top of HTTP/2)
  * longhorn-manager -> instance-manager
  * longhorn-manager -> instance-manager -> longhorn-engine (via proxy)
  * longhorn-engine (controller) -> longhorn-engine (replica) (control)
* Custom/dataconn
  * longhorn-engine (controller) -> longhorn-engine (replica) (data)

When a server is not available at dial time, an attempt to connect may time out. When a server was available at dial time but becomes unavailable later, the connection may (or may not) eventually close. This behavior is controlled by a number of different timeouts at the Go library and OS layers and is heavily dependent on which components are in communication, what application protocol they are using, when the connection disruption occurs, and what kind of disruption it is.

This document explores SOME connection disruption behaviors with a focus on questions raised in https://github.com/longhorn/longhorn/issues/8711.

# Application protocol dependent behavior

## TCP keepalives

https://tldp.org/HOWTO/TCP-Keepalive-HOWTO/overview.html

Once a TCP connection has already been established, neither the server nor the client necessarily need to send data to maintain the connection. Both sides simply remember the connection details. If either the client or the server unexpectedly disappears (its server is non-gracefully shut down or a network partition occurs), the other half of the connection does not notice by default. TCP keepalives are a mechanism by which the client, the server, or both occasionally sends a message on the connection. Failure to receive a response allows the sender to recognize the connection as faulty.

Different OS distributions may establish different TCP keepalive related default values. The example in https://tldp.org/HOWTO/TCP-Keepalive-HOWTO/usingkeepalive.html suggests a server or client should send a first keepalive probe 7200 s (2 h) after the last message, and it should send a total of 9 such probes 75 s apart. This means a client or server usually shouldn't notice a dead connection for 7800 s (1 h 10 min).

### longhorn-engine dataconn

When a longhorn-engine controller establishes a dataconn connection to a longhorn-engine replica, the following code is executed. In both cases, the default TCP_KEEPINTVL and TCP_KEEPIDLE values of 15 s from the Go TCP socket library are used, along with the default value  of 9 for /proc/sys/net/ipv4/tcp_keepalive_probes from above. So, if ONLY the dataconn traffic between a controller and a replica is disrupted, it can take 15 s + (9 * 15 s) = 150 s for either side to notice.

#### Client (controller)

net.Dial(string(dataServerProtocol), address) (no timeout)
https://github.com/longhorn/longhorn-engine/blob/97f71b3518b7e6a879dbb2012a880d2ffe41178d/pkg/backend/remote/remote.go#L432  
...  
newTCPConn(fd, sd.Dialer.KeepAlive, testHookSetKeepAlive), nil

Defaults to 15 s for TCP_KEEPINTVL and TCP_KEEPIDLE.
https://github.com/golang/go/blob/355711821eea51c6456a31ab61d0dc2e9db034f7/src/net/tcpsock.go#L289-L308

#### Server (replica)

l.AcceptTCP()
https://github.com/longhorn/longhorn-engine/blob/97f71b3518b7e6a879dbb2012a880d2ffe41178d/pkg/replica/rpc/dataserver.go#L51  
...  
newTCPConn(fd, ln.lc.KeepAlive, nil), nil

Defaults to 15 s for TCP_KEEPINTVL and TCP_KEEPIDLE.
https://github.com/golang/go/blob/355711821eea51c6456a31ab61d0dc2e9db034f7/src/net/tcpsock.go#L289-L308  

#### Experimental verification

1. Completely disable the engine ping mechanism as in https://github.com/ejweber/longhorn-engine/tree/8711-remove-ping to prevent failed pings from crashing replicas/engines.
1. Within the instance-manager of an engine, monitor TCP connections with the instance-manager o replf a replica.
1. Within the instance-manager of an engine, drop all only outgoing traffic to the replica's dataconn port.
1. Check behavior.

```
instance-manager-ea5f8778d6c99e747289ff09c322d75a:/ # while true; date; do ss -no dst 10.42.4.194; sleep 1; done
Tue Jul 16 20:00:31 UTC 2024
Netid     State     Recv-Q      Send-Q           Local Address:Port            Peer Address:Port      Process                        
tcp       ESTAB     0           0                  10.42.3.210:52560            10.42.4.194:10001      timer:(keepalive,14sec,0)     
tcp       ESTAB     0           0                  10.42.3.210:52554            10.42.4.194:10001      timer:(keepalive,14sec,0)
...

instance-manager-ea5f8778d6c99e747289ff09c322d75a:/ # date; iptables -A OUTPUT -p tcp -d 10.42.4.194 --dport 10001 -j DROP
Tue Jul 16 20:00:32 UTC 2024

instance-manager-ea5f8778d6c99e747289ff09c322d75a:/ # while true; date; do ss -no dst 10.42.4.194; sleep 1; done
...
Tue Jul 16 20:00:46 UTC 2024
Netid     State     Recv-Q      Send-Q           Local Address:Port            Peer Address:Port      Process                        
tcp       ESTAB     0           0                  10.42.3.210:52560            10.42.4.194:10001      timer:(keepalive,14sec,1)     
tcp       ESTAB     0           0                  10.42.3.210:52554            10.42.4.194:10001      timer:(keepalive,14sec,1)
...
Tue Jul 16 20:01:01 UTC 2024
Netid     State     Recv-Q      Send-Q           Local Address:Port            Peer Address:Port      Process                        
tcp       ESTAB     0           0                  10.42.3.210:52560            10.42.4.194:10001      timer:(keepalive,14sec,2)     
tcp       ESTAB     0           0                  10.42.3.210:52554            10.42.4.194:10001      timer:(keepalive,14sec,2)
...
Tue Jul 16 20:03:01 UTC 2024
Netid     State     Recv-Q      Send-Q           Local Address:Port            Peer Address:Port      Process                        
tcp       ESTAB     0           0                  10.42.3.210:52560            10.42.4.194:10001      timer:(keepalive,248ms,9)     
tcp       ESTAB     0           0                  10.42.3.210:52554            10.42.4.194:10001      timer:(keepalive,248ms,9)     
Tue Jul 16 20:03:02 UTC 2024
Netid        State        Recv-Q        Send-Q               Local Address:Port               Peer Address:Port       Process
```

- At 20:00:32, the traffic starts to be dropped.
- At 20:00:46, the first TCP keepalive is sent.
- At 20:03:01, the last TCP keepalive is sent.
- At 20:03:02, the connection is closed. A total of 150 s passed between the connection disruption and the connection timeout.

Note: Without the engine ping mechanism, this doesn't actually lead to replica failure. The replica isn't marked as failed until an I/O is attempted.

### gRPC <a name="tcp-keepalives-grpc">

The grpc-go maintainers intentionally disabled TCP keepalives by default.

https://github.com/longhorn/longhorn-engine/blob/97f71b3518b7e6a879dbb2012a880d2ffe41178d/vendor/google.golang.org/grpc/internal/tcp_keepalive_unix.go#L30-L54

It is certainly possible to enabled TCP keepalives for Go gRPC services (and this is already done for certain Longhorn component interactions), but it must be done explicitly.

## Dial timeouts

https://medium.com/@avocadi/tcp-syn-retries-f30756ec7c55

The number of times a TCP client can retry handshake initiation with a server is governed by /proc/sys/net/ipv4/tcp_syn_retries. In many OS distributions, it is set to 6. Each attempt waits double the time of the previous attempt before failing. Experimentally, the first attempt waits 1 s. This behavior appears to be governed by https://github.com/torvalds/linux/blob/dc1c8034e31b14a2e5e212104ec508aec44ce1b9/include/net/tcp.h#L152. This means a connection attempt COULD take 1 s + 2 s + 4 s + 8 s + 16 s + 32 s = 63 s to fail.

### gRPC <a name="dial-timeouts-grpc">

The default grpc-go dialer does NOT wait 63 s to return a failure when dialing. There is a connection backoff mechanism that is a bit difficult (so far) to understand.

https://github.com/grpc/grpc/blob/master/doc/connection-backoff.md

Experimentally, new connections gRPC connections from a longhorn-engine controller to a longhorn-engine replica tend to fail in 20 s. This seems to be mostly dependent on the value of `minConnectTimeout`, which is set to 20 s in the vendored version of the grpc-go library used by longhorn-engine.

https://github.com/longhorn/longhorn-engine/blob/8d600a74f8718869cc6c9dcd30fca62ea9ed235d/vendor/google.golang.org/grpc/clientconn.go#L54-L57

#### Experimental verification

1. Completely disable the engine ping mechanism as in https://github.com/ejweber/longhorn-engine/tree/8711-remove-ping to prevent failed pings from crashing replicas/engines.
1. Within the instance-manager of an engine, monitor TCP connections with the instance-manager o replf a replica.
1. Within the instance-manager of an engine, drop all outgoing traffic to the replica.
1. Check behavior.

```
instance-manager-ea5f8778d6c99e747289ff09c322d75a:/ # while true; date; do ss -no dst 10.42.4.194; sleep 1; done
Tue Jul 16 20:14:38 UTC 2024
Netid     State     Recv-Q      Send-Q           Local Address:Port            Peer Address:Port      Process                        
tcp       ESTAB     0           0                  10.42.3.210:49158            10.42.4.194:10001      timer:(keepalive,13sec,0)     
tcp       ESTAB     0           0                  10.42.3.210:49174            10.42.4.194:10001      timer:(keepalive,13sec,0)
...  

instance-manager-ea5f8778d6c99e747289ff09c322d75a:/ # date; iptables -A OUTPUT -p tcp -d 10.42.4.194 -j DROP
Tue Jul 16 20:14:39 UTC 2024

instance-manager-ea5f8778d6c99e747289ff09c322d75a:/ # date; iptables -A OUTPUT -p tcp -d 10.42.4.194 -j DROP
...
Tue Jul 16 20:14:43 UTC 2024
Netid     State        Recv-Q     Send-Q         Local Address:Port          Peer Address:Port      Process                          
tcp       ESTAB        0          0                10.42.3.210:49158          10.42.4.194:10001      timer:(keepalive,9.788ms,0)     
tcp       ESTAB        0          0                10.42.3.210:49174          10.42.4.194:10001      timer:(keepalive,9.788ms,0)     
tcp       SYN-SENT     0          1                10.42.3.210:53846          10.42.4.194:10000      timer:(on,704ms,0)   
...
Tue Jul 16 20:15:02 UTC 2024
Netid     State        Recv-Q     Send-Q         Local Address:Port          Peer Address:Port      Process                          
tcp       ESTAB        0          0                10.42.3.210:49158          10.42.4.194:10001      timer:(keepalive,5.576ms,1)     
tcp       ESTAB        0          0                10.42.3.210:49174          10.42.4.194:10001      timer:(keepalive,5.576ms,1)     
tcp       SYN-SENT     0          1                10.42.3.210:53846          10.42.4.194:10000      timer:(on,11sec,4)
Tue Jul 16 20:15:03 UTC 2024
Netid     State        Recv-Q     Send-Q         Local Address:Port          Peer Address:Port      Process                          
tcp       ESTAB        0          0                10.42.3.210:49158          10.42.4.194:10001      timer:(keepalive,4.552ms,1)     
tcp       ESTAB        0          0                10.42.3.210:49174          10.42.4.194:10001      timer:(keepalive,4.552ms,1)     
tcp       SYN-SENT     0          1                10.42.3.210:37702          10.42.4.194:10002      timer:(on,412ms,0)
...
Tue Jul 16 20:15:21 UTC 2024
Netid     State        Recv-Q     Send-Q         Local Address:Port          Peer Address:Port      Process                          
tcp       ESTAB        0          0                10.42.3.210:49158          10.42.4.194:10001      timer:(keepalive,1.244ms,2)     
tcp       ESTAB        0          0                10.42.3.210:49174          10.42.4.194:10001      timer:(keepalive,1.244ms,2)     
tcp       SYN-SENT     0          1                10.42.3.210:37702          10.42.4.194:10002      timer:(on,12sec,4)              
Tue Jul 16 20:15:22 UTC 2024
Netid     State     Recv-Q      Send-Q           Local Address:Port            Peer Address:Port      Process                        
tcp       ESTAB     0           0                  10.42.3.210:49158            10.42.4.194:10001      timer:(keepalive,236ms,2)     
tcp       ESTAB     0           0                  10.42.3.210:49174            10.42.4.194:10001      timer:(keepalive,236ms,2)
Tue Jul 16 20:15:23 UTC 2024
Netid     State          Recv-Q     Send-Q         Local Address:Port          Peer Address:Port      Process                        
tcp       SYN-SENT       0          1                10.42.3.210:57084          10.42.4.194:10002      timer:(on,136ms,0)            
tcp       CLOSE-WAIT     0          0                10.42.3.210:49158          10.42.4.194:10001      timer:(keepalive,14sec,0)     
tcp       CLOSE-WAIT     0          0                10.42.3.210:49174          10.42.4.194:10001      timer:(keepalive,14sec,0)
```

- At 20:14:43, a connection attempt begins from the engine to the replica's gRPC port (10000).
- At 20:15:02, we see the last evidence of that connection. Note that is still has 11 s left on the fifth attempt. The OS connection timeout is not the reason for the failure.
- At 20:15:03, a connection attempt begins from the engine to the replica's sync service gRPC port (10002).
- At 20:15:02, we see the last evidence of that connection. Note that is still has 12 s left on the fifth attempt. The OS connection timeout is not the reason for the failure.

The first connection attempt actually originates in longhorn-manager. The engine monitor there syncs every five seconds. When it does, it kicks off the following chain:

engine controller refresh -> SnapshotList -> instance manager GetSnapshotsInfo -> getNonBackingDisks -> GetReplica -> replica ReplicaGet (cannot establish a connection in 20 s)

This failure only results in an `engine.Status.SnapshotsError` being set on the engine CR: https://github.com/longhorn/longhorn-manager/blob/7e0957a220c4718c3280ac3ee67dd22a9a8dcd1b/controller/engine_controller.go#L969.

The second connection attempt also originates in longhorn-manager. Later in the engine monitor sync, a different chain is kicked off:

engine controller refresh -> SnapshotPurgeStatus -> instance manager SnapshotPurgeStatus -> PurgeSnapshotStatus -> replica SnapshotPurgeStatus (cannot establish a connection in 20 s)

This failure results in the `engine.Status.PurgeStatus[replica].Error` being set. Eventually, this leads to the volume controller setting the replica to failed.

* https://github.com/longhorn/longhorn-manager/blob/7e0957a220c4718c3280ac3ee67dd22a9a8dcd1b/controller/engine_controller.go#L1074
* https://github.com/longhorn/longhorn-manager/blob/7e0957a220c4718c3280ac3ee67dd22a9a8dcd1b/controller/volume_controller.go#L727-L729

