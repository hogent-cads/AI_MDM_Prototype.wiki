# Installation 

There are a couple of ways of installing the software:

- Using docker (this is the easiest way)
- Local installation on Linux
- Local installation on Windows

## Installation using Docker

> This section assumes that you have docker installed on your system. [This link](https://docs.docker.com/get-docker/) gives you more information on how to install docker on your system.

### Using Docker Hub

We have a docker image on [docker hub](https://hub.docker.com/u/hogentcads), which you can simply pull using
```
docker pull hogentcads/aimdm
```

Next, start the container using:
```
docker run --publish "8080:80/tcp" --name "aimdm_container" hogentcads/aimdm
```
Note:

- You can change the port `8080` to any port you wish on the host computer.
- You can change the name `aimdm_container` to any name you wish.

The tool is now accessible on [http://localhost:8080/aimdmtool](http://localhost:8080/aimdmtool).


Note:

- You must use the same port that you used when starting the container. In our case we used `8080`.


You can stop the container using.
```
sudo docker container stop aimdm_container
```
Note:

- The name `aimdm_container` must match the name you used when starting the container.
- This command should be executed from a second terminal.

### Building the Image from the Dockerfile

> This section is only relevant is you want to build a docker image from the source code yourself.

- First, obtain a copy of the (github repository)[https://github.com/hogent-cads/AI_MDM_Prototype], e.g. using `git clone`
- Move into the top directory of the project. This directory contains the `Dockerfile`.
- Build the image using:
```
sudo docker build --tag hogentcads/aimdm .
```
- After the image is built, you can start (and stop) it as described in the previous section.

## Local Installation on Linux

### Installation on a fresh Linux System

**!!WARNING!!**
> If you follow the steps below, any existing configuration file for `nginx` will be overwritten!

Note: The following steps were tested on Alma Linux 9.1.

- Obtain a copy of the [installation script](https://raw.githubusercontent.com/hogent-cads/AI_MDM_Prototype/main/install-aimdm.sh), e.g. using `wget` or `curl`.
- Make sure the installation script is executable, e.g. `chmod 755 install-aimdm.sh`
- Run the installation script: `./install-aimdm.sh`
- Make sure the start script is executable, e.g. `chmod 755 start-aimdm.sh`
- Start the tool using: `./start_aimdm.sh`

Stopping the tool can be done by killing the processes running on port `8080` and `8051`.

### Installation on an existing Linux System

> For this section, we assume some proficiency on Linux, since the steps aren't necessarily explained in great detail.

> This section requires quite a large number of manual steps.

- Install required software (you can see the list in [install-aimdm.sh](https://raw.githubusercontent.com/hogent-cads/AI_MDM_Prototype/main/install-aimdm.sh).
  - `git`
  - `nginx`
  - `java` (version 8)
  - `wget`
  - `pip`
  - `gcc`
- Download 4 external files:
  - [zingg.jar](https://github.com/zinggAI/zingg/releases/download/v0.3.4/zingg-0.3.4-SNAPSHOT-spark-3.1.2.tar.gz)
  - [spark.jar](https://github.com/zinggAI/zingg/releases/download/v0.3.4/zingg-0.3.4-SNAPSHOT-spark-3.1.2.tar.gz)
  - [metanome-cli.jar](https://github.com/sekruse/metanome-cli/releases/download/v1.1.0/metanome-cli-1.1.0.jar)
  - [pyro.jar](https://github.com/HPI-Information-Systems/pyro/releases/download/v1.0/pyro-distro-1.0-SNAPSHOT-distro.jar)

TO BE COMPLETED

## Local Installation on Windows

We don't support direct installation on Windows, instead we recommended using a Linux virtual machine.
The combination of Virtualbox and Vagrant works quite well.

### Prerequisites:

- Install Oracle Virtual Box on your machine.
- Install Vagrant from [here](https://developer.hashicorp.com/vagrant/downloads) (choose your platform)
- Make sure you know your Github login and password.
- Make sure you have `git` and `git bash` installed. If not install `git` and `gitbash` from [here](https://git-scm.com/downloads)

### Steps to Install the AI_MDM tool

- Create a directory for the tool.
- Download the `Vagrantfile` from [here](https://raw.githubusercontent.com/hogent-cads/AI_MDM_Prototype/main/Vagrantfile) `Vagrantfile` (not `Vagrant.txt`!)
- Download `install-aimdm.sh` from  [here](https://raw.githubusercontent.com/hogent-cads/AI_MDM_Prototype/main/install-aimdm.sh) `install-aimdm.sh`.
- Open Git Bash from the directory were you saved both files.
- Issue the following commands in the bash shell:
  - `vagrant up`, to boot the virtual machine
  - `vagrant ssh` to log in to the virtual machine. You now get a prompt like `[vagrant@localhost ~]`.
  - Copy the installation file to the current directory `cp /vagrant/install-aimdm.sh .`
  - Install the utility `dos2unix` using `sudo dnf install dos2unix`
  - Convert the installation file to unix format `dos2unix install-aimdm.sh`
  - Make sure the installation file is executable `chmod 755 install-aimdm.sh`
  - Run the installation file: `./install-aimdm.sh`
  - Change into the directory where the tool is installed `cd AI_MDM_Prototype/`
  - Start the tool `./start-aimdm.sh`
- You can now minimize the bash window if you wish so.
- From a web browser on your windows machine access the tool at [localhost:80/aimdmtool](http://localhost:80/aimdmtool).





















