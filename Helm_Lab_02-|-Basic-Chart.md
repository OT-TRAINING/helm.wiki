# Helm Lab 02

<p> In this section of the lab, we'll create a helm chart for application deployement. The chart we created here will be used throughout the rest of the lab. </p>

* Helm chart to deploy a basic app
* Walkthrough of various Kubernetes manifests we will be creating

**To get going, let's take a brief look at a Helm chart.**

## Introduction of Charts

Helm uses a packaging format called charts. A chart is a collection of files that describe a related set of Kubernetes resources. A single chart might be used to deploy something simple, like a nginx pod, or something complex, like a full web app stack with HTTP servers, databases, caches, and so on.

If you want to download and look at the files for a published chart, without installing it, you can do so with **helm pull chartrepo/chartname**

Helm charts are structured like this, to get more check [Charts Guide.](https://helm.sh/docs/topics/charts/)

```bash
mychart/
  Chart.yaml
  values.yaml
  charts/
  templates/
  ...
```

The ```templates/``` directory is for template files. When Helm evaluates a chart, it will send all of the files in the ```templates/``` directory through the template rendering engine. It then collects the results of those templates and sends them on to Kubernetes.

The ```values.yaml``` file is also important to templates. This file contains the default values for a chart. These values may be overridden by users during ```helm install``` or ```helm upgrade```

The ```Chart.yaml``` file contains a description of the chart. 

## Time to start

* Delete the previous helm release of mysql in your namespaces.
```bash
$ helm uninstall mysql-release
```

## Set team namespace as default namespace
```
$ kubectl config set-context $(kubectl config current-context) --namespace=<team_name>; 
i.e kubectl config set-context $(kubectl config current-context) --namespace=ethanhunt 
```

## Initializing a helm chart directory

We can initialize the helm chart directory by command: 

```bash
$ helm create gowebapp
$ brew install tree
$ tree gowebapp # Check the structure of the generated helm chart directory
```
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/6.PNG">
</p>
## Replacing Kubernetes manifests

In the app directory replace the manifests file by these files

* gowebapp/templates/deployment.yaml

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
          image: "opstree/ot-go-webapp:v1"
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
```
* gowebapp/templates/service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: goweb-app
  labels:
    app.kubernetes.io/name: app
    app.kubernetes.io/instance: goweb-app
    app.kubernetes.io/version: "1.16.0"
spec:
  type: ClusterIP
  ports:
    - port: 8080
      targetPort: http
      protocol: TCP
      name: http
  selector:
    app.kubernetes.io/name: app
    app.kubernetes.io/instance: goweb-app
```
* gowebapp/templates/ingress.yaml

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  labels:
    app.kubernetes.io/name: app
  name: goweb-app
spec:
  ingreeClassName: nginx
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
Please ensure that you replace **your_team_name**
Once the files are replaced, remove the extra files

```bash
$ rm -rf gowebapp/templates/tests
$ rm -rf gowebapp/templates/serviceaccount.yaml
$ rm -rf gowebapp/templates/NOTES.txt
$ rm -rf gowebapp/templates/_helpers.tpl
$ rm -rf gowebapp/templates/hpa.yaml
```

## Deploying the created helm chart

We can deploy the locally created helm chart by:-

```bash
$ helm install goweb-app gowebapp
$ helm get manifest goweb-app
```

Verify the deployment by:-

```bash
$ helm ls 
$ kubectl get pods 
$ kubectl get ingress 
```
<p align="center">
<img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/7.PNG">
</p>

To check on web enter the details of service address and hosts name which you get from ingress in /etc/hosts file depicting hostname and IP Address:-

$ dig aaaebfc41f1ad4fd28ec87445264520a-792055304.ap-south-1.elb.amazonaws.com
35.154.226.129 <team-name>.com
13.126.9.35 <team-name>.com 

**But you might not see the Web UI here as it depends on the database which is not letting UI come Up. This issue will be resolved in the coming Lab.**

### Bonus Lab

** Try Building the 2nd version of the application.**
