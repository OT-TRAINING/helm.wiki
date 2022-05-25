# Helm_Lab_0

## Before You Begin

### Prerequisites

* Kubectl

### Installing Kubectl 

<p> Allows us to run commands against Kubernetes clusters to deploy applications, inspect and manage cluster resources, and view logs. </p>

We can follow the instructions from [Install and Set Up kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/). We'll install kubectl binary with curl:

* Download the latest release with the command:
```bash
$ curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
```
* Make the kubectl binary executable.
```bash
$ chmod +x ./kubectl
```
* Move the binary in to your PATH.
```bash
$ sudo mv ./kubectl /usr/local/bin/kubectl
```
* Test to ensure the version you installed is up-to-date
```bash
$ kubectl version --client
Client Version: version.Info{Major:"1", Minor:"19", GitVersion:"v1.19.4", 
GitCommit:"d360454c9bcd1634cf4cc52d1867af5491dc9c5f", GitTreeState:"clean", 
BuildDate:"2020-11-11T13:17:17Z", GoVersion:"go1.15.2", Compiler:"gc", Platform:"linux/amd64"}
```


## Deploying app on Kubernetes

**Before starting, let's take a quick look**

<p> You can create and manage a Deployment by using the Kubernetes command-line interface, Kubectl. Kubectl uses the Kubernetes API to interact with the cluster. In this module, you'll learn the most common Kubectl commands needed to create Deployments that run your applications on a Kubernetes cluster. </p>

OK, so now that we’ve got the basics out of the way, let’s look at putting this to use. We’re going to first create the first Pod of MySql, then a Deployment, using YAML.
## Create Kube Config file
Create kubernetes config file in your home directory ~/.kube/testconfig
```bash
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJkakNDQVIyZ0F3SUJBZ0lCQURBS0JnZ3Foa2pPUFFRREFqQWpNU0V3SHdZRFZRUUREQmhyTTNNdGMyVnkKZG1WeUxXTmhRREUyTWprNU1EazRNVFF3SGhjTk1qRXdPREkxTVRZME16TTBXaGNOTXpFd09ESXpNVFkwTXpNMApXakFqTVNFd0h3WURWUVFEREJock0zTXRjMlZ5ZG1WeUxXTmhRREUyTWprNU1EazRNVFF3V1RBVEJnY3Foa2pPClBRSUJCZ2dxaGtqT1BRTUJCd05DQUFTeU03SDdWY2krb2tmY2tqMTJaeWhhREh4V2ZDMDBhdk5zcytPV1J0OWcKS0ZxUW5JQWxKNWRHTk9qOU5sd00wSlJ3VzlvcmVmN085QWlKUG8yUVdMZWVvMEl3UURBT0JnTlZIUThCQWY4RQpCQU1DQXFRd0R3WURWUjBUQVFIL0JBVXdBd0VCL3pBZEJnTlZIUTRFRmdRVWV3bjI1SE9FM1lZWURXUUlFeGJuCjMzbXpOSlV3Q2dZSUtvWkl6ajBFQXdJRFJ3QXdSQUlnSDMxWWlzYTNOTWlVd2E2OWRxMXBrcGk1dDlrS3BVdlUKb2d2bXY1ZDNDZTBDSUFDckczVFhmaEc0MWJOS0dqaktBOGo4cllodHJBN2Y0b3FRaVZGL0xkUEwKLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=
    server: https://212.2.245.220:6443
  name: salesforce
contexts:
- context:
    cluster: salesforce
    namespace: sandy
    user: salesforce
  name: salesforce
current-context: salesforce
kind: Config
preferences: {}
users:
- name: salesforce
  user:
    client-certificate-data: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJrVENDQVRlZ0F3SUJBZ0lJT0ErSzFMYXpLLzh3Q2dZSUtvWkl6ajBFQXdJd0l6RWhNQjhHQTFVRUF3d1kKYXpOekxXTnNhV1Z1ZEMxallVQXhOakk1T1RBNU9ERTBNQjRYRFRJeE1EZ3lOVEUyTkRNek5Gb1hEVEl5TURneQpOVEUyTkRNek5Gb3dNREVYTUJVR0ExVUVDaE1PYzNsemRHVnRPbTFoYzNSbGNuTXhGVEFUQmdOVkJBTVRESE41CmMzUmxiVHBoWkcxcGJqQlpNQk1HQnlxR1NNNDlBZ0VHQ0NxR1NNNDlBd0VIQTBJQUJOUXcrQW1yMlE5MEFya3UKc0p5K3VTMTAxTmxDVHJPSVlSRjlGQ0RRa1Y3emZndFRLdjV0eE9TUENscmNiQVFLa2hBSW9vcXdITEZIaGdQbQo1NVRqTnJxalNEQkdNQTRHQTFVZER3RUIvd1FFQXdJRm9EQVRCZ05WSFNVRUREQUtCZ2dyQmdFRkJRY0RBakFmCkJnTlZIU01FR0RBV2dCVEFSNU9QVjg4OTFiVWNWQzVoVWlmSG9OdDhLekFLQmdncWhrak9QUVFEQWdOSUFEQkYKQWlFQTVRV0ZGYm4vSCs0QWtzK1VJRGdlOTlzdmxXbU0xZVJRSnRsK1RiZkFrbnNDSURTaEZZZWYzWXQ2STdkTApkRVN4T0pBTGo0YWdUa1lPd2dWUEQydVF6R00vCi0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0KLS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUJkakNDQVIyZ0F3SUJBZ0lCQURBS0JnZ3Foa2pPUFFRREFqQWpNU0V3SHdZRFZRUUREQmhyTTNNdFkyeHAKWlc1MExXTmhRREUyTWprNU1EazRNVFF3SGhjTk1qRXdPREkxTVRZME16TTBXaGNOTXpFd09ESXpNVFkwTXpNMApXakFqTVNFd0h3WURWUVFEREJock0zTXRZMnhwWlc1MExXTmhRREUyTWprNU1EazRNVFF3V1RBVEJnY3Foa2pPClBRSUJCZ2dxaGtqT1BRTUJCd05DQUFReFAwWFlZVjFRRmZlZWRoN3JPK09hUDBZZ1ZxQ1ZLVGRteldkMGdnOUUKL0hGMlVjL3RxTHNYbXRicDlDRHgvT3kyT243bisxSEJrSGtKMVEycTQyMTBvMEl3UURBT0JnTlZIUThCQWY4RQpCQU1DQXFRd0R3WURWUjBUQVFIL0JBVXdBd0VCL3pBZEJnTlZIUTRFRmdRVXdFZVRqMWZQUGRXMUhGUXVZVkluCng2RGJmQ3N3Q2dZSUtvWkl6ajBFQXdJRFJ3QXdSQUlnYVgxSTNCUlBxWTdlUjJGbmhiQ3RxUldET3c0UnYzQlUKU05CZmtBbTJ2NklDSURCeWg5UE8zT01JcHlDMlRtdmRXOGFXVUhqbTFzWUl6S3lJTHNScWdGc2gKLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=
    client-key-data: LS0tLS1CRUdJTiBFQyBQUklWQVRFIEtFWS0tLS0tCk1IY0NBUUVFSUJuYnRjbUxFUGQydjllNnREYlBSK2hMWWNJQ0lYL3g0VHE5YjhsTjdpNzRvQW9HQ0NxR1NNNDkKQXdFSG9VUURRZ0FFMURENENhdlpEM1FDdVM2d25MNjVMWFRVMlVKT3M0aGhFWDBVSU5DUlh2TitDMU1xL20zRQo1SThLV3R4c0JBcVNFQWlpaXJBY3NVZUdBK2JubE9NMnVnPT0KLS0tLS1FTkQgRUMgUFJJVkFURSBLRVktLS0tLQo=
```
Export and validate if connectivity with kubernetes cluster is in place or not
```bash
$ export KUBECONFIG=~/.kube/testconfig
$ kubectl config current-context
$ kubectl cluster-info
Kubernetes control plane is running at https://212.2.244.93:6443
CoreDNS is running at https://212.2.244.93:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
Metrics-server is running at https://212.2.244.93:6443/api/v1/namespaces/kube-system/services/https:metrics-server:/proxy


To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```
## Create NameSpace

```bash
$ kubectl create namespace <Team Namespace>
```

## Set team namespace as default namespace
```
$ kubectl config set-context $(kubectl config current-context) --namespace=<team_name>; 
i.e kubectl config set-context $(kubectl config current-context) --namespace=ethanhunt 
```

## Creating the MySql Pod YAML file

* ```Step 1:``` Create file mysql.yaml 
```bash
Here we creating MySql pod as a micro service keeping environment variable of database as: 

* MYSQL_ROOT_PASSWORD:password
* MYSQL_USER:root
* MYSQL_DATABASE:employeedb
```
       

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: mysql
  name: mysql
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:5.7.30
        ports:
        - containerPort: 3306
          name: mysql
          protocol: TCP
        env:
        - name: MYSQL_ROOT_PASSWORD
          value: password
        - name: MYSQL_USER
          value: root
        - name: MYSQL_DATABASE
          value: employeedb
```
* ```Step 2:``` Now applying the pod using YAML file

```bash
$ kubectl apply -f mysql.yaml
deployment.apps/mysql created
```
* ```Step 3:``` Verify the pod is up and running

```bash
$ kubectl get pods

NAME                     READY   STATUS    RESTARTS   AGE
mysql-68cdc487d5-d2w9l   1/1     Running   0          28s
``` 

# Wait !! Don't you think

<p> Pods are nonpermanent resources? If you use a Deployment to run your app, it can create and destroy Pods dynamically. Kubernetes Pods are created and destroyed to match the state of your cluster </p> 
<p> Each Pod gets its own IP address, however in a Deployment, the set of Pods running in one moment in time could be different from the set of Pods running that application a moment later. </p>
<p> This leads to a problem: if some set of Pods (call them "backends") provides functionality to other Pods (call them "frontends") inside your cluster, how do the frontends find out and keep track of which IP address to connect to, so that the frontend can use the backend part of the workload? </p>

## Here comes the Savior Services.

In Kubernetes, a **Service** is an abstraction which defines a logical set of Pods and a policy by which to access them.

## Creating the MySql-Service YAML file

* ```Step 1:``` Create file mysql-svc.yaml 

```yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    app: mysql
  name: mysql-svc
spec:
  ports:
  - name: mysql
    port: 3306
    protocol: TCP
    targetPort: mysql
  selector:
    app: mysql
  type: ClusterIP
```

* ```Step 2:``` Now applying the service using YAML file

```bash
$ kubectl apply -f mysql-svc.yaml
service/mysql-svc created
```

* ```Step 3:``` Verify the service is up and running

```bash
$ kubectl get svc

NAME         TYPE        CLUSTER-IP        EXTERNAL-IP   PORT(S)    AGE
mysql-svc    ClusterIP   192.168.174.136   <none>        3306/TCP   15s
```
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/15.PNG">
</p>

## Creating the Pod and Service file for application deployment

* ```Step 1:``` Create file deployment.yaml

```bash
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app.kubernetes.io/name: app
  name: goweb-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: app
  template:
    metadata:
      labels:
        app.kubernetes.io/name: app
    spec:
      containers:
      - env:
        - name: DB_URL
          value: mysql-svc
        - name: DB_PORT
          value: "3306"
        - name: DB_USER
          value: root
        - name: DB_PASSWORD
          value: password
        image: opstree/ot-go-webapp:v1
        name: goweb-app
        ports:
        - containerPort: 8080
          name: http
          protocol: TCP
```

* ```Step 2:``` Now applying the pod using YAML file

```bash
$ kubectl apply -f deployment.yaml
```

* ```Step 3:``` Now creating the service YAML file

Create deployment-svc.yaml file

```bash
apiVersion: v1
kind: Service
metadata:
  labels:
    app.kubernetes.io/name: app
  name: goweb-app
spec:
  ports:
  - name: http
    port: 8080
    protocol: TCP
    targetPort: http
  selector:
    app.kubernetes.io/name: app
  type: ClusterIP
```

* ```Step 4:``` Now applying the service file

```bash
$ kubectl apply -f deployment-svc.yaml 
```
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/16.PNG">
</p>

## Creating Ingress YAML file

* ```Step 1:``` Create file ingress.yaml

```bash
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  labels:
    app.kubernetes.io/name: app
  name: goweb-app
spec:
  ingressClassName: nginx
  rules:
    - host: <team-name>.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: goweb-app
                port:
                  number: 8080
```

* ```Step 2:``` Now applying the ingress using YAML file
```bash
$ kubectl apply -f ingress.yaml
$ kubectl get ingress
NAME        CLASS   HOSTS      ADDRESS                                                                   PORTS   AGE
goweb-app   nginx   test.com   aaaebfc41f1ad4fd28ec87445264520a-792055304.ap-south-1.elb.amazonaws.com   80      29m
```

To check on web enter the details of service address and hosts name which you get from ingress in /etc/hosts file depicting hostname and IP Address:-

```bash
$ dig aaaebfc41f1ad4fd28ec87445264520a-792055304.ap-south-1.elb.amazonaws.com
35.154.226.129 <team-name>.com
13.126.9.35 <team-name>.com 
```
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/20.png">
</p>

After performing the lab, remove all your deployments and services for the application and database.
```bash
kubectl delete -f < *.yaml >
```
