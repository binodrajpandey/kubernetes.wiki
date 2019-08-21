- ensures that a specified number of pods are running at any time.
- new pods are created in case pods get failed, deleted or terminated.
- Replication Controller and pods are associated with labels.

### Advantage
1. High availability
- Suppose we have one pod and it dies, it will be recreated by RC.
- Suppose you have 2 different pods of the same instance in two different nodes and if one node dies, then there will be two pods in the alive node to ensure that there are exactly 2 pods.
2. Load Balancing
- Traffic will be distributed equally among all the application instances that serve user request the earliest possible. ie. better performance.
- Let's suppose you deploy one instance of your web app in EKS Cluster when the number of users increases you need to increase replicas to 3 in the spec section of replication file. Now, if the resources like CPU, RAM or discs go run out, New node will spin out and if you increase replicas from 3 to 4 it will have a new instance in the new node.

<b> How to scale???</b>

`kubectl scale rc nginx-rc --replicas=5`

Now delete replication controller

`kubectl delete -f nginx-rc.yaml` #deletes everything that it had created

<b> Replication Controller is old and is replaced by ReplicaSet <b>

