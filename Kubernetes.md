# Kubernetes

![image](https://user-images.githubusercontent.com/65536784/197196661-9a05ab9e-4af0-4be2-ae50-6b62a9c374bc.png)

## K8s Master Components
* Kube Api
  This acts as interface for all incoming/outgoing requests to K8s.
* Schedular
  This take cares of deciding node for creating k8s resources.
* Controller Manager
  This take care of autoscaling of worker nodes, pods etc.

## K8s Worker Components
* Kublet
  This agent take cares of downloading the image and creating the pods.
* Proxy
  This take cares of creating network to pods to communicate each other or with internet.
* Docker
 
## Etcd volume store
   This is key value datastore, which kube api server uses to maintain the state of pods.

## Kubectl
K8S cluster can be accessed using kubectl cli. Install **kubectl** on deployment machine using below instructions:

**Documentation Reference:**
https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

`curl -LO "[https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl](https://dl.k8s.io/release/$(curl%20-L%20-s%20https:/dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl)"`

`chmod +x kubectl`

`mv kubectl /usr/local/bin/kubectl`

`kubectl --help`

### Cheat Sheet

https://github.com/ushakiranj/devops/wiki/Kubectl-Cheat-Sheet

## Cluster
Kubernetes cluster can be created using either kubeadm or kops.

![image](https://user-images.githubusercontent.com/65536784/197227503-07281012-e233-4b0b-b5f5-4e7547459734.png)

### Kops
For creating K8s cluster using kops. Install **kops** on deployment machine.

**Reference Documentation:** https://kubernetes.io/docs/setup/production-environment/tools/kops/

`curl -LO https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep tag_name | cut -d '"' -f 4)/kops-linux-amd64`

`chmod +x kops-linux-amd64`

`sudo mv kops-linux-amd64 /usr/local/bin/kops`

`kops --help`

**Note:** When cluster is created, <HOME>/.kube/config is also created. Kubectl uses this configuration to connect cluster. This config file contain user/kubeapi server/certificate/ssh keys information.
 
### Cheat Sheet


**Create**
This will create cluster configuration to the s3 bucket and master node DNS records to Route53 DNS.

kops create cluster --name=kubeplatform.domain.com --dns-zone=kubeplatform.domain.com \

--zones=us-east-2a,us-east-2b --state=s3://bucketname \

--node-count=2 --node-size=t3.small --node-volume-size=8 \

--master-size=t3.medium --master-volume-size=8

***

`kops update cluster --name=kubeplatform.domain.com --state=s3://bucketname --yes --admin`

**Validate**

`kops validate cluster --state=s3://bucketname --yes --admin`

**Update**

`kops update cluster --name=kubeplatform.domain.com --state=s3://bucketname --yes`

**Delete**

`kops delete cluster --name=kubeplatform.domain.com --state=s3://bucketname --yes`

## Kubernetes Objects
### Pod
Pods are like VMs, which give resources (like cpu, ram, network, storage etc) to the container.

Pods inside the nodes communicate using overlay network (like VPC). Its like a giant network for all the nodes and a private network like subnet is created for the pods inside the node. So, pods within node can communicate each other using a bridge (acting like switch) and pods outside the node are communicated using wg (acting like a router).

![image](https://user-images.githubusercontent.com/65536784/197198935-8d54550d-0489-48d1-a81a-be94103d173b.png)

### Service
Pods are mortal i..e, removed/recreated. So, IP address assigned to POD is not reliable. So, we need a static endpoint to access pods.

![image](https://user-images.githubusercontent.com/65536784/197336758-6bc797fe-9be5-4d8c-876f-21af56372f32.png)

Service object is of 3 types:
 1. NodePort
 2. ClusterIP
 3. LoadBalancer

**NodePort** is similar to port forwarding and is not recommended for production cases. 

![image](https://user-images.githubusercontent.com/65536784/197336392-0e814ef1-8afc-41df-a55c-9ebabebd320a.png)

**LoadBalancer** is the one used for production cases, where a load balancer is created to worker nodes and traffic is directed to pods using nodeport detailed below. A node port is automatedly created, so traffic from load balancer flow via this node port and reach the pods.

![image](https://user-images.githubusercontent.com/65536784/197337276-346802a1-e1e6-48d3-a569-e1152f21290e.png)

**ClusterIP** allows pod to be accessible only within the node network but not from internet, so it is used to access backend pod services. 

### Replicaset

To maintain stable set of replica pods running at any given time.

### Deployment

Deployment object provides updates to pods via replica set when there is change in docker image version to be deployed.

Deployment -> Replicaset -> Pod 

### Configmap
To store configuration/variables.

Variables in config map can be accessed by pod using below:

![image](https://user-images.githubusercontent.com/65536784/197351003-f2fc1298-6f05-4729-8cdb-af46c64ae0eb.png)

### Secret
To store configuration/variables encrypted.

![image](https://user-images.githubusercontent.com/65536784/197358828-014b08bb-02ba-4d3f-b7ad-20d3e17669fb.png)

### Ingress

Ingress exposes HTTP and HTTPS routes from outside the cluster to services inside the cluster.

![image](https://user-images.githubusercontent.com/65536784/197359390-6db924b6-c261-4076-b180-cd4d40ada709.png)

**Steps involved in ingress creation**

1. Create Ingress Controller
2. Create Deployment
3. Create Service
4. Map network load balancer created by ingress controller to domain DNS configuration.
5. Create ingress to route a path to above created service.

### Volumes
Permanent storage like Elastic Block Storage (EBS).

### Passing parameters to pod/docker container:

![image](https://user-images.githubusercontent.com/65536784/197343532-25daf254-9838-4307-bfb3-329870f12bbc.png)

![image](https://user-images.githubusercontent.com/65536784/197351522-d8b7d7cd-402a-4f98-9551-3d4123af3f84.png)

