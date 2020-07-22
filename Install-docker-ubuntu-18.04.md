1-install docker
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
apt-cache policy docker-ce
sudo apt-get install -y docker-ce
sudo systemctl status docker
```
2-install nvidia docker
```
export distribution=ubuntu18.04
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
sudo apt-get install -y nvidia-docker2
sudo pkill -SIGHUP dockerd
```
run container :
```
docker run --runtime=nvidia --rm nvidia/cuda nvidia-smi
```
useful links:

<https://github.com/NVIDIA/nvidia-docker>

<https://chunml.github.io/ChunML.github.io/project/Installing-NVIDIA-Docker-On-Ubuntu-16.04>

<https://www.sicara.ai/blog/2017-11-28-set-tensorflow-docker-gpu>

<https://github.com/NVIDIA/nvidia-docker/issues/1186>