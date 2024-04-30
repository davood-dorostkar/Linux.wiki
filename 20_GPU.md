### verify system
```
lspci | grep -i nvidia
```
```
gcc --version
```
```
nvcc --version
```
### install requirements
```
sudo apt-get install linux-headers-$(uname -r)
```
### install CUDA SDK
```
sudo apt-get update
sudo apt-get install cuda-toolkit
```
```
sudo apt-get install -y cuda-drivers
```
```
sudo apt install nvidia-cuda-toolkit
```
### install NVIDIA driver
choose the latest driver:
```
sudo apt-get install cuda-drivers-<latest>
```
references: [cuda](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html) [cuda secondary](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=22.04&target_type=deb_network)