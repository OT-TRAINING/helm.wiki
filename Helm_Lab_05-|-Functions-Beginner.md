# Helm Lab 05

## Purpose

The Purpose of this lab is to give the understanding Functions and Sub-Template ```(sometimes called a partial or a subcharts).```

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
- Update the gowebapp/templates/deployment.yaml,  
```bash
* Defined the labels section at the top of manifest using sub-templating 
* Sourcing the values in the labels section using template.
* Added quote in containers name.
```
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
        - name: {{ quote .Values.containers.name }}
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
$ helm get manifest goweb-app
```

## 02

- Using include function for templating and defining the labels.

```bash
* Defined the labels using sub-template concept. 
* sourcing the values using include this time. 
* Added lower, quote in template of container name.
* There's a catch in this example from the  previous one try to find out?!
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
        - name: {{ .Values.containers.name | lower | quote }}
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
$ helm get manifest goweb-app
```

## Bonus Lab
Try to add Match Labels also in Sub-Template part and source the values either using template or include block.
