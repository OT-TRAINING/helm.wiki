# Welcome to the Working-with-Helm wiki!

# Helm Introduction

<p align="center">
  <img width="460" height="300" img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/helm.png">
</p>

----

<p> Helm helps you manage Kubernetes applications — Helm Charts help you define, install, and upgrade even the most complex Kubernetes application. </p>

<br>

<p> Charts are easy to create, version, share, and publish — so start using Helm and stop the copy-and-paste. </p>


## Purpose

<p> The purpose of creating this application is to provide an individual, a holistic idea of helm, helm charts, architecture, it's working, and its setup. </p>

### Preliminary

* Please work in a group

* We will let a fun service decide your teamname: http://creativityforyou.com/combomaker.html

* Provide name of your team to the instructor so that he can map members of the team to the team. 

# Architecture

<p align="center">
  <img width="460" height="300" img src="https://github.com/OT-CONTAINER-KIT/Working-with-Helm/blob/dee/Images/helm 2.png">
</p>

#### Helm Components
----

<p> Helm is an executable which is implemented into two distinct parts: </p>

The <strong>Helm Client</strong> is a command-line client for end users. The client is responsible for the following:

* Local chart development
* Managing repositories
* Managing releases
* Interfacing with the Helm library
* Sending charts to be installed
* Requesting upgrading or uninstalling of existing releases

<p> The Helm Library provides the logic for executing all Helm operations. It interfaces with the Kubernetes API server and provides the following capability: </p>

* Combining a chart and configuration to build a release
* Installing charts into Kubernetes, and providing the subsequent release object
* Upgrading and uninstalling charts by interacting with Kubernetes
* The standalone Helm library encapsulates the Helm logic so that it can be leveraged by different clients.

#### Implementation
----

The Helm client and library is written in the Go programming language.

The library uses the Kubernetes client library to communicate with Kubernetes. Currently, that library uses REST+JSON. It stores information in Secrets located inside of Kubernetes. It does not need its own database.

Configuration files are, when possible, written in YAML.


