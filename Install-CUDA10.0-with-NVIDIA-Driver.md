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
Result = PASSED, then CUDA has been installed. If you reached this step,cuda installation is ok.
install cudnn samples:
```
sudo dpkg -i libcudnn7-doc_7.5.0.56-1+cuda10.0_amd64.deb
cp -r /usr/scr/cudnn_samples_v7 $HOME
make clean && make
```
in the case of error:
Open the file:
/usr/include/cudnn.h

And change the line:
#include “driver_types.h”

to:
#include <driver_types.h>