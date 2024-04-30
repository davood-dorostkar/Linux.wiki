### verify system
```
lspci | grep -i nvidia
```
```
gcc --version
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
### install NVIDIA driver
choose the latest driver:
```
sudo apt-get install cuda-drivers-<latest>
```
references: [cuda](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)