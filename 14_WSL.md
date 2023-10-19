### install default ubuntu
```
wsl --install
```
### list online versions
```
wsl -l --online
```
### list installed versions
```
wsl -l -v
```
### set as default version
```
wsl --set-default <Name>
```
### run in home directory
```
wsl ~
```
### run as a user
```
wsl -i <user>
```
### stop a distro
```
wsl --terminate <Distribution Name>
```
### import and export as .tar
```
wsl --export <Distribution Name> <FileName>
wsl --import <Distribution Name> <InstallLocation> <FileName>
```
### uninstall a dirsto
```
wsl --unregister <DistributionName>
```
[reference](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)