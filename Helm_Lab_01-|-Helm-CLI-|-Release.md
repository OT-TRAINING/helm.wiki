# Helm Lab 01

In this section of the lab, we'll be starting with Helm. 

```bash
* Installing Helm
* Helm Repo's
* Listing Repo's
* Helm Release
* Understanding of Helm
```

## Before You Begin

### Prerequisites 

* Helm
* Delete the previous namespace and start with a new namespace for the upcoming labs.
```bash
$ kubectl delete ns <your_team_name>
```

### Installing Helm

<p> Helm is a tool for managing Kubernetes charts. Charts are packages of pre-configured Kubernetes resources. </p>
Helm CLI can be installed either from source, or from pre-built binary releases. This guide shows how to install the Helm CLI using pre-built helm binary.

#### From the Binary Releases

<p> Every release of Helm provides binary releases for a variety of OSes. These binary versions can be manually downloaded and installed. </p>

* Download your [desired version](https://github.com/helm/helm/releases) , here we going with v3.0.0

* Download the release with the command
```bash
$ wget https://get.helm.sh/helm-v3.0.0-linux-amd64.tar.gz
$ tar -xvzf helm-v3.0.0-linux-amd64.tar.gz

#Find the helm binary in the unpacked directory, and move it to its desired destination
$ mv linux-amd64/helm /usr/local/bin/helm
```
* For Mac : 
```bash
$ wget https://get.helm.sh/helm-v3.0.0-darwin-amd64.tar.gz
# Unpack it  
$ tar -xvzf helm-v3.0.0-darwin-amd64.tar

# Move it
mv darwin-amd64/helm /opt/homebrew/bin/
```

* Find the helm binary in the unpacked directory, and move it to its desired destination
```bash
$ mv linux-amd64/helm /usr/local/bin/helm
```
* Test to ensure the version you installed is up-to-date
```bash
$ helm version
version.BuildInfo{Version:"v3.0.0", GitCommit:"e29ce2a54e96cd02ccfce88bee4f58bb6e2a28b6", GitTreeState:"clean", GoVersion:"go1.13.4"}
```

<p align="center">
<img height="300" img src="https://www.acesdv.org/wp-content/uploads/2018/06/Its-time..png">
</p>

## Set team namespace as default namespace
```
$ kubectl config set-context $(kubectl config current-context) --namespace=<team_name>; 
i.e kubectl config set-context $(kubectl config current-context) --namespace=ethanhunt 
```

## Initialize a Helm Chart Repository

**Step 1:** Once you have Helm ready, you can add a chart repository, you can choose your desired one from [artifacts hub.](https://artifacthub.io/) Here we are going with our own Helm Repo 

```bash
$ helm repo add ot-helm https://ot-container-kit.github.io/helm-charts/
$ helm repo update  # Make sure we get the latest list of charts
```
<p>
<img src="https://github.com/OT-TRAINING/helm/blob/main/images/1.PNG">
</p>


**Step 2:** Once this is added, you will be able to list the charts you can install
```bash
$ helm repo list

$ helm search repo ot-helm
```
<p>
<img src="https://github.com/OT-TRAINING/helm/blob/main/images/2.PNG">
</p>


## Install MySQL from publically available helm Chart

**We will go with mysql**

**Step 1:**  To install chart, install a chart using command
```bash
$ helm install mysql-release ot-helm/mysql
```
<p>
<img src="https://github.com/OT-TRAINING/helm/blob/main/images/3.PNG">
</p>

**Step 2:** To List charts installed and Show values
```bash
$ helm list

$ helm show values ot-helm/mysql 
```
<p>
<img src="https://github.com/OT-TRAINING/helm/blob/main/images/4.PNG">
</p>

```bash
$ helm show chart repo ot-helm/mysql
```
<p>
<img src="https://github.com/OT-TRAINING/helm/blob/main/images/showchart.png">
</p>

## Upgrading the chart

If you need to make a change with the values, or make another adjustment

```
bash
$ helm upgrade mysql-release --set mysqlRootPassword=ethanhunt,mysqlDatabase=huntdb ot-helm/mysql
```
Can verify your kube pods,
```bash
$ kubectl get pods
NAME                                       READY   STATUS    RESTARTS   AGE
mysql-release-78fbf5589c-6sl59             1/1     Running   0          12m
```
Can verify all resources created using,
```bash
$ kubectl get all 
```
## Uninstall a Release

To uninstall a release, use the helm uninstall command:
```bash
$ helm uninstall mysql-release

$ helm list  # To check which we installed is removed. 
```

### Bonus Problem :


**The way we try to add the MySql release using available helm chart. Similarly give a try for Redis using the available charts and try to explore each and every point we did for MySql as above**.




