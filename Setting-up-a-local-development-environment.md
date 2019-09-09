# Setting up a local development environment

## Prerequisites

### Chocolatey
- `choco install minikube`
- `choco install kubernetes-cli`
- `choco install kubernetes-helm`
- `choco install draft`

### Visual Studio 2019

Using Visual Studio Installer ensure you have the following installed:

 `Azure development > Visual Studio Tools for Kubernetes`

 ## Getting Started
 
 in bash:

 1. `helm init`
 1. `draft init`
 1. Create vSWitch in hyper-v manager
 1. `minikube.exe start --vm-driver="hyperv" --hyperv-virtual-switch="Minikube Switch"`
 1. `eval $(minikube docker-env)`

 ## Kubernetes

1. Follow the [kubernetes setup](kubernetes-setup.md) guide.
1. `draft up`