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

### Update values file

Update the values file inside ```gowebapp/``` folder 

```yaml
# Default values for app.
# This is a YAML-formatted file.
# Declare variables to be passed into your templates.

replicaCount: 1

image:
  repository: nginx
  pullPolicy: IfNotPresent

imagePullSecrets: []
nameOverride: ""
fullnameOverride: ""

serviceAccount:
  # Specifies whether a service account should be created
  create: true
  # The name of the service account to use.
  # If not set and create is true, a name is generated using the fullname template
  name:

podSecurityContext: {}
  # fsGroup: 2000

securityContext: {}
  # capabilities:
  #   drop:
  #   - ALL
  # readOnlyRootFilesystem: true
  # runAsNonRoot: true
  # runAsUser: 1000

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  annotations: {}
    # kubernetes.io/ingress.class: nginx
    # kubernetes.io/tls-acme: "true"
  hosts:
    - host: chart-example.local
      paths: []
  tls: []
  #  - secretName: chart-example-tls
  #    hosts:
  #      - chart-example.local

resources: {}
  # We usually recommend not to specify default resources and to leave this as a conscious
  # choice for the user. This also increases chances charts run on environments with little
  # resources, such as Minikube. If you do want to specify resources, uncomment the following
  # lines, adjust them as necessary, and remove the curly braces after 'resources:'.
  # limits:
  #   cpu: 100m
  #   memory: 128Mi
  # requests:
  #   cpu: 100m
  #   memory: 128Mi

nodeSelector: {}

tolerations: []

affinity: {}
mysql:
  mysqlDatabase: employeedb
  mysqlRootPassword: test
  persistence:
    enabled: false

redis:
  usePassword: false
  cluster:
    enabled: false
  master:
    persistence:
      enabled: false
```
Please note at the end of the values.yaml file we have added values that would be used by dependent helm charts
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
            value: goweb-app-mysql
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
**Try Resolving with latest version of the dependencies i.e, v-0.1.1 of both redis and mysql**
