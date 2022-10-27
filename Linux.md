## Timezone settings

timedatectl list-timezones

sudo timedatectl set-timezone Europe/Helsinki

## Git Hacks

To avoid adding carriage return characters at end of the lines:
 
git config --global core.whitespace cr-at-eol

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

`vagrant ssh`

## Minikube

choco install minikube kubernetes-cli -y

minikube start --memory 3072 --cpus 2 --vm-driver=virtualbox

minikube ssh

ssh -i /c/Users/Ushakiran/.minikube/machines/minikube/id_rsa docker@192.168.59.100

kubectl apply -f pod.yml

minikube stop