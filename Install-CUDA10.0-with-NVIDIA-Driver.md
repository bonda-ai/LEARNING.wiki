check graphic card:
```
 lspci | grep -i nvidia
```

you have to install driver 410 for nvidia graphic card:

```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
sudo apt-get install nvidia-driver-410
```
download these files:
```
cuda_10.0.130_410.48_linux.run
libcudnn7_7.5.0.56-1+cuda10.0_amd64.deb
libcudnn7-dev_7.5.0.56-1+cuda10.0_amd64
```
make and run cuda samples:
```
cd ~/NVIDIA_CUDA-10.0_Samples
make
cd ~/NVIDIA_CUDA-10.0_Samples/bin/x86_64/linux/release
./deviceQuery

```