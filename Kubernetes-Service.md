Service is used to communicate between the pods and with the external words. labels and selectors are used to connect which pods to connect to which service.

## Service Types.
There are 3 types of service in Kubernetes.
## 1. Node Port 

 It exposes our app to the external world of the internet.

 - Pods are ephemeral, We can not trust pod IP. When Pod gets destroyed it will be recreated with different IP.<br/>
 - There is no connectivity between user and pod

 In order to address the above two problems, We need NodePort to expose the application to the outside world. Once the service is deployed we can access the web application deployed in the pod can be accessed using node Ip and node port. Service of type node port can be within a single node or span over many nodes.
 
 There are three types of ports in the Kubernetes.
 - Node Port: Port on the node where the pod is running. The range is from 30000-32767. 
 - Port: Port on the service itself.
 - Target Port: This is the port on actual pod where web app is running. Typically service port and target port is the same.
 
 Downside of NodePort
- you can have only a service per port.
- the port range between 30000-32767
- If node Ip is changed, you have to deal with that. Which node IP and node port will you provide to the end-user?
- In case of pods on a different node, which IP will you provide to the user?
- not comfortable to use IP and port.
- How is traffic balanced equally among all node inside the cluster?

So, it is not recommended for production to directly expose your app. If you have a service that doesn't have to be always available or you are very cost-sensitive, this could be useful. eg. demo app.  

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.7.9
        ports:
        - containerPort: 80
```
kubectl create -f deployment.yaml

```
apiVersion: v1
kind: Service
metadata:
  name: my-service
  labels:
    app: nginx #Same labels of deployment to make deployment consistent
spec:
  selector:
     app: nginx #exact pod lables of the deployment
  type: NodePort
  ports:
  - nodePort: 31000 #optional
    port: 80
    targetPort: 80
```
`kubectl create -f service.yaml`

Now test the service.

`kubectl get svc -l app=nginx`

Here we have filtered the service by labels.

`kubectl describe svc my-service`
`kubectl get po -o wide`

Now find the node IP and browse <nodeIp:31000>

Now you can delete service.

```
kubectl delete svc my-service
kubectl get pods
```
 the pod also deleted, why? because of labels.

## 2. Load Balancer
- It can solve the downside of NodePort.
- Costlier
- Solution is ingress

```
kubectl create -f deployment.yaml
kubectl create -f my-service-lb.yaml
kubectl get svc -l app=nginx
kubectl describe service my-service
```
Now Copy LoadBalancer Ingress IP and browse to the internet: eg: 104.198.43.137/ You will see the default webpage of nginx.

`kubectl delete service my-service`

this commands also deletes deployments like we mentioned earlier. To verify 
kubectl get pods

## 3. ClusterIP
- It is a default service type in the Kubernetes.
- Suppose you have an application which contains frontend and backend database. You shouldn't directly expose your backend database to the external world, however, make accessible to the frontend app. In that case, you need to have a service of type clusterIP. ie. Only reachable within the cluster.

### Demo:
1. Create Redis master deployment
2. Create Redis slave deployment
3. Create front end deployment
4. Create service of type clusterIP which connects to master Redis
5. Create a service of type clusterIP which connects to slave Redis.
6. Create a service of type LoadBalancer which connects to frontend app.
follow this video https://www.youtube.com/watch?v=dVDElh_Kd48
