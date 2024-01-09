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
docker container stop aimdm_container
```
Note:

- The name `aimdm_container` must match the name you used when starting the container.
- This command should be executed from a second terminal.

### Building the Image from the Dockerfile

> This section is only relevant is you want to build a docker image from the source code yourself.

- First, obtain a copy of the [github repository](https://github.com/hogent-cads/AI_MDM_Prototype), e.g. using `git clone`
- Move into the top directory of the project. This directory contains the `Dockerfile`.
- Build the image using:
```
docker build --tag hogentcads/aimdm .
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
- The installation script will create a directory `AI_MDM_Prototype` in the current directory.  This directory contains the tool. Move into this directory.
- The `AI_MDM_Prototype` directory contains the script `start-aimdm.sh` to start the tool. Make sure the start script is executable, e.g. `chmod 755 start-aimdm.sh`
- Start the tool using: `./start-aimdm.sh`

Stopping the tool can be done by killing the processes running on port `8080` and `8051`.

### Installation on an existing Linux System

> For this section, we assume some proficiency on Linux, since the steps aren't necessarily explained in great detail.

> This section requires quite a large number of manual steps.

- Install required software (you can see the list in [install-aimdm.sh](https://raw.githubusercontent.com/hogent-cads/AI_MDM_Prototype/main/install-aimdm.sh)).
  - `git`
  - `nginx`
  - `java` (version 8)
  - `wget`
  - `pip`
  - `gcc`
- Download 4 external files:
  - [zingg.tar.gz](https://github.com/zinggAI/zingg/releases/download/v0.3.4/zingg-0.3.4-SNAPSHOT-spark-3.1.2.tar.gz)
  - [spark.tar.gz](https://github.com/zinggAI/zingg/releases/download/v0.3.4/zingg-0.3.4-SNAPSHOT-spark-3.1.2.tar.gz)
  - [metanome-cli.jar](https://github.com/sekruse/metanome-cli/releases/download/v1.1.0/metanome-cli-1.1.0.jar)
  - [pyro.jar](https://github.com/HPI-Information-Systems/pyro/releases/download/v1.0/pyro-distro-1.0-SNAPSHOT-distro.jar)
- Download the software from the [github repository](https://github.com/hogent-cads/AI_MDM_Prototype), e.g. using `git clone`.
- In the `AI_MDM_Prototype` directory, create a directory `external`.
  - Unpack `zingg.tar.gz` and `spark.tar.gz` in the `external` directory.
  - Create symbolic links in the `external` directory so that we have directories named `zingg` and `spark` that point to the directories created by unpacking the archives.
  - Create a directory `metanome-utils` in the `external` directory and move the `metanome-cli.jar` and `pyro.jar` files into this directory.
  - After doing this, you should have the following directory structure:
```bash
[vagrant@localhost AI_MDM_Prototype]$ ls -l external/
total 4
drwxr-xr-x.  2 vagrant vagrant   79 Oct  9 07:32 metanome-utils
lrwxrwxrwx.  1 vagrant vagrant   25 Oct  9 07:32 spark -> spark-3.1.2-bin-hadoop3.2
drwxr-xr-x. 13 vagrant vagrant 4096 Oct  9 07:32 spark-3.1.2-bin-hadoop3.2
lrwxrwxrwx.  1 vagrant vagrant   11 Oct  9 07:32 zingg -> zingg-0.3.4
drwxr-xr-x. 10 vagrant vagrant  187 Oct  9 07:32 zingg-0.3.4
```
and
```bash	
[vagrant@localhost AI_MDM_Prototype]$ ls -l external/metanome-utils/
total 121236
-rw-r--r--. 1 vagrant vagrant 79369275 Dec  8  2021 metanome-cli-1.1.0.jar
-rw-r--r--. 1 vagrant vagrant 44770832 Dec  6  2021 pyro-distro-1.0-SNAPSHOT-distro.jar
```
- Next, install `miniconda` to create a virtual environment to install the Python packages into, e.g. using
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -b
source ./miniconda3/etc/profile.d/conda.sh
``` 
- Create a virtual environment and install the required Python packages, .e.g using
```bash
conda create -y -n aimdm python=3.10
conda activate aimdm
pip install -r requirements.txt gunicorn gunicorn[gevent]
```
- Adapt the `zingg.sh` script so that the virtual environment is activated before running the `zingg` command.
```bash
sed -i '/SPARK_HOME\/bin\/spark-submit/i source \/home\/vagrant\/miniconda3\/etc\/profile.d\/conda.sh && conda activate aimdm' AI_MDM_Prototype/external/zingg/scripts/zingg.sh
```

> Note, you may need to adapt the path to the `conda.sh` script in the command above.

- Finally, you may wish to use `nginx` as a reverse proxy.
  - Make sure `nginx` is installed.
  - In the `nginx` configuration file, add the following to forward request to `/aimdmtool` to the streamlit server:
```
location /aimdmtool {
          proxy_pass http://127.0.0.1:8501;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header Host $http_host;
          proxy_redirect off;
          proxy_http_version 1.1;
          proxy_set_header Upgrade $http_upgrade;
          proxy_set_header Connection "upgrade";
        }
```
  - You may also wish to change the value of `client_max_body_size` to a larger value, e.g. `100M` or `200M`, otherwise you may get an error when uploading large files.
  - Make sure `nginx` is running and restart it to make sure the configuration changes are applied.
- Start the tool using `./start-aimdm.sh` in the `AI_MDM_Prototype` directory.


## Local Installation on Windows

We don't support direct installation on Windows, instead we recommended using a Linux virtual machine.
The combination of Virtualbox and Vagrant works quite well.

### Prerequisites

- Install Oracle Virtual Box on your machine.
- Install Vagrant from [here](https://developer.hashicorp.com/vagrant/downloads) (choose your platform)
- Make sure you know your Github login and password.
- Make sure you have `git` and `git bash` installed. If not install `git` and `gitbash` from [here](https://git-scm.com/downloads)

### Steps to Install the AI_MDM tool

- Create a directory for the tool.
- Download the `Vagrantfile` from [here](https://raw.githubusercontent.com/hogent-cads/AI_MDM_Prototype/main/Vagrantfile) `Vagrantfile` (not `Vagrant.txt`!)
- Download `install-aimdm.sh` from  [here](https://raw.githubusercontent.com/hogent-cads/AI_MDM_Prototype/main/install-aimdm.sh) `install-aimdm.sh`.
- Open Git Bash from the directory were you saved both files, e.g. by right-clicking in Windows explorer from this directory.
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





















