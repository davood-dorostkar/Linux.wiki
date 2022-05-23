## Display Manager
```
grep 'ExecStart=' /etc/systemd/system/display-manager.service
```
```
sudo apt-get install lightdm
sudo apt-get remove lightdm
```
### switch between installed DMs
```
sudo dpkg-reconfigure gdm3
```
## Managing display outputs:
[xrandr](https://wiki.archlinux.org/title/xrandr)

set an output as default and disable others:
```
xrandr --output DSI-1 --off --output DP-1 --off --output HDMI-1 --off --output DP-2 --off --output HDMI-2 --primary --mode 1920x1080 --rate 60
```