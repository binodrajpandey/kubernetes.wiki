1. View Config file
```
$ kubectl config view
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://EB7C9F6574B11481D7221F49996DD5B4.yl4.ap-northeast-1.eks.amazonaws.com
  name: arn:aws:eks:ap-northeast-1:351540792571:cluster/dev-eks-cluster
contexts:
- context:
    cluster: arn:aws:eks:ap-northeast-1:351540792571:cluster/dev-eks-cluster
    user: arn:aws:eks:ap-northeast-1:351540792571:cluster/dev-eks-cluster
  name: arn:aws:eks:ap-northeast-1:351540792571:cluster/dev-eks-cluster
current-context: arn:aws:eks:ap-northeast-1:351540792571:cluster/dev-eks-cluster
kind: Config
preferences: {}
users:
- name: arn:aws:eks:ap-northeast-1:351540792571:cluster/dev-eks-cluster
  user:
    exec:
      apiVersion: client.authentication.k8s.io/v1alpha1
      args:
      - token
      - -i
      - dev-eks-cluster
      command: aws-iam-authenticator
      env: null
```
2. View Current Context
```
$ kubectl config current-context
arn:aws:eks:ap-northeast-1:351540792571:cluster/dev-eks-cluster
```
3. Set Context
```
$ kubectl config set-context eai --namespace=eai --cluster=arn:aws:eks:ap-northeast-1:351540792571:cluster/dev-eks-cluster --user=arn:aws:eks:ap-northeast-1:351540792571:cluster/dev-eks-cluster
Context "eai" created.
```
4. Use created context
```
$ kubectl config use-context eai
Switched to context "eai".
```
Now we are on the context named <b>eai</b> which is associated with eai namespace.

5. View the resources
```
$ kubectl get pods
NAME                          READY   STATUS    RESTARTS   AGE
ai-suggest-79b79b848f-gp4xg   1/1     Running   0          102m
busybox                       1/1     Running   239        9d
mysql-0                       1/1     Running   0          8d
rabbitmq-0                    2/2     Running   0          8d
```
you can see only those pods which are deployed on eai namespace.