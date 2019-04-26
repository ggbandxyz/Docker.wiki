
### centos 7.6 防火墙设置

1.启动防火墙

systemctl start firewalld 

2.禁用防火墙

systemctl stop firewalld

3.设置开机启动

systemctl enable firewalld

4.停止并禁用开机启动

systemctl disable firewalld

5.重启防火墙

firewall-cmd --reload

6.查看指定区域所有打开的端口

firewall-cmd --zone=public --list-ports

7.在指定区域打开端口（记得重启防火墙）

firewall-cmd --zone=public --add-port=80/tcp(永久生效再加上 --permanent)
    说明：
    –zone 作用域
    –add-port=8080/tcp 添加端口，格式为：端口/通讯协议
    –permanent #永久生效，没有此参数重启后失效
### 