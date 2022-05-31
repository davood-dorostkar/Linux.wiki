## stress
```
sudo apt-get install stress
```
```
uptime && sudo stress --cpu 4 --io 3 --vm 2 --vm-bytes 256M --timeout 20s && uptime
```
## stress-ng
[doc](http://manpages.ubuntu.com/manpages/bionic/man1/stress-ng.1.html)

stress cpu with `max` number of cpus, `40%` load, and `20s` timeout:
```
stress-ng -c 0 -l 40 -t 20
```
## GPU stress test
```
sudo apt install glmark2
glmark2
```
[other testers](https://www.maketecheasier.com/stress-test-graphics-card-linux/)
## GUI tester
[app](https://ubunlog.com/en/gtkstresstesting-realiza-pruebas-de-estres/)