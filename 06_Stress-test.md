## Install
```
sudo apt-get install stress
```
## Test
```
uptime && sudo stress --cpu 4 --io 3 --vm 2 --vm-bytes 256M --timeout 20s && uptime
```
## GPU stress test
```
sudo apt install glmark2
glmark2
```
[other testers](https://www.maketecheasier.com/stress-test-graphics-card-linux/)
## GUI tester
[app](https://ubunlog.com/en/gtkstresstesting-realiza-pruebas-de-estres/)