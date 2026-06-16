### 安装远程桌面
```
sudo apt update && sudo apt upgrade -y

sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

sudo apt install ubuntu-desktop-minimal gnome-terminal -y

sudo apt install xrdp -y

sudo adduser xrdp ssl-cert
echo "gnome-session" > ~/.xsession
sudo systemctl restart xrdp
sudo systemctl enable xrdp 

sudo apt install gnome-core gnome-terminal -y 
sudo apt install gnome-session gnome-terminal -y
sudo apt install ubuntu-desktop-minimal gnome-terminal -y
sudo apt install ubuntu-desktop -y 
```
### planB
```
sudo apt install xfce4 xfce4-goodies -y
echo "xfce4-session" > ~/.xsession
sudo systemctl restart xrdp 
```
### planC
```
sudo apt install lxqt-core qterminal -y
echo "startlxqt" > ~/.xsession
sudo systemctl restart xrdp 
```