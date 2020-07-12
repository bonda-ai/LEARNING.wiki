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
inatLL CUDA
```
    sudo chmod +x  cuda_10.0.130_410.48_linux.run
    sudo ./cuda_10.0.130_410.48_linux.run
```
    
POST-INSTALL set coda path
```
    export CUDA_HOME=/usr/local/cuda-10.0
    export LD_LIBRARY_PATH=${CUDA_HOME}/lib64:$LD_LIBRARY_PATH

    PATH=${CUDA_HOME}/bin:${PATH}
    export PATH
```
    #make .conf file,Add following lines to the file and save it:
```
    sudo nano /etc/ld.so.conf.d/cuda.conf

    /usr/local/cuda/lib64
    /usr/local/cuda/lib
```
    #Run ldconfig:

    sudo ldconfig
    (CUDNN INSTALL)

    #First, get the CUDNN stuff from NVIDIA. https://developer.nvidia.com/cuDNN.Then
```
    tar -xzvf cudnn-X.Y.tgz
    cd cudnn-X.Y/cuda
    sudo cp -r * /usr/local/cuda-8.0
    sudo ldconfig

```

make and run cuda samples:
```
cd ~/NVIDIA_CUDA-10.0_Samples
make

###need to restart the computer###

cd ~/NVIDIA_CUDA-10.0_Samples/bin/x86_64/linux/release
./deviceQuery

```
Result = PASSED, then CUDA has been installed. If you reached this step,cuda installation is ok.
install cudnn samples:
```
sudo dpkg -i libcudnn7-doc_7.5.0.56-1+cuda10.0_amd64.deb
cp -r /usr/scr/cudnn_samples_v7 $HOME
cd $HOME/cudnn_samples_v7/mnistCUDNN
make clean && make
./mnistCUDNN
```
in the case of error:
Open the file:
/usr/include/cudnn.h

And change the line:
#include “driver_types.h”

to:
#include <driver_types.h>

if error like this
./mnistCUDNN: error while loading shared libraries: libcudart.so.10.0: cannot open shared object file: No such file or directory
cuda path is not set do POST-INSTALL set cuda path