# Helm Lab 05.01

## Purpose
<p> The Purpose of this lab is to give the understanding of existing functions in helm </p>
Till now we have used the templating feature of the helm, but now we would like to know how we can have more programmatic control over the helm chart.

## 01

Let's start by adding if and else statement for liveness and readiness probe. In which the liveness and readiness probe will only get applied if it is enabled

- Update the gowebapp/templates/deployment.yaml 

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
{{- if .Values.containers.livenessProbe.enabled }}
          livenessProbe:
            tcpSocket:
              port: {{ int .Values.containers.livenessProbe.tcpSocket.port }}
            initialDelaySeconds: 10
            periodSeconds: 5
{{- end }}
{{- if .Values.containers.readinessProbe.enabled }}
          readinessProbe:
            tcpSocket:
              port: {{ int .Values.containers.readinessProbe.tcpSocket.port }}
            initialDelaySeconds: 10
            periodSeconds: 5
{{- end }}
```

- Update the gowebapp/values.yaml file

```yaml

containers:
  name: gowebapp
  image: opstree/ot-go-webapp
  tag: "v2"
  livenessProbe:
    enabled: true
    tcpSocket:
      port: 8080
  readinessProbe:
    enabled: true
    tcpSocket:
      port: 8080
```
Validate your manifests by running below commands
```bash
$ helm upgrade goweb-app gowebapp
$ helm upgrade goweb-app gowebapp --set containers.livenessProbe.enabled=false
$ helm upgrade goweb-app gowebapp --set containers.readinessProbe.enabled=false
```

* In this example we will keep labels in the values.yaml and rendering them in our deployment manifest file using if condition.

```yaml
labels:
  app.kubernetes.io/name: app
  app.kubernetes.io/instance: goweb-app
  app.kubernetes.io/version: "1.16.0"
matchLabels:
  app.kubernetes.io/name: app
  app.kubernetes.io/instance: goweb-app

containers:
  name: goweb-app
  image: opstree/ot-go-webapp
  tag: "v2"
  livenessProbe:
    tcpSocket:
      port: 8080
  readinessProbe:
    tcpSocket:
      port: 8080
```
* This is our template file which will fetch the data from values.yaml which includes labels and the templates uses if condition if we the labels are present or not  
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: goweb-app
  {{- if .Values.labels }}
  labels:
    {{- toYaml .Values.labels | nindent 4 }}
  {{- end }}
spec:
  replicas: 1
  selector:
    matchLabels:
      {{- toYaml .Values.matchLabels | nindent 6 }}
  template:
    metadata:
      {{- if .Values.matchLabels }}
      labels:
        {{- toYaml .Values.matchLabels| nindent 8 }}
      {{- end }}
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
Validate your manifests by running below commands,

```bash
$ helm template gowebapp
$ helm upgrade goweb-app gowebapp

```

## 02 

Let's add ```with``` function block to change scope of helm in the Probe's part

- Update the gowebapp/templates/deployment.yaml 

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
{{- if .Values.containers.livenessProbe }}
          livenessProbe:
      {{- with .Values.containers.livenessProbe }}
        {{- toYaml . | nindent 12 }}
      {{- end }}
{{- end }}
{{- if .Values.containers.readinessProbe }}
          readinessProbe:
      {{- with .Values.containers.readinessProbe }}
        {{- toYaml . | nindent 12 }}
      {{- end }}
{{- end }}
```

- Update the gowebapp/values.yaml file

```yaml
containers:
  name: gowebapp
  image: opstree/ot-go-webapp
  tag: "v2"
  livenessProbe:
    tcpSocket:
      port: 8080
    initialDelaySeconds: 10
    periodSeconds: 5
  readinessProbe:
    tcpSocket:
      port: 8080
    initialDelaySeconds: 10
    periodSeconds: 5
```
Validate your manifests by running below commands,

```bash
$ helm template gowebapp
$ helm upgrade goweb-app gowebapp --set containers.readinessProbe=null
$ helm get manifest goweb-app 

Similarly, try for liveness too
$ helm upgrade goweb-app gowebapp --set containers.livenessProbe=null
$ helm get manifest goweb-app
```
## 03

Let's add environments using ```range``` function to render manifest files using values.yaml

- Update the gowebapp/templates/deployment.yaml 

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
{{- range $key, $value := .Values.containers.envVar }}
          - name: {{ $key }}
            value: {{ $value | quote }}
{{- end }}
{{- if .Values.containers.livenessProbe }}
          livenessProbe:
      {{- with .Values.containers.livenessProbe }}
        {{- toYaml . | nindent 12 }}
      {{- end }}
{{- end }}
{{- if .Values.containers.readinessProbe}}
          readinessProbe:
      {{- with .Values.containers.readinessProbe }}
        {{- toYaml . | nindent 12 }}
      {{- end }}
{{- end }}
```

- Update the gowebapp/values.yaml file

```yaml

containers:
  name: gowebapp
  image: opstree/ot-go-webapp
  tag: "v2"
  livenessProbe:
    tcpSocket:
      port: 8080
    initialDelaySeconds: 10
    periodSeconds: 5
  readinessProbe:
    tcpSocket:
      port: 8080
    initialDelaySeconds: 10
    periodSeconds: 5
  envVar:
    DB_URL: mysql
    DB_PORT: 3306
    DB_USER: root
    DB_PASSWORD: test
    REDIS_HOST: redis
    REDIS_PORT: 6479
```

Validate your manifests by running below commands,

```bash
$ helm template gowebapp
$ helm upgrade goweb-app gowebapp --set containers.readinessProbe=null
$ helm get manifest goweb-app
$ helm upgrade goweb-app gowebapp --set containers.livenessProbe=null
$ helm get manifest goweb-app

```
