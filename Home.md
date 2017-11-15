(1)# raspberry vim config# 
vim ~/.vimrc
 
set number
syntax on
set tabstop=4

(2)/etc/dhcpcd.conf
interface eth0
static ip_address=192.168.10.150/24
static routers=192.168.10.1
static domain_name_servers=114.114.114.114

(3)/boot/overlays/pi3-miniuart-bt-overlay.dtb

(4)/boot/config.txt
dtoverlay=pi3-miniuart-bt-overlay

(5)/boot/cmdline.txt
console=serial0,115200
