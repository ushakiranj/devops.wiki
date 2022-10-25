## Vagrant

Install Vagrant on windows using exe file.

https://developer.hashicorp.com/vagrant/docs/cli

To see all vagrant VMs running:
 
`vagrant global-status --prune`

**CentOS**

`vagrant init centos/7`

`vagrant up`

`vagrant ssh`

To reboot the VM:

`vagrant reload`

To power off the VM:

`vagrant halt`

**Ubuntu**

`vagrant init ubuntu/focal64`

`vagrant up`

## Minikube

choco install minikube kubernetes-cli -y

minikube start

kubectl apply -f pod.yml

minikube stop