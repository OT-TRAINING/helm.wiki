## Helm_Lab_03 | Dependencies

We saw in the previous Lab, as our UI was not accessible or up as it has a dependency on MySQL which was not installed. In this lab we will be resolving all the dependencies required.

### Context
- Deploy an application which is the combination of 1 MS, 1 Database(MySQL) and 1 Caching Engine(Redis)
- gowebapp will be dependent on MySQL and Redis Helm chart for the installation of these dependencies

### Creating dependencies in Helm chart
* Go to your helm chart ```gowebapp```
```
$ cd gowebapp
```
* Update the ```Chart.yaml``` 

```yaml
apiVersion: v2
name: gowebapp
description: A Helm chart for GoWebApp
type: application
version: 0.1.0
appVersion: 1.16.0
dependencies:
- name: mysql
  version: "0.1.0"
  repository: "https://ot-container-kit.github.io/helm-charts/"
- name: redis
  version: "0.1.0"
  repository: "https://ot-container-kit.github.io/helm-charts/"
```

* List dependencies by:-

```shell
$ helm dependency list
```

* Download dependencies by:-

```shell
$ helm dependency update
```

<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/9.PNG">
</p>


### Updating Deployment file

Update the file inside ```gowebapp/templates/deployment.yaml```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: goweb-app
  labels:
    app.kubernetes.io/name: app
    app.kubernetes.io/instance: goweb-app
    app.kubernetes.io/version: "1.16.0"
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: app
      app.kubernetes.io/instance: goweb-app
  template:
    metadata:
      labels:
        app.kubernetes.io/name: app
        app.kubernetes.io/instance: goweb-app
    spec:
      containers:
        - name: goweb-app
          image: "opstree/ot-go-webapp:v2"
          imagePullPolicy: IfNotPresent
          ports:
          - name: http
            containerPort: 8080
            protocol: TCP
          env:
          - name: DB_URL
            value: mysql
          - name: DB_PORT
            value: "3306"
          - name: DB_USER
            value: "root"
          - name: DB_PASSWORD
            value: test
          - name: REDIS_HOST
            value: "redis"
          - name: REDIS_PORT
            value: "6379"
```
Please note that we have provided Redis & MySQL connection details as an environment variables
Once the deployment is updated, upgrade the deployment

### Set team namespace as default namespace
```
$ kubectl config set-context $(kubectl config current-context) --namespace=<team_name>; 
i.e kubectl config set-context $(kubectl config current-context) --namespace=ethanhunt 
```

```shell
$ helm upgrade goweb-app gowebapp 
```

Verify the deployment by:-

```shell
$ helm ls 
$ kubectl get pods 
$ kubectl get ingress 
```
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/10.PNG">
</p>

**Here is our application up and running fine with running databases. So just start making entries.**
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/11.PNG">
</p>

### Bonus Lab
** Try Resolving with latest version of the dependencies i.e, v-0.10.1 of  redis**
