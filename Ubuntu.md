### 安装远程桌面
先执行共有命令更新、修改缓存、安装xrdp;从planA\B\C选择一种(建议选择B)
#### 共有命令
```
sudo apt update && sudo apt upgrade -y

sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

sudo apt install xrdp -y

sudo adduser xrdp ssl-cert
sudo systemctl restart xrdp
sudo systemctl enable xrdp 
```
#### planA
```
sudo apt install ubuntu-desktop-minimal gnome-terminal -y

echo "gnome-session" > ~/.xsession

sudo apt install gnome-core gnome-terminal -y 
sudo apt install gnome-session gnome-terminal -y
sudo apt install ubuntu-desktop-minimal gnome-terminal -y
sudo apt install ubuntu-desktop -y 
sudo systemctl restart xrdp
#GNOME原版，配置复杂，黑屏等
```
#### planB
```
sudo apt install xfce4 xfce4-goodies -y
echo "xfce4-session" > ~/.xsession
sudo systemctl restart xrdp 
#最优解，内存还是要1G左右
```
#### planC
```
sudo apt install lxqt-core qterminal -y
echo "startlxqt" > ~/.xsession
sudo systemctl restart xrdp 
#内存1G以下也可以，不支持中文，需要自己安装
```

#### 安装字体与浏览器
```
sudo apt install fonts-wqy-zenhei fonts-wqy-microhei fonts-noto-cjk -y
# 刷新系统的字体缓存，让新安装的字体立即生效
fc-cache -fv
sudo apt install falkon
```
#### 使用几天后服务器日志异常处理
```
# 1. 确保以 root 身份手动创建这两个日志文件
sudo touch /var/log/xrdp.log
sudo touch /var/log/xrdp-sesman.log

# 2. 将文件的所有者和所属组强制更改为 xrdp
sudo chown xrdp:xrdp /var/log/xrdp.log
sudo chown xrdp:xrdp /var/log/xrdp-sesman.log

# 3. 赋予充足的读写权限
sudo chmod 644 /var/log/xrdp.log
sudo chmod 644 /var/log/xrdp-sesman.log

# 4. 重新启动 xrdp 服务
sudo systemctl restart xrdp

# 5. 再次查看状态
sudo systemctl status xrdp
```