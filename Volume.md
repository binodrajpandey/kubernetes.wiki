Why do we need storage volume?
- Initially, Containers are designed to run stateless that means it will not store any data. They will execute a process and go off. But now, people are using containers for running stateful application for storing data such as databases. For this, we have a few questions to think about.
 1. How can data persist throughout the life cycle of the pod?
 2. What happens to data when pod dies?
 3. How can multiple containers running inside the same pod share the same data?
To address those, we need volumes which makes pod stateful.

Volume Types
 1. Ephemeral: same life cycle as that of the pod
 2. Durable: This volume get created when the pod is created but data is persisted inside the volume even after 
    the pod dies.

### emptyDir
- get created when the pod is assigned to the node
- stays as long as the pod is running
- when dies, or removed from the worker node, emptyDir volume gets deleted and data wiped off.

### hostPath
- mounts a file or a directory or host node's filesystem in to your pod.
- data inside hostPath volume remains even after the pod is terminated
- similar to docker volume
- Host issues might cause the problem to hostPath
- hostPath volumes are only suitable for development and testing. Don't use until you need it specifically
-  In local clusters, the default StorageClass uses the hostPath provisioner. With hostPath volumes, your data 
   lives in /tmp on the node the Pod is scheduled onto and does not move between nodes. If a Pod dies and gets 
   scheduled to another node in the cluster, or the node is rebooted, the data is lost.

