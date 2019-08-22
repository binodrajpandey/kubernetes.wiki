- A service account provides an identity for processes that run in a Pod.
- When you access the cluster (for example, using kubectl), you are authenticated by the apiserver as a particular User Account (currently this is usually admin, unless your cluster administrator has customized your cluster). Processes in containers inside pods can also contact the apiserver. When they do, they are authenticated as a particular Service Account (for example, default).

```
apiVersion: v1
kind: ServiceAccount
metadata:
  name: rabbitmq
```
In order to list the service account in eai namespaces. Hit following commands

`kubectl get serviceaccount -n eai`