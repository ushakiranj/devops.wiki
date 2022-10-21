# Kubectl

To get kubectl help:

`kubectl --help`

To see kube config file information:

`kubectl config view`

To get all nodes of a cluster that is the current-context (kubeconfig file):

`kubectl get nodes`

### Namespace 

To get all namespaces on cluster:

`kubectl get ns`

To create a new namespace on cluster:

`kubectl create ns platform-project`

To delete a namespace on cluster:

`kubectl delete ns platform-project`

To see all k8s objects on cluster:

`kubectl get all --all-namespaces`

### Pods

To see all pods on a namespace:

`kubectl get pod -n platform-project`

To create 'nginx' pod with 'nginx1' name:

`kubectl run nginx1 --image=nginx -n platform-project`

### Service

To see all service objects in 'platform-project' namespace:

`kubectl get svc -n platform-project`

### Replicaset

