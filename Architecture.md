Version compatibility: 1.9

# High level overview

There are different components with different responsibilities, these are:

## Stereum Launcher
This app is built with electron and vuejs to run locally on a user's desktop. It connects either to the local desktop or to a remote server (virtual machine, vps, dedicated root server, ...) via SSH. When connected it proceeds to perform these steps:
1. Install [control-center-web](https://github.com/stereum-dev/ethereum2-control-center-web) to `/opt/stereum/controlcenter`.
2. Create a `stereum` user with a random, long and complex password.
3. Create an ssh identity for `stereum` user and link it with the controlcenter.
4. Open up the [control-center-web](https://github.com/stereum-dev/ethereum2-control-center-web).

## Control Center
The control center is a web-application designed using [vuejs](https://vuejs.org/) and comes as a docker-container. This docker container is deployed on a Stereum Ethereum Node via the Stereum Launcher. It has two modes, namely `setup` and `control-center`.

### Setup UI
If there is no `/etc/stereum/ethereum2.yaml` file (config file of Stereum Ethereum Node) then the control center will show the setup UI to the user inside the Stereum Launcher. The setup will ask the user several questions and start the process of installing and configuring an Ethereum node, also writing `/etc/stereum/ethereum2.yaml`. After the process is done the user can open the control center UI.

Installation includes setup of [ethereum2-docker-compose](https://github.com/stereum-dev/ethereum2-docker-compose).

### Control Center UI
If there is a `/etc/stereum/ethereum2.yaml` file then the control center will show the control center UI on the Stereum Launcher. This UI enables the user to configure and maintain the Stereum Ethereum Node.

## ethereum2-docker-compose
This [repository](https://github.com/stereum-dev/ethereum2-docker-compose) contains a number of docker-compose configuration templates and also client configurations as well as customizations and directory structure for the Ethereum clients to run with.