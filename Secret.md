- Secret is the Kubernetes object that contains the small amount of sensitive data which includes password, keys or a token.
- It reduces the risk of exposure of confidential information.
- Created outside of pods.
- Once created, can be used on any pods in any number of times.
- Stored inside etcd database in Kubernetes master.
- Maximum size of the secret is 1 MB
- It is sent to target nodes instead of the broadcast to all the node.

There are 2 ways to create a secret.
1. Create a secret by kubectl
```
kubectl create secret [type][name][data]
kubectl create secret generic my-secret --from-file=./username.txt --from-file=./password.txt
```
2. Create a secret manually
Generally, we will encrypt data using base64.
```
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
data:
  username: YWRtaW4=
  password: MWYyZDFlMmU2N2Rm
```
<b> How to decode the secret then? </b>


There are 2 ways to inject the secret inside the pod.
1. Mount secret as Volumes
```
apiVersion: v1
kind: Pod
metadata:
  name: redis
spec:
  containers:
  - name: redis
    image: kubernetes/redis:v1
    volumeMounts:
    - mountPath:  /etc/secret # Where the volume is mounted on
      name: secret-name
      readonly: true
  volumes: 
    -name: secret-name
     secret:
      secretName: mysecret #name of secret we have created
     
```
2. By environment variable
```
apiVersion: v1
kind: Pod
metadata:
  name: secret-env-pod
spec:
  containers:
  - name: mycontainer
    image: redis
    env:
      - name: SECRET_USERNAME
        valueFrom:
          secretKeyRef:
            name: mysecret
            key: username
      - name: SECRET_PASSWORD
        valueFrom:
          secretKeyRef:
            name: mysecret
            key: password
  restartPolicy: Never
```

The Secret contains two maps: data and stringData. The data field is used to store arbitrary data, encoded using base64. The stringData field is provided for convenience and allows you to provide secret data as unencoded strings.