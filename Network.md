### 一、考核知识点

1)  DNS、Web服务器的配置

2)   交换机、路由器的基本配置

3)   静态路由与默认路由的配置

4)   动态路由协议 RIP V2 的配置 

5)  IP 地址的规划与子网的划分 

6)   基于交换机端口 VLAN 的划分 

7)   利用路由器实现 VLAN 之间的通信

8)  NAT网络地址转换的配置 



### 二、拓扑图

### 三、配置要求

子网计算器 

[http://www.vlsm-calc.net/?lang=zh](http://www.vlsm-calc.net/?lang=zh)

##### 1）添加Net2到R2的连接链路。

##### 2）企业网内使用私有地址块172.16.x.0/24，请进行 IP 地址规划，要求使用最优化原则（VLSM）进行子网划分，且规模大的网络使用编号小的IP地址块。路由器接口的 IP 地址为该子网中最大的 IP 地址，主机IP地址从该子网的最小IP地址开始分配。 

```
Net 60 hosts
172.16.10.1
255.255.255.192
172.16.10.62
210.38.100.2

Net 40 hosts
172.16.10.65
255.255.255.192
172.16.10.126
210.38.100.2

Net 16 hosts
172.16.10.129
255.255.255.224
172.16.10.158
210.38.100.2

Net 8 hosts
172.16.10.161
255.255.255.240
172.16.10.174
210.38.100.2

DNS-Server
210.38.100.2
255.255.255.0
210.38.100.1

Web-Server1
210.38.100.3
255.255.255.0
210.38.100.1

Web-Server2
210.38.100.4
255.255.255.0
210.38.100.1



ISR-Router
int fa0/0
ip address 210.38.100.1 255.255.255.0
no shu
int se0/0/0
ip address 210.100.22.2 255.255.255.252
no shu

R1-Router
int se0/0/0
ip address 210.100.22.1 255.255.255.252
no shu
int fa0/1
ip address 172.16.10.182 255.255.255.252
no shu
int fa0/0
ip address 172.16.10.178 255.255.255.252

R2-Router
int fa0/0
ip address 172.16.10.177 255.255.255.252
no shu
int fa0/1
ip address 172.16.10.62 255.255.255.192
no shu
int eth0/0/0
ip address 172.16.10.158 255.255.255.224
no shu

R3-Router
int fa0/0
ip address 172.16.10.181 255.255.255.252
no shu
int fa1/0
ip address 172.16.10.126 255.255.255.192
no shu
int fa6/0
ip address 172.16.10.174 255.255.255.240
no shu

```

##### 3）为交换机S1配置IP地址和默认网关信息，IP地址使用本子网的次大IP地址。

```
int vlan 1
ip address 172.16.10.61 255.255.255.192
no shu
exit
ip default-gateway 172.16.10.62
```

##### 4）按照上述要求，给网络中的PC机、服务器和路由器设置 IP 地址。其中拓扑图中的x、y值为某指定值。

##### 5) 在交换机VLAN-Switch上创建vlan10和vlan20，并将f0/1-12号端口加入到vlan10中，将f0/13-24号端口加入到vlan20中。

```
vlan 10
exit
vlan 20
exit
int range f0/1-12
swithchport mode access
switchport access vlan 10
exit
int range f0/13-24
swithchport mode access
switchport access vlan 20
exit

show vlan //查看 vlan 配置
```

##### 6）将路由器R1~3的主机名改为你的名字拼音，如“R1-zhangsan”。

```
R1-Router
hostname R1-zhangsan

R2-Router
hostname R2-zhangsan

R3-Router
hostname R3-zhangsan
```

##### 7）在R1配置默认路由指向ISP-Router。

```
ip route 0.0.0.0 0.0.0.0 210.100.10.2
```

##### 8）在R1、R2、R3上使用 RIPv2动态路由协议，配置各个路由器相应的被动接口，在相应路由器上启用分发默认路由功能。

```
R1-Router:
route rip
version 2
no auto-summary
network 172.16.0.0 
default-information originate

int f0/0
ip nat inside
no shu
exit
int f0/1
ip nat inside
no shu
exit
interface s0/0/0
ip nat outside
no shu
exit

R2-Router:
route rip 
version 2
no auto-summary
network 172.16.0.0
passive-interface f0/1
passive-interface e0/0/0

R3-Router:
route rip
version 2
no auto-summary
network 172.16.0.0
passive-interface f1/0
passive-interface f6/0

show running-config // 路由器运行配置
```

##### 9) 在R1上启用NAT。

```
access-list 1 permit 172.16.10.0 0.0.0.255
ip nat inside source list 1 interface s0/0/0 overload
```

##### 10）在路由器R1上设置特权模式的密码和telnet远程登录密码，密码统一为：helloworld。

```
enable secret hello123
line vty 0 4
password hello123
login
```

##### 11）要求企业网所有的PC 能互联互通，并且都能够使用浏览器通过域名访问Web服务器。

记得配 DNS
