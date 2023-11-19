### copy to clipboard
```
sudo apt install xsel
```
then
```
ls | xsel -ib
```
for convenience
```
echo "alias copy='xsel -ib'" >> ~/.bashrc
source ~/.bashrc
```