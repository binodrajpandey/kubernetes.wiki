- Secret is the Kubernetes object that contains the small amount of sensitive data which includes password, keys or a token.
- It reduces the risk of exposure of confidential information.
- Created outside of pods.
- Once created, can be used on any pods in any number of times.
- Stored inside etcd database in Kubernetes master.
- Maximum size of the secret is 1 MB
- It is sent to target nodes instead of the broadcast to all the node.

There are 2 ways to inject the secret inside the pod.
1. Mount secret as Volumes
2. By environment variable


The Secret contains two maps: data and stringData. The data field is used to store arbitrary data, encoded using base64. The stringData field is provided for convenience, and allows you to provide secret data as unencoded strings.