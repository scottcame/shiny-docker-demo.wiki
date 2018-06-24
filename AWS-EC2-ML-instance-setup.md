### Steps for setting up an AWS EC2 instance for Docker+R+Keras

Based loosely on: https://github.com/NVIDIA/nvidia-docker (docker setup)

Start by launching a p2.xlarge instance with Ubuntu 16.04. Then follow the steps in each section below (via ssh into the instance, using the key pair you selected at launch).

#### Set up Docker

Original instructions: https://docs.docker.com/install/linux/docker-ce/ubuntu/

1. `sudo apt-get update`
1. `sudo apt-get install apt-transport-https ca-certificates curl software-properties-common`
1. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
1. `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"`
1. `sudo apt-get update`
1. `sudo apt-get install -y docker-ce`
1. `sudo usermod -aG docker $USER`
1. `sudo reboot`

(wait for reboot...usually takes 30-60 seconds)

Test: `$ docker run hello-world`

#### Install NVIDIA drivers

Original instructions: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/install-nvidia-driver.html#obtain-nvidia-driver-linux

1. `sudo apt-get upgrade -y linux-aws`
1. `sudo reboot`

(wait for reboot)

1. `sudo apt-get install -y gcc make linux-headers-$(uname -r)`
1. `cd /tmp`
1. `curl -O http://us.download.nvidia.com/tesla/384.145/NVIDIA-Linux-x86_64-384.145.run`
1. `sudo /bin/sh ./NVIDIA-Linux-x86_64-384.145.run` Note: accept (OK) the popups regarding guessing at the X Windows library location, and 32-bit compatibility.
1. `rm NVIDIA-Linux-x86_64-384.145.run`
1. `sudo apt-get remove --purge -y gcc make linux-headers-$(uname -r)`
1. `sudo apt-get autoremove -y`
1. `sudo apt-get autoclean -y`
1. `sudo reboot`

(wait for reboot)

Test driver install: `$ nvidia-smi`

#### Setup NVIDIA Docker runtime

Original instructions: https://github.com/NVIDIA/nvidia-docker

1. `curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -`
1. `distribution=$(. /etc/os-release;echo $ID$VERSION_ID)`
1. `curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list`
1. `sudo apt-get update`
1. `sudo apt-get install -y nvidia-docker2`
1. `sudo pkill -SIGHUP dockerd`

Test: `sudo nvidia-container-cli --load-kmods info`
And: `docker run --rm --runtime=nvidia -ti nvidia/cuda`

Note that to run containers with the GPU available, you have to use the nvidia runtime


