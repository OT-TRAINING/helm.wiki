# Helm_Lab_07

In this section of the lab, we'll discuss about chart tests.

**To get going, let's take a quick look at Chart Tests.**

<p> A chart contains a number of Kubernetes resources and components that work together. As a chart author, you may want to write some tests that validate that your chart works as expected when it is installed. These tests also help the chart consumer understand what your chart is supposed to do. </p>

A test in a helm chart lives under the ```templates/``` directory and is a job definition that specifies a container with a given command to run. The container should exit successfully (exit 0) for a test to be considered a success. The job definition must contain the helm test hook annotation: ```helm.sh/hook: test```.

Example tests:

In this example test, we will test the ot-go-webapp application is up and responding.

## 01

Add this file under gowebapp/tests/connection-test.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: "goweb-app-test-connection"
  labels:
    app.kubernetes.io/name: goweb-app
    helm.sh/chart: {{ .Chart.Name }}-{{ .Chart.Version | replace "+" "_" }}
    app.kubernetes.io/managed-by: {{ .Release.Service }}
    app.kubernetes.io/instance: {{ .Release.Name }}
    app.kubernetes.io/version: {{ .Chart.AppVersion }}
  annotations:
    "helm.sh/hook": test-success
spec:
  containers:
  - name: wget
    image: busybox
    command: ['wget']
    args:  ['-qO-', 'http://goweb-app:8080/health']
  restartPolicy: Never
```

Once the changes are done test it by:-

```shell
$ helm upgrade goweb-app gowebapp
$ helm test goweb-app 
```
