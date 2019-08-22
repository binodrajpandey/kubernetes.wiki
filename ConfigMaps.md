<b> Containers expect configuration from </b>
- Configuration files
- Command line argument
- Environment variable

How does this configuration is handled inside the pods in the Kubernetes? 

Ans: using ConfigMap

- ConfigMap Stores configuration data as key-value pairs
- If there is any sensitive data in the configuration, then we need another type of object is called secret.
- We must create a ConfigMap before referencing it in a Pod spec.

<b> syntax </b>
`kubectl create configmap <map-name> <data-source> `
data source can be directory, file or literal value.
```
kubectl create configmap myconfigmap --from-file=Users/binod/config/
kubectl create configmap literalmap --from-literal=special.how=very
kubectl get configmaps -o yaml
```
You can see that filename is used as key and actual content is used as a value.

<b>How to use Configmap inside pod spec? </b>

There are two different ways to use this Configmap in the pod.
1. By using volumes 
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
    - mountPath:  /redis-master # Where the volume is mounted on
      name: config # name of the volume
      readonly: true
  volumes: 
    -name: config
     configMap:
      name: my-config #name of configmap we have created
      items: 
      - key: redis-config #file name
        path: redis.conf  # target location where data will be present inside the pod
```
2. By using environment variable

- Define container environment variables using ConfigMap data
```
apiVersion: v1
kind: Pod
metadata:
  name: dapi-test-pod
spec:
  containers:
    - name: test-container
      image: k8s.gcr.io/busybox
      command: [ "/bin/sh", "-c", "env" ]
      env:
        # Define the environment variable
        - name: SPECIAL_LEVEL_KEY
          valueFrom:
            configMapKeyRef:
              # The ConfigMap containing the value you want to assign to SPECIAL_LEVEL_KEY
              name: special-config
              # Specify the key associated with the value
              key: special.how
  restartPolicy: Never
```
- Configure all key-value pairs in a ConfigMap as container environment variables.
```
apiVersion: v1
kind: ConfigMap
metadata:
  name: special-config
  namespace: default
data:
  SPECIAL_LEVEL: very
  SPECIAL_TYPE: charm
```
Use envFrom to define all of the ConfigMap’s data as container environment variables. The key from the ConfigMap becomes the environment variable name in the Pod.
```
apiVersion: v1
kind: Pod
metadata:
  name: dapi-test-pod
spec:
  containers:
    - name: test-container
      image: k8s.gcr.io/busybox
      command: [ "/bin/sh", "-c", "env" ]
      envFrom:
      - configMapRef:
          name: special-config
  restartPolicy: Never
```




