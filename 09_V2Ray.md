### install v2ray
```
sudo apt update
sudo apt install wget
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-release.sh)
bash <(curl -L https://raw.githubusercontent.com/v2fly/fhs-install-v2ray/master/install-dat-release.sh)
```
https://github.com/v2fly/fhs-install-v2ray

### install x-ui and setup
```
wget https://raw.githubusercontent.com/vaxilu/x-ui/master/install.sh
bash install.sh
x-ui start
```
https://github.com/iranxray/hope/blob/main/install-xui.md
https://github.com/iranxray/hope/blob/main/create-configs.md
https://github.com/iranxray/hope/blob/main/create-trojan.md

### setup certificates
```
apt-get install openssl
openssl req -x509 -newkey rsa:4096 -keyout privkey.pem -out fullchain.pem -sha256 -days 365 -nodes
chmod ugo+rwx fullchain.pem
chmod ugo+rwx privkey.pem
echo "$(pwd)/fullchain.pem"
echo "$(pwd)/privkey.pem"
```
https://github.com/iranxray/hope/blob/main/create-tsl-certificate.md

### start and add to startup
```
systemctl enable v2ray
systemctl start v2ray
systemctl status v2ray
```

other:

https://seakfind.github.io/

https://medium.com/@antelle/how-to-generate-a-self-signed-ssl-certificate-for-an-ip-address-f0dd8dddf754

https://raw.githubusercontent.com/antelle/generate-ip-cert/master/generate-ip-cert.sh

https://nodeployfriday.com/posts/self-signed-cert/

https://guide.v2fly.org/en_US/prep/install.html

