# Helm Lab 04

## Purpose
<p> The Purpose of this lab is to give the understanding of templating in helm </p>
Till now the gowebapp helm chart was completely hardcoded or static in nature in this Lab we will be making it dynamic in nature i.e while creating the release of the helm chart end-user can change the behaviour of workload in terms of:
* Containers
* Containers Probes
* Labels


## Create and set team namespace as default namespace
```
$ kubectl create ns <team_name>
$ kubectl config set-context $(kubectl config current-context) --namespace=<team_name>; 
i.e kubectl config set-context $(kubectl config current-context) --namespace=ethanhunt 
```

## 01
Let's start with a very straight forward operation by updating our helm chart to give an option to modify container detail such as 
* Container Name
* Container image
* Container tag

Update _gowebapp/values.yaml_ with below content
```yaml

containers:
  name: goweb-app
  image: opstree/ot-go-webapp
  tag: "v2"
```
Update _gowebapp/templates/deployment.yaml_ with below content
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
        - name: {{ .Values.containers.name }}
          image: "{{ .Values.containers.image }}:{{ .Values.containers.tag }}"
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
Validate the manifest content by running helm template command
```bash
$ helm template gowebapp
```
Update your release with the updated helm chart
```bash
$ helm upgrade --install goweb-app gowebapp
$helm get manifest goweb-app
``` 
Validate the pod details by running _kubectl describe pod <pod name>_ command. 

Update your release with a new name to your container
```bash
$ helm upgrade goweb-app gowebapp --set containers.name=deepak
$ kubectl describe pod <pod_name> # Validate the pod details 
$ helm get manifest goweb-app
``` 
 

## 02
In this section we will add Probes capability and Environment variables injection in our chart, to give an option to modify detail such as
* tcpSocker Port
* Environment Variables key-value pairs

Update gowebapp/values.yaml with below content
```yaml
deployment_name: goweb-app
replicaCount: 2
containers:
  name: gowebapp
  image: opstree/ot-go-webapp
  tag: "v2"
  livenessProbe:
    tcpSocket:
      port: 8080
  readinessProbe:
    tcpSocket:
      port: 8080
envvalues:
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
Update gowebapp/templates/deployment.yaml with below content
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.deployment_name }}
  labels:
    app.kubernetes.io/name: app
    app.kubernetes.io/instance: goweb-app
    app.kubernetes.io/version: "1.16.0"
spec:
  replicas: {{ .Values.replicaCount }}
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
        - name: {{ .Values.containers.name }}
          image: "{{ .Values.containers.image }}:{{ .Values.containers.tag }}"
          imagePullPolicy: IfNotPresent
          ports:
          - name: http
            containerPort: 8080
            protocol: TCP
          env:
             {{- range .Values.envvalues }}
             - name: {{ .name }}
               value: {{ quote .value }}
             {{- end }}         
          livenessProbe:
            tcpSocket:
              port: {{ int .Values.containers.livenessProbe.tcpSocket.port }}
            initialDelaySeconds: 10
            periodSeconds: 5
          readinessProbe:
            tcpSocket:
              port: {{ int .Values.containers.readinessProbe.tcpSocket.port }}
            initialDelaySeconds: 10
            periodSeconds: 5
```
Validate the manifest content by running helm template command
```bash
$ helm template gowebapp
```
We can also use Helm lint which takes a path to a chart and runs a series of tests to verify that the chart is well-formed.
If the linter encounters things that will cause the chart to fail installation, it will emit [ERROR] messages. 
```bash
$ helm lint gowebapp
```
Update your release with the updated helm chart
```bash
helm upgrade goweb-app gowebapp
helm get manifest goweb-app
``` 

We can also do cross verification using kubectl commands also, so that we can make sure helm has done its work by running _kubectl get all_ command

Validate the pod details by running _kubectl describe pod <pod name>_ command. 


Update your release with a new name to your container
```bash
helm upgrade goweb-app gowebapp --set containers.livenessProbe.tcpSocket.port=9081
helm get manifest goweb-app
```
Validate the pod details by running ```$ kubectl describe pod <pod name>``` command. 

## Bonus Lab

Try templatizing the labels and match labels as well in the way we did for containers.



