## List of devices
### hard drives
```
df -h
```
## CPU Temperature
install:
```
sudo apt install lm-sensors

```
check for sensors:
```
sudo sensors-detect
```
update sensros list:
```
sudo systemctl restart kmod
```
see temperatures:
```
watch -n 1 sensors
```
### with GUI:
[freon](https://extensions.gnome.org/extension/1180/freon/)

[sensors](https://extensions.gnome.org/extension/82/cpu-temperature-indicator/)
## HDD temperature
```
sudo apt install hddtemp
hddtemp
sudo hddtemp SATA:/dev/sda
```
## NVMe temperature
```
sudo apt install nvme-cli
sudo nvme list
sudo nvme smart-log /dev/nvme0 | grep temperature
```