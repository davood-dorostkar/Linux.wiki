## Make Git server
1. If the user is important, switch to the target user:
```
su theUser
```
2. SSH keys must be in authorized keys, if not set previously. for adding open it:
```
nano ~/.ssh/authorized_keys
```
3. Make the repository as the remote server:
```
git init --bare repository.git
```
4. In the client side, clone the repo (considering the repo is in the `home` of a linux system. for windows server, I do not know the path structure). Example:
```
git clone user@192.168.100.18:repository.git
```