

```bash
# 如果不加-s，限定是总速率
iptables -A INPUT -m limit -s 192.168.3.106 --limit 5/sec -j ACCEPT  
iptables -A INPUT -s 192.168.3.106 -j DROP

iptables -A INPUT -p tcp --dport 22 -m hashlimit --hashlimit-name ssh --hashlimit 5/sec --hashlimit-burst 10 --hashlimit-mode srcip -j ACCEPT

iptables -A INPUT -p tcp --dport 22 -j DROP
```

### 清空所有规则

```
iptables -F
iptables -X
iptables -t nat -F
iptables -t nat -X
iptables -t mangle -F
iptables -t mangle -X
iptables -P INPUT ACCEPT
iptables -P OUTPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -t raw -F
iptables -t raw -X
```

### 实现对总流量限制、TCP流量限制、SYN包限制、ACK包限制

```bash
#!/bin/bash
iptables -N all-chain  
# 用来限制总流量/IP
iptables -N tcp-chain  # 限制tcp流量/IP
iptables -N SYN-chain  # 限制SYN包流量/IP
iptables -N ACK-chain  # 限制ACK包流量/IP 
iptables -N all-limit  # 限制总触发阀值
iptables -N tcp-limit  # 限制tcp总触发阀值
iptables -N SYN-limit  # 限制SYN总触发阀值
iptables -N ACK-limit  # 限制ACK总触发阀值 
#  INPUT-chain
iptables -A INPUT -s 127.0.0.1 -j ACCEPT  # 本机访问本机的所有数据包放行 
iptables -A INPUT -j all-chain  # 所有流量转到all-chain处理 
iptables -A INPUT -j tcp-chain  # tcp流量转到tcp-chain 
iptables -A INPUT -p tcp --syn -j SYN-chain  # 第一次发送的SYN包转到SYN-chain 
iptables -A INPUT -p tcp --tcp-flags ALL ACK -j ACK-chain  # 所有ACK包转到ACK-chain 
#  FORWARD-chain
iptables -A FORWARD -s 127.0.0.1 -j ACCEPT  # 本机访问本机的所有数据包放行 
iptables -A FORWARD -j all-chain  # 所有流量转到all-chain处理 
iptables -A FORWARD -j tcp-chain  # tcp流量转到tcp-chain 
iptables -A FORWARD -p tcp --syn -j SYN-chain  # 第一次发送的SYN包转到SYN-chain 
iptables -A FORWARD -p tcp --tcp-flags ALL ACK -j ACK-chain  # 所有ACK包转到ACK-chain 
#  all-chain总流量限制
iptables -A all-chain -j all-limit
iptables -A all-chain -m hashlimit --hashlimit-name all-chain --hashlimit 300/sec --hashlimit-burst 300 --hashlimit-mode srcip -j RETURN
# 日志记录，限制每分钟最多记录三次，防止日志爆炸
iptables -A all-chain -m limit --limit 3/min -j LOG --log-prefix="Probable ddos:all-chain"iptables -A all-chain -j DROP 
#  all-limit
iptables -A all-limit -m limit --limit 10000/sec --limit-burst 5000 -j RETURNiptables -A all-limit -j DROP 
#  tcp-chain总流量限制
iptables -A tcp-chain -j tcp-limit
iptables -A tcp-chain -m hashlimit --hashlimit-name tcp-chain --hashlimit 80/sec --hashlimit-burst 80 --hashlimit-mode srcip -j RETURN
iptables -A tcp-chain -m limit --limit 3/min -j LOG --log-prefix="Probable ddos:tcp-chain"
iptables -A tcp-chain -j DROP 
#  tcp-limit
iptables -A tcp-limit -m limit --limit 100/sec --limit-burst 100 -j RETURN
iptables -A tcp-limit -j DROP 
#  SYN-chain总流量限制
iptables -A SYN-chain -j SYN-limit
iptables -A SYN-chain -m hashlimit --hashlimit-name SYN-chain --hashlimit 30/sec --hashlimit-burst 30 --hashlimit-mode srcip -j ACCEPT
iptables -A SYN-chain -m limit --limit 3/min -j LOG --log-prefix="Probable ddos:SYN-chain"
iptables -A SYN-chain -j DROP 
#  SYN-limit
iptables -A SYN-limit -m limit --limit 25/sec --limit-burst 25 -j RETURN
iptables -A SYN-limit -j DROP 
#  ACK-chain总流量限制
iptables -A ACK-chain -j ACK-limit
iptables -A ACK-chain -m hashlimit --hashlimit-name ACK-chain --hashlimit 30/sec --hashlimit-burst 30 --hashlimit-mode srcip -j ACCEPT
iptables -A ACK-chain -m limit --limit 3/min -j LOG --log-prefix="Probable ddos:ACK-chain"iptables -A ACK-chain -j DROP 
#  ACK-limit
iptables -A ACK-limit -m limit --limit 25/sec --limit-burst 25 -j RETURN
iptables -A ACK-limit -j DROP
```



## 参考

* TC(Traffic Control)命令—linux自带高级流控：https://cloud.tencent.com/developer/article/1409664
* https://blog.csdn.net/qq_29113041/article/details/83625275