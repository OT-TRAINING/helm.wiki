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
helm upgrade goweb-app gowebapp
``` 
Validate the pod details by running _kubectl describe pod <pod name>_ command. 

Update your release with a new name to your container
```bash
helm upgrade goweb-app gowebapp --set containers.name=sandy
``` 
Validate the pod details by running _kubectl describe pod <pod name>_ command 

## 02
In this section we will add Probes capability in our chart

Update gowebapp/values.yaml with below content
```yaml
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
```
Update gowebapp/templates/deployment.yaml with below content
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
Update your release with the updated helm chart
```bash
helm upgrade goweb-app gowebapp
``` 
Validate the pod details by running _kubectl describe pod <pod name>_ command. 

Update your release with a new name to your container
```bash
helm upgrade goweb-app gowebapp --set containers.livenessProbe.tcpSocket.port=8080
```
Validate the pod details by running _kubectl describe pod <pod name>_ command. 


### Sub-Template

The Purpose of this lab is to give the understanding Sub-Template ```(sometimes called a partial or a subcharts).```

**To get going, let's take a quick look at SubChartsTemplate**

To this point we have been working only with one chart. But charts can have dependencies, called **subcharts**, that also have their own values and templates.

In this section we will see Sharing Templates with Subcharts.

Parent charts and subcharts can share templates. Any defined block in any chart is available to other charts.

For example, we can define a simple template like this:
```bash
{{- define "labels" }}from: mychart{{ end }}
```
Thus, the labels chart can be included from any other chart.

While chart developers have a choice between include and template, one advantage of using include is that include can dynamically reference templates:

```bash
{{ include $mytemplate }}
```


## 01

Using template function in helm

- Update the gowebapp/values.yaml 
```yaml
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
```
- Update the gowebapp/templates/deployment.yaml

```yaml
{{- define "gowebappchart.labels" }}
    app.kubernetes.io/name: app
    app.kubernetes.io/instance: goweb-app
    app.kubernetes.io/version: "1.16.0"
{{- end }}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: goweb-app
  labels:
{{- template "gowebappchart.labels" }}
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

So you can validate the output by:-

```shell
$ helm template goweb-app ./gowebapp
$ helm upgrade goweb-app gowebapp
```

## 02

Using include function for templating and defining the labels

- Update the gowebapp/templates/deployment.yaml

```yaml
{{- define "gowebappchart.labels" }}
app.kubernetes.io/name: app
app.kubernetes.io/instance: goweb-app
app.kubernetes.io/version: "1.16.0"
{{- end }}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: goweb-app
  labels:
{{- include "gowebappchart.labels" . | indent 4 }}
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

So you can validate the output by:-

```shell
$ helm template goweb-app ./gowebapp
$ helm upgrade goweb-app gowebapp
```

