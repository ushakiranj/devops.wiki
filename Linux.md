## SSH config

In order for ansible to connect to the different hosts, it uses SSH. We use a different SSH key pair for each Agnet region. All the SSH key pairs must be loaded into an SSH agent before being able to launch any ansible command.

Following is a simple command to launch ssh-agent and add your keys, however, one should use a [more sophisticated version](https://gist.github.com/nf3/2e93279cd63e8f0c7aaa93d3d6f44aec) in order to launch it at session start and avoid stacking of orphan agent processes on the management host.

```shell
eval $(ssh-agent)
ssh-add ~/region1/id_rsa
ssh-add ~/region2/id_rsa
```

It is possible to verify that all the keys are loaded into the agent by typing

```shell
ssh-add -L
```

**.activate-ssh-agent**

```shell
#! /bin/bash
# Manage ssh-agent sessions
env=~/.ssh/agent.env

# Note: Don't bother checking SSH_AGENT_PID. It's not used
#       by SSH itself, and it might even be incorrect
#       (for example, when using agent-forwarding over SSH).

agent_is_running() {
    if [ "$SSH_AUTH_SOCK" ]; then
        # ssh-add returns:
        #   0 = agent running, has keys
        #   1 = agent running, no keys
        #   2 = agent not running
        ssh-add -l >/dev/null 2>&1 || [ $? -eq 1 ]
    else
        false
    fi
}

agent_has_keys() {
    ssh-add -l >/dev/null 2>&1
}

agent_load_env() {
    . "$env" >/dev/null
}

agent_start() {
    (umask 077; ssh-agent >"$env")
    . "$env" >/dev/null
}

if ! agent_is_running; then
    agent_load_env
fi

# if your keys are not stored in ~/.ssh/id_rsa or ~/.ssh/id_dsa, you'll need
# to paste the proper path after ssh-add
if ! agent_is_running; then
    agent_start
    ssh-add ~/.ssh/dev-1/region1/id_rsa
    ssh-add ~/.ssh/qa-1/region1/id_rsa
elif ! agent_has_keys; then
    ssh-add ~/.ssh/dev-1/region1/id_rsa
    ssh-add ~/.ssh/qa-1/region1/id_rsa
fi

unset env
```
To remove ssh-agent and associated keys:

**.terminate-ssh-agent**
```shell
#! /bin/bash
if [ "$SSH_AGENT_PID" != "" ]; then
   eval `/usr/bin/ssh-agent -k`
fi
```
## Keyboard Layout Change

**Ubuntu**
```shell
sudo dpkg-reconfigure keyboard-configuration
```
## Timezone settings

timedatectl list-timezones

sudo timedatectl set-timezone Europe/Helsinki

## Public IP Address

To know public IP address:

curl ifconfig.me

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