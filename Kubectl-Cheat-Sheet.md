# Kubectl

To get kubectl help:

`kubectl --help`

To see kube config file information:

`kubectl config view`

To get all nodes of a cluster that is the current-context (kubeconfig file):

`kubectl get nodes`

To see detailed information of a node:

`kubectl describe node <node-name>`

To create k8s object using definition file:

`kubectl create -f temp/pod.yml`

To edit k8s object using definition file:

`kubectl apply -f temp/pod.yml`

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

To create 'nginx' pod with 'nginx1' name:

`kubectl run nginx1 --image=nginx -n platform-project`

To see all pods on a namespace:

`kubectl get pod -n platform-project`

To know detail information of the pod:

`kubectl get pod pod-name -o yaml`

`kubectl describe pod pod-name`

`kubectl logs pod pod-name`

To delete a pod:

`kubectl delete pod pod-name` 

### Service

To see all service objects in 'platform-project' namespace:

`kubectl get svc -n platform-project`

To see detailed information of the service:

`kubectl get svc -o yaml`

`kubectl describe svc svc-name`

To delete a service:

`kubectl delete svc svc-name`

### Replicaset

To see all replicaset objects in 'platform-project' namespace:

`kubectl get rs -n platform-project`

To see detailed information of the replicaset:

`kubectl get rs -o yaml`

`kubectl describe rs rs-name`

To delete a replicaset:

`kubectl delete rs rs-name`

### Deployment

To see deployment objects:

`kubectl get deploy -n platform-project`

To see details of the deployment:

`kubectl describe deploy deploy-name`

To see to history of deployments:

`kubectl rollout history deploy deploy-name`

To rollback deployment to previous version:

`kubectl rollout undo deploy deploy-name` 

To rollback deployment to particular version:

`kubectl rollout undo deploy deploy-name --to-revision=2`

To delete the deployment:

`kubectl delete deploy deploy-name`

### ConfigMap

### Secret

### Ingress
