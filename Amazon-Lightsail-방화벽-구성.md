Amazon Lightsail은 EC2를 사용할 때처럼 security group 기능을 제공하지 않음. 따라서 nginx 또는 iptables를 통해 직접 방화벽을 설정해주어야 함.
개발 서버의 경우 public하게 오픈되어 있을 필요가 없으므로 전체 차단 및 특정 IP만 오픈함
```
ubuntu@ip-172-26-5-42:~$ sudo iptables -I INPUT -p tcp -s 122.42.158.207/32 --dport 80 -j ACCEPT
ubuntu@ip-172-26-5-42:~$ sudo iptables -I INPUT -p tcp -s 39.7.54.66/32 --dport 80 -j ACCEPT
ubuntu@ip-172-26-5-42:~$ sudo iptables -I INPUT -p tcp -s 223.39.188.238/32 --dport 80 -j ACCEPT
ubuntu@ip-172-26-5-42:~$ sudo iptables -I INPUT -p tcp -s 123.98.168.81/32 --dport 80 -j ACCEPT
ubuntu@ip-172-26-5-42:~$ sudo iptables -nL
Chain INPUT (policy ACCEPT)
target     prot opt source               destination
ACCEPT     tcp  --  123.98.168.81        0.0.0.0/0            tcp dpt:80
ACCEPT     tcp  --  223.39.188.238       0.0.0.0/0            tcp dpt:80
ACCEPT     tcp  --  39.7.54.66           0.0.0.0/0            tcp dpt:80
ACCEPT     tcp  --  122.42.158.207       0.0.0.0/0            tcp dpt:80
DROP       tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:80
DROP       all  --  123.123.123.123      0.0.0.0/0

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination
ubuntu@ip-172-26-5-42:~$
```