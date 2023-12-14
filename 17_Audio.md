### check audio devices
```
pactl list short sinks
pactl list short sources
```
### change default audio device
```
echo 'pactl set-default-sink <device>' >> ~/.bashrc
echo 'pactl set-default-source <device>' >> ~/.bashrc
source ~/.bashrc
```
