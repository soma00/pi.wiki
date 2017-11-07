(1)raspberry vim config
vim ~/.vimrc
 
set number
syntax on
set tabstop=4

(2)/etc/dhcpcd.conf
interface eth0
static ip_address=192.168.10.150/24
static routers=192.168.10.1
static domain_name_servers=114.114.114.114
