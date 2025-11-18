## Device Info
[full description](https://www.tomshardware.com/how-to/monitor-cpu-and-ram-in-linux)
### Brief info of all devices
```
sudo lshw -short
```
### More detailed info
```
sudo lshw
```
```
sudo dmidecode
```
### CPU
```
cat /proc/cpuinfo
```
```
lscpu
```
### hard drives
```
df -h
```
### GUI apps
```
sudo apt install bashtop
```
### GPU
```
sudo apt update
sudo apt install cmake build-essential git libncurses5-dev libncursesw5-dev libdrm-dev pkg-config libudev-dev libsystemd-dev
git clone https://github.com/Syllo/nvtop.git
cd nvtop
mkdir build && cd build

cmake .. \
  -DBUILD_NVIDIA=ON \
  -DBUILD_AMD=OFF \
  -DBUILD_INTEL=OFF
make -j$(nproc)
sudo make install
nvtop --version
```

## Temp Monitor
### CPU 
install:
```
sudo apt install lm-sensors

```
check for sensors:
```
sudo sensors-detect
```
update sensors list:
```
sudo systemctl restart kmod
```
see temperatures:
```
watch -n 1 sensors
```
**with GUI:**

[freon](https://extensions.gnome.org/extension/1180/freon/)

[sensors](https://extensions.gnome.org/extension/82/cpu-temperature-indicator/)
### HDD 
```
sudo apt install hddtemp
hddtemp
sudo hddtemp SATA:/dev/sda
```
### NVMe 
```
sudo apt install nvme-cli
sudo nvme list
sudo nvme smart-log /dev/nvme0 | grep temperature
```