# iptables 防火墙完整使用指南

iptables 是 Linux 系统中最常用的防火墙工具，用于控制网络数据包的过滤和转发。

## 📋 目录

- [基本概念](#基本概念)
- [基本语法](#基本语法)
- [常用选项](#常用选项)
- [查看规则](#查看规则)
- [添加规则](#添加规则)
- [删除规则](#删除规则)
- [修改规则](#修改规则)
- [常用场景示例](#常用场景示例)
- [NAT 配置](#nat-配置)
- [端口转发](#端口转发)
- [规则持久化](#规则持久化)
- [实用脚本](#实用脚本)
- [故障排查](#故障排查)
- [命令速查表](#命令速查表)



## 基本概念


### 四表五链

#### 四个表（Tables）——按优先级排序

**1. raw 表**
- 功能：关闭连接追踪
- 链：PREROUTING, OUTPUT

**2. mangle 表**
- 功能：修改数据包头部（TTL、TOS 等）
- 链：PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING

**3. nat 表**
- 功能：网络地址转换（SNAT、DNAT）
- 链：PREROUTING, OUTPUT, POSTROUTING

**4. filter 表（默认）**
- 功能：过滤数据包（允许/拒绝）
- 链：INPUT, FORWARD, OUTPUT

#### 五个链（Chains）——数据包处理流程

- **PREROUTING**：数据包进入网卡后，路由判断前
- **INPUT**：数据包目标为本机
- **FORWARD**：数据包经过本机转发
- **OUTPUT**：本机产生的数据包，外出
- **POSTROUTING**：数据包离开网卡前，路由判断后


### 数据包流程图

```
                          ┌──────────────┐
                          │   本机应用程序 │
                          └──────┬───────┘
                                 │
                                 ▼
                          ┌──────────────┐
                          │    OUTPUT    │
                          └──────┬───────┘
                                 │
                    ┌────────────┴────────────┐
                    │ 目标为本机               │ 目标为外部
                    ▼                         ▼
             ┌──────────────┐          ┌──────────────┐
             │    INPUT     │          │ POSTROUTING  │
             └──────┬───────┘          └──────┬───────┘
                    │                         │
                    ▼                         ▼
             本地进程接收               离开网卡 → 外部


  外部 ──→ ┌──────────────┐
           │  PREROUTING  │
           └──────┬───────┘
                  │
        ┌─────────┴─────────┐
        │ 目标为本机         │ 目标为其他主机
        ▼                   ▼
  ┌──────────────┐    ┌──────────────┐
  │    INPUT     │    │   FORWARD    │
  └──────┬───────┘    └──────┬───────┘
         │                   │
         ▼                   ▼
   本地进程接收        ┌──────────────┐
                       │ POSTROUTING  │
                       └──────┬───────┘
                              │
                              ▼
                       离开网卡 → 外部
```

四条路径一句话总结：  

| 路径 | 经过的链 |
|------|----------|
| 本机 → 本机 | `OUTPUT` → `INPUT` |
| 本机 → 外部 | `OUTPUT` → `POSTROUTING` |
| 外部 → 本机 | `PREROUTING` → `INPUT` |
| 外部 → 转发 → 外部 | `PREROUTING` → `FORWARD` → `POSTROUTING` |



## 基本语法

```bash
iptables [-t 表名] 命令 [链名] [规则匹配条件] [-j 动作]
```

**语法说明：**

| 部分 | 说明 | 示例 |
|------|------|------|
| `-t 表名` | 指定表（默认 filter） | `-t nat`, `-t mangle` |
| `命令` | 对链的操作 | `-A`, `-I`, `-D`, `-L` |
| `链名` | 指定链 | `INPUT`, `OUTPUT`, `FORWARD` |
| `匹配条件` | 数据包特征 | `-s`, `-d`, `-p`, `--dport` |
| `-j 动作` | 处理动作 | `ACCEPT`, `DROP`, `REJECT` |

REJECT 和 DROP 的核心区别在于：是否通知发送方，选 DROP：静默丢弃数据包，发送方得不到任何回应，选 REJECT：丢弃数据包的同时，向发送方回送一个错误报文



## 常用选项


### 命令选项

| 选项 | 说明 | 示例 |
|------|------|------|
| `-A` | 追加规则到链末尾 | `iptables -A INPUT ...` |
| `-I` | 插入规则到链首或指定位置 | `iptables -I INPUT 1 ...` |
| `-D` | 删除规则 | `iptables -D INPUT 1` |
| `-R` | 替换规则 | `iptables -R INPUT 1 ...` |
| `-L` | 列出所有规则 | `iptables -L` |
| `-F` | 清空所有规则 | `iptables -F` |
| `-Z` | 清零计数器 | `iptables -Z` |
| `-N` | 创建自定义链 | `iptables -N MYCHAIN` |
| `-X` | 删除自定义链 | `iptables -X MYCHAIN` |
| `-P` | 设置默认策略 | `iptables -P INPUT DROP` |
| `-E` | 重命名链 | `iptables -E OLD NEW` |


### 匹配条件

| 选项 | 说明 | 示例 |
|------|------|------|
| `-s` | 源地址 | `-s 192.168.1.0/24` |
| `-d` | 目标地址 | `-d 10.0.0.1` |
| `-p` | 协议 | `-p tcp`, `-p udp`, `-p icmp` |
| `-i` | 入站网卡 | `-i eth0` |
| `-o` | 出站网卡 | `-o eth1` |
| `--sport` | 源端口 | `--sport 1024:65535` |
| `--dport` | 目标端口 | `--dport 80` |
| `--tcp-flags` | TCP 标志 | `--tcp-flags SYN,RST SYN` |
| `--icmp-type` | ICMP 类型 | `--icmp-type 8` |
| `-m multiport` | 多端口 | `-m multiport --dports 80,443` |
| `-m state` | 连接状态 | `-m state --state ESTABLISHED` |
| `-m conntrack` | 连接追踪 | `-m conntrack --ctstate RELATED` |
| `-m limit` | 限速 | `-m limit --limit 100/second` |
| `-m mac` | MAC 地址 | `-m mac --mac-source AA:BB:CC:DD:EE:FF` |
| `-m string` | 字符串匹配 | `-m string --string "xxx"` |
| `-m comment` | 注释 | `-m comment --comment "描述"` |


### 动作（Target）

| 动作 | 说明 | 示例 |
|------|------|------|
| `ACCEPT` | 接受数据包 | `-j ACCEPT` |
| `DROP` | 丢弃数据包（无响应） | `-j DROP` |
| `REJECT` | 拒绝数据包（返回错误） | `-j REJECT` |
| `LOG` | 记录日志 | `-j LOG --log-prefix "iptables: "` |
| `SNAT` | 源地址转换 | `-j SNAT --to-source 1.2.3.4` |
| `DNAT` | 目标地址转换 | `-j DNAT --to-destination 10.0.0.1` |
| `MASQUERADE` | 动态 SNAT | `-j MASQUERADE` |
| `REDIRECT` | 端口重定向 | `-j REDIRECT --to-port 8080` |
| `MARK` | 设置标记 | `-j MARK --set-mark 1` |
| `RETURN` | 返回上一链 | `-j RETURN` |
| `自定义链` | 跳转到自定义链 | `-j MYCHAIN` |



## 查看规则


### 基本查看

查看所有规则（默认 filter 表）
```bash
iptables -L
```

查看指定链
```bash
iptables -L INPUT
iptables -L OUTPUT
iptables -L FORWARD
```

查看指定表
```bash
iptables -t nat -L
iptables -t mangle -L
iptables -t raw -L
```

显示行号
```bash
iptables -L --line-numbers
iptables -L -n --line-numbers
```

显示详细信息（包括计数器）
```bash
iptables -L -v
iptables -L -v -n
```

显示规则序号和精确计数
```bash
iptables -L -v -n --line-numbers
```

查看自定义链
```bash
iptables -L MYCHAIN
```


### 查看特定规则

查看包含特定端口的规则
```bash
iptables -L -n | grep 80
```

查看包含特定 IP 的规则
```bash
iptables -L -n | grep 192.168.1.100
```

查看所有表的规则
```bash
iptables-save
```

查看规则并显示注释
```bash
iptables -L -v -n --line-numbers | grep comment
```


### 格式化输出

以规则命令格式显示（便于复制）
```bash
iptables -S
```

查看指定链的规则命令
```bash
iptables -S INPUT
```

以详细格式保存
```bash
iptables-save > /etc/iptables/rules.v4
```



## 添加规则

### 基本添加
追加到链末尾
```bash
iptables -A INPUT -s 192.168.1.100 -j ACCEPT
```

插入到链首（优先级最高）
```bash
iptables -I INPUT -s 192.168.1.100 -j ACCEPT
```

插入到指定位置
```bash
iptables -I INPUT 3 -s 192.168.1.100 -j ACCEPT
```


### 允许/拒绝入站

允许所有来自特定 IP
```bash
iptables -A INPUT -s 192.168.1.100 -j ACCEPT
```

拒绝特定 IP
```bash
iptables -A INPUT -s 10.0.0.50 -j DROP
```

拒绝并返回错误信息
```bash
iptables -A INPUT -s 10.0.0.50 -j REJECT --reject-with icmp-port-unreachable
```

允许特定网段
```bash
iptables -A INPUT -s 192.168.1.0/24 -j ACCEPT
```

允许特定端口
```bash
iptables -A INPUT -p tcp --dport 22 -j ACCEPT
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

允许特定端口范围
```bash
iptables -A INPUT -p tcp --dport 8000:9000 -j ACCEPT
```

允许多个端口
```bash
iptables -A INPUT -p tcp -m multiport --dports 22,80,443 -j ACCEPT
```

允许特定网卡的流量
```bash
iptables -A INPUT -i eth0 -j ACCEPT
iptables -A INPUT -i docker0 -j ACCEPT
```

允许回环接口
```bash
iptables -A INPUT -i lo -j ACCEPT
```

允许已建立的连接
```bash
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
```

或使用 conntrack（推荐）
```bash
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

允许 ping
```bash
iptables -A INPUT -p icmp --icmp-type 8 -j ACCEPT
```
禁止 ping
```bash
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
```

| 名称 | 数字 | 中文注释 |
| :--- | :--- | :--- |
| echo-reply | 0 | 回显应答（Ping 回复） |
| destination-unreachable | 3 | 目标不可达 |
| echo-request | 8 | 回显请求（Ping 请求） |
| time-exceeded | 11 | 超时（TTL 耗尽） |

允许特定 IP 访问特定端口
```bash
iptables -A INPUT -s 192.168.1.100 -p tcp --dport 3306 -j ACCEPT
```


### 允许/拒绝出站

允许所有出站
```bash
iptables -A OUTPUT -j ACCEPT
```

允许特定目标
```bash
iptables -A OUTPUT -d 8.8.8.8 -j ACCEPT
```

允许特定端口出站
```bash
iptables -A OUTPUT -p tcp --dport 80 -j ACCEPT
iptables -A OUTPUT -p tcp --dport 443 -j ACCEPT
```

允许 DNS 查询
```bash
iptables -A OUTPUT -p udp --dport 53 -j ACCEPT
iptables -A OUTPUT -p tcp --dport 53 -j ACCEPT
```

拒绝特定目标
```bash
iptables -A OUTPUT -d 10.0.0.0/8 -j DROP
```

允许回环接口
```bash
iptables -A OUTPUT -o lo -j ACCEPT
```

允许已建立的连接回复
```bash
iptables -A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT
```


### 转发规则

允许转发
```bash
iptables -A FORWARD -j ACCEPT
```

允许特定网段转发
```bash
iptables -A FORWARD -s 192.168.1.0/24 -j ACCEPT
iptables -A FORWARD -d 192.168.1.0/24 -j ACCEPT
```

允许 Docker 转发
```bash
iptables -A FORWARD -i docker0 -o eth0 -j ACCEPT
iptables -A FORWARD -i eth0 -o docker0 -j ACCEPT
```

允许已建立的转发连接
```bash
iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT
```


### 带注释的规则

添加注释
```bash
iptables -A INPUT -p tcp --dport 22 -m comment --comment "SSH access" -j ACCEPT
iptables -A INPUT -s 192.168.1.100 -m comment --comment "Admin PC" -j ACCEPT
```


### 限速规则

限制 ICMP 请求
```bash
iptables -A INPUT -p icmp --icmp-type 8 -m limit --limit 1/second --limit-burst 5 -j ACCEPT
```

限制 SSH 连接速率
```bash
iptables -A INPUT -p tcp --dport 22 -m connlimit --connlimit-above 3 -j DROP
```

限制每个 IP 的连接数
```bash
iptables -A INPUT -p tcp --dport 80 -m connlimit --connlimit-above 50 -j DROP
```

限制每秒新建连接数
```bash
iptables -A INPUT -p tcp --dport 80 -m limit --limit 100/second -j ACCEPT
```



## 删除规则


### 按序号删除

先查看规则序号
```bash
iptables -L INPUT --line-numbers
```

删除指定序号的规则
```bash
iptables -D INPUT 3
```

删除指定链的第几条规则
```
iptables -D OUTPUT 1
iptables -D FORWARD 5
```


### 按规则删除

删除完全匹配的规则
```bash
iptables -D INPUT -s 192.168.1.100 -j ACCEPT
iptables -D INPUT -p tcp --dport 22 -j ACCEPT
```


### 清空所有规则
清空指定链的所有规则
```bash
iptables -F INPUT
iptables -F OUTPUT
iptables -F FORWARD
```

清空指定表的所有规则
```bash
iptables -F
iptables -t nat -F
iptables -t mangle -F
```

清空所有表的所有规则
```bash
iptables -F
iptables -t nat -F
iptables -t mangle -F
iptables -t raw -F
iptables -X  # 删除自定义链
```


### 清空计数器
清空所有计数器
```bash
iptables -Z
```

清空指定链的计数器
```bash
iptables -Z INPUT
```



## 修改规则


### 替换规则

替换指定序号的规则
```bash
iptables -R INPUT 3 -s 192.168.1.100 -p tcp --dport 80 -j ACCEPT
```


### 修改默认策略
设置默认拒绝所有入站
```bash
iptables -P INPUT DROP
```

设置默认拒绝所有转发
```bash
iptables -P FORWARD DROP
```

设置默认拒绝所有出站
```bash
iptables -P OUTPUT DROP
```

设置默认允许
```bash
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
```



## 常用场景示例


### 场景1：Web 服务器防火墙

```bash
#!/bin/bash
# web-server-firewall.sh

# 清空所有规则
iptables -F
iptables -X

# 设置默认策略
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# 允许回环接口
iptables -A INPUT -i lo -j ACCEPT

# 允许已建立的连接
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# 允许 SSH
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# 允许 HTTP/HTTPS
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT

# 允许 ping
iptables -A INPUT -p icmp --icmp-type 8 -j ACCEPT

# 记录被拒绝的包（可选）
iptables -A INPUT -m limit --limit 5/min -j LOG --log-prefix "iptables denied: " --log-level 7

# 拒绝其他所有
iptables -A INPUT -j DROP
```


### 场景2：数据库服务器防火墙

```bash
#!/bin/bash
# db-server-firewall.sh

# 清空规则
iptables -F
iptables -X

# 默认策略
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# 允许回环
iptables -A INPUT -i lo -j ACCEPT

# 允许已建立的连接
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# 允许 SSH（限制来源）
iptables -A INPUT -s 192.168.1.0/24 -p tcp --dport 22 -j ACCEPT

# 允许 MySQL（仅特定 IP）
iptables -A INPUT -s 192.168.1.100 -p tcp --dport 3306 -j ACCEPT
iptables -A INPUT -s 192.168.1.101 -p tcp --dport 3306 -j ACCEPT

# 允许 Redis（仅本地）
iptables -A INPUT -s 127.0.0.1 -p tcp --dport 6379 -j ACCEPT

# 允许 ping
iptables -A INPUT -p icmp --icmp-type 8 -j ACCEPT
```


### 场景3：开发环境防火墙

```bash
#!/bin/bash
# dev-firewall.sh

# 清空规则
iptables -F
iptables -X

# 默认策略
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# 允许回环
iptables -A INPUT -i lo -j ACCEPT

# 允许已建立的连接
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# 允许常用端口
iptables -A INPUT -p tcp --dport 22 -j ACCEPT      # SSH
iptables -A INPUT -p tcp --dport 80 -j ACCEPT      # HTTP
iptables -A INPUT -p tcp --dport 443 -j ACCEPT     # HTTPS
iptables -A INPUT -p tcp --dport 3000 -j ACCEPT    # Node.js
iptables -A INPUT -p tcp --dport 5000 -j ACCEPT    # Flask
iptables -A INPUT -p tcp --dport 8000 -j ACCEPT    # Django
iptables -A INPUT -p tcp --dport 8080 -j ACCEPT    # Tomcat
iptables -A INPUT -p tcp --dport 9000 -j ACCEPT    # PHP-FPM
iptables -A INPUT -p tcp --dport 3306 -j ACCEPT    # MySQL
iptables -A INPUT -p tcp --dport 5432 -j ACCEPT    # PostgreSQL
iptables -A INPUT -p tcp --dport 6379 -j ACCEPT    # Redis
iptables -A INPUT -p tcp --dport 27017 -j ACCEPT   # MongoDB

# 允许 ping
iptables -A INPUT -p icmp --icmp-type 8 -j ACCEPT
```


### 场景4：防暴力破解

```bash
#!/bin/bash
# anti-brute-force.sh

# 限制 SSH 连接速率（每分钟最多 4 次新连接）
iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --set --name SSH
iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --update --seconds 60 --hitcount 4 --rttl --name SSH -j DROP

# 或使用 limit 模块
iptables -A INPUT -p tcp --dport 22 -m limit --limit 3/minute --limit-burst 3 -j ACCEPT

# 限制每个 IP 的并发连接数
iptables -A INPUT -p tcp --dport 22 -m connlimit --connlimit-above 3 -j DROP

# 限制 TCP 连接请求速率
iptables -A INPUT -p tcp --syn -m limit --limit 1/s --limit-burst 3 -j ACCEPT

# 限制 ICMP 洪水
iptables -A INPUT -p icmp --icmp-type 8 -m limit --limit 1/s --limit-burst 5 -j ACCEPT
iptables -A INPUT -p icmp --icmp-type 8 -j DROP
```


### 场景5：限制特定 IP 访问

```bash
# 封禁单个 IP
iptables -A INPUT -s 1.2.3.4 -j DROP

# 封禁 IP 段
iptables -A INPUT -s 10.0.0.0/8 -j DROP
iptables -A INPUT -s 192.168.0.0/16 -j DROP

# 封禁特定 IP 访问特定端口
iptables -A INPUT -s 1.2.3.4 -p tcp --dport 80 -j DROP

# 白名单（只允许特定 IP）
iptables -P INPUT DROP
iptables -A INPUT -s 192.168.1.100 -j ACCEPT
iptables -A INPUT -s 192.168.1.101 -j ACCEPT

# 封禁 MAC 地址
iptables -A INPUT -m mac --mac-source AA:BB:CC:DD:EE:FF -j DROP
```


### 场景6：Docker 环境防火墙

```bash
#!/bin/bash
# docker-firewall.sh

# 注意：Docker 会自动添加 iptables 规则
# 在修改前先保存 Docker 规则

# 设置默认策略
iptables -P INPUT DROP
iptables -P FORWARD ACCEPT  # Docker 需要
iptables -P OUTPUT ACCEPT

# 允许回环
iptables -A INPUT -i lo -j ACCEPT

# 允许已建立的连接
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# 允许 Docker 网络
iptables -A INPUT -i docker0 -j ACCEPT

# 允许 SSH
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# 允许 Docker 暴露的端口
iptables -A INPUT -p tcp --dport 80 -j ACCEPT
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```



## NAT 配置


### SNAT（源地址转换）

场景：内网通过 NAT 上网  

将内网 192.168.1.0/24 的源地址转换为公网 IP  
```bash
iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth0 -j SNAT --to-source 1.2.3.4
```

动态 SNAT（适用于动态 IP）
```bash
iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth0 -j MASQUERADE
```

指定端口范围
```bash
iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth0 -j SNAT --to-source 1.2.3.4:1024-65535
```


### DNAT（目标地址转换）

场景：将公网访问的某端口转发到内网服务器  

将访问公网 1.2.3.4:80 的流量转发到内网 192.168.1.100:80  
```bash
iptables -t nat -A PREROUTING -d 1.2.3.4 -p tcp --dport 80 -j DNAT --to-destination 192.168.1.100:80
```

端口映射（不同端口）
```bash
iptables -t nat -A PREROUTING -d 1.2.3.4 -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.100:80
```

端口范围映射
```bash
iptables -t nat -A PREROUTING -d 1.2.3.4 -p tcp --dport 8000:9000 -j DNAT --to-destination 192.168.1.100:8000-9000
```

映射到多个目标（负载均衡）
```bash
iptables -t nat -A PREROUTING -d 1.2.3.4 -p tcp --dport 80 -j DNAT --to-destination 192.168.1.100-192.168.1.102
```


### MASQUERADE（动态 NAT）

适用于动态 IP 的 NAT（如拨号上网）
```bash
iptables -t nat -A POSTROUTING -o ppp0 -j MASQUERADE
```

指定网卡
```bash
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

指定源网段
```bash
iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth0 -j MASQUERADE
```



## 端口转发


### 本地端口重定向

将 80 端口重定向到 8080
```bash
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
```

将 443 重定向到 8443
```bash
iptables -t nat -A PREROUTING -p tcp --dport 443 -j REDIRECT --to-port 8443
```

仅重定向本地流量
```bash
iptables -t nat -A OUTPUT -p tcp --dport 80 -j REDIRECT --to-port 8080
```


### 完整端口转发示例

```bash
#!/bin/bash
# port-forward.sh
# 场景：VPS 公网端口转发到内网服务器

# 开启 IP 转发
echo 1 > /proc/sys/net/ipv4/ip_forward

# 外网访问 VPS:8080 → 内网 192.168.1.100:80
# DNAT：修改目标地址
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.100:80

# SNAT：修改源地址（让回包能回来）
iptables -t nat -A POSTROUTING -d 192.168.1.100 -p tcp --dport 80 -j SNAT --to-source 192.168.1.1

# 或使用 MASQUERADE
iptables -t nat -A POSTROUTING -d 192.168.1.100 -p tcp --dport 80 -j MASQUERADE

# 允许转发
iptables -A FORWARD -p tcp -d 192.168.1.100 --dport 80 -j ACCEPT
iptables -A FORWARD -p tcp -s 192.168.1.100 --sport 80 -j ACCEPT
```


### 网关服务器配置

```bash
#!/bin/bash
# gateway-server.sh
# 场景：配置 Linux 作为网关服务器

# 开启 IP 转发
echo 1 > /proc/sys/net/ipv4/ip_forward
echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.conf
sysctl -p

# 假设：
# eth0 - 连接外网（公网）
# eth1 - 连接内网（192.168.1.0/24）

# 清空规则
iptables -F
iptables -t nat -F

# NAT：内网上网
iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth0 -j MASQUERADE

# 允许转发
iptables -A FORWARD -s 192.168.1.0/24 -j ACCEPT
iptables -A FORWARD -d 192.168.1.0/24 -j ACCEPT
iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT

# 端口转发：外网访问 80 → 内网 192.168.1.100:80
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 80 -j DNAT --to 192.168.1.100:80
iptables -A FORWARD -p tcp -d 192.168.1.100 --dport 80 -j ACCEPT
```



## 规则持久化


### Ubuntu/Debian

安装 iptables-persistent
```bash
sudo apt update
sudo apt install -y iptables-persistent
```

保存规则
```bash
sudo netfilter-persistent save
sudo netfilter-persistent reload
```
或手动保存
```bash
sudo iptables-save > /etc/iptables/rules.v4
sudo ip6tables-save > /etc/iptables/rules.v6
```

恢复规则
```bash
sudo iptables-restore < /etc/iptables/rules.v4
```


### CentOS/RHEL

安装 iptables-services
```bash
sudo yum install -y iptables-services
```

启动服务
```bash
sudo systemctl start iptables
sudo systemctl enable iptables
```

保存规则
```bash
sudo service iptables save
```
或
```bash
sudo iptables-save > /etc/sysconfig/iptables
```

恢复规则
```bash
sudo iptables-restore < /etc/sysconfig/iptables
```


### 手动持久化

保存规则到文件
```bash
iptables-save > /etc/iptables.rules
```

创建启动脚本
```bash
cat > /etc/network/if-pre-up.d/iptables << 'EOF'
#!/bin/sh
/sbin/iptables-restore < /etc/iptables.rules
EOF
```
配置运行权限
```
chmod +x /etc/network/if-pre-up.d/iptables
```



## 实用脚本


### 防火墙管理脚本

```bash
#!/bin/bash
# firewall-manager.sh

# 配置
IPTABLES=/sbin/iptables
SAVE_FILE="/etc/iptables.rules"

# 颜色输出
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

# 显示状态
status() {
    echo -e "${YELLOW}=== Filter 表 ===${NC}"
    $IPTABLES -L -v -n --line-numbers

    echo ""
    echo -e "${YELLOW}=== NAT 表 ===${NC}"
    $IPTABLES -t nat -L -v -n --line-numbers

    echo ""
    echo -e "${YELLOW}=== 计数器 ===${NC}"
    $IPTABLES -L -v -n | grep -E "Chain|pkts|bytes"
}

# 初始化（安全配置）
init() {
    echo -e "${YELLOW}初始化防火墙...${NC}"

    # 清空所有规则
    $IPTABLES -F
    $IPTABLES -X
    $IPTABLES -t nat -F
    $IPTABLES -t nat -X

    # 设置默认策略
    $IPTABLES -P INPUT DROP
    $IPTABLES -P FORWARD DROP
    $IPTABLES -P OUTPUT ACCEPT

    # 允许回环
    $IPTABLES -A INPUT -i lo -j ACCEPT

    # 允许已建立的连接
    $IPTABLES -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

    # 允许 SSH
    $IPTABLES -A INPUT -p tcp --dport 22 -j ACCEPT

    # 允许 ping
    $IPTABLES -A INPUT -p icmp --icmp-type 8 -j ACCEPT

    echo -e "${GREEN}✅ 防火墙初始化完成${NC}"
}

# 允许端口
allow() {
    local port=$1
    local proto=${2:-tcp}

    if [ -z "$port" ]; then
        echo -e "${RED}用法: $0 allow <端口> [tcp|udp]${NC}"
        return 1
    fi

    $IPTABLES -A INPUT -p $proto --dport $port -j ACCEPT
    echo -e "${GREEN}✅ 已允许 $proto 端口 $port${NC}"
}

# 拒绝端口
deny() {
    local port=$1
    local proto=${2:-tcp}

    if [ -z "$port" ]; then
        echo -e "${RED}用法: $0 deny <端口> [tcp|udp]${NC}"
        return 1
    fi

    $IPTABLES -A INPUT -p $proto --dport $port -j DROP
    echo -e "${GREEN}✅ 已拒绝 $proto 端口 $port${NC}"
}

# 封禁 IP
ban() {
    local ip=$1

    if [ -z "$ip" ]; then
        echo -e "${RED}用法: $0 ban <IP>${NC}"
        return 1
    fi

    $IPTABLES -A INPUT -s $ip -j DROP
    echo -e "${GREEN}✅ 已封禁 IP: $ip${NC}"
}

# 解封 IP
unban() {
    local ip=$1

    if [ -z "$ip" ]; then
        echo -e "${RED}用法: $0 unban <IP>${NC}"
        return 1
    fi

    $IPTABLES -D INPUT -s $ip -j DROP 2>/dev/null
    echo -e "${GREEN}✅ 已解封 IP: $ip${NC}"
}

# 保存规则
save() {
    $IPTABLES-save > $SAVE_FILE
    echo -e "${GREEN}✅ 规则已保存到 $SAVE_FILE${NC}"
}

# 恢复规则
restore() {
    if [ -f $SAVE_FILE ]; then
        $IPTABLES-restore < $SAVE_FILE
        echo -e "${GREEN}✅ 规则已从 $SAVE_FILE 恢复${NC}"
    else
        echo -e "${RED}❌ 文件 $SAVE_FILE 不存在${NC}"
    fi
}

# 清空所有
flush() {
    echo -e "${YELLOW}清空所有规则...${NC}"
    $IPTABLES -F
    $IPTABLES -X
    $IPTABLES -t nat -F
    $IPTABLES -t nat -X
    $IPTABLES -P INPUT ACCEPT
    $IPTABLES -P FORWARD ACCEPT
    $IPTABLES -P OUTPUT ACCEPT
    echo -e "${GREEN}✅ 所有规则已清空${NC}"
}

# 帮助
help() {
    echo "用法: $0 {status|init|allow|deny|ban|unban|save|restore|flush}"
    echo ""
    echo "命令:"
    echo "  status        - 显示防火墙状态"
    echo "  init          - 初始化防火墙（安全配置）"
    echo "  allow <端口>  - 允许端口"
    echo "  deny <端口>   - 拒绝端口"
    echo "  ban <IP>      - 封禁 IP"
    echo "  unban <IP>    - 解封 IP"
    echo "  save          - 保存规则"
    echo "  restore       - 恢复规则"
    echo "  flush         - 清空所有规则"
}

# 主入口
case "$1" in
    status)  status ;;
    init)    init ;;
    allow)   allow $2 $3 ;;
    deny)    deny $2 $3 ;;
    ban)     ban $2 ;;
    unban)   unban $2 ;;
    save)    save ;;
    restore) restore ;;
    flush)   flush ;;
    *)       help ;;
esac
```


### 快速配置脚本

```bash
#!/bin/bash
# quick-firewall.sh

# 配置变量
SSH_PORT=22
HTTP_PORTS="80,443"
ADMIN_IPS="192.168.1.100,192.168.1.101"

# 清空规则
iptables -F
iptables -X

# 默认策略
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

# 允许回环
iptables -A INPUT -i lo -j ACCEPT

# 允许已建立的连接
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# 允许 ping
iptables -A INPUT -p icmp --icmp-type 8 -j ACCEPT

# 允许 SSH
iptables -A INPUT -p tcp --dport $SSH_PORT -j ACCEPT

# 允许 HTTP/HTTPS
iptables -A INPUT -p tcp -m multiport --dports $HTTP_PORTS -j ACCEPT

# 保存规则
if command -v netfilter-persistent &> /dev/null; then
    netfilter-persistent save
fi

echo "防火墙配置完成！"
iptables -L -n
```



## 故障排查


### 问题1：规则不生效

检查规则顺序（从上到下匹配）
```bash
iptables -L INPUT --line-numbers
```

检查是否有冲突规则
```bash
iptables -L -v -n | grep <端口>
```

检查默认策略
```bash
iptables -L | grep "Chain INPUT"
```

检查规则计数（是否有匹配）
```bash
iptables -L -v -n
```


### 问题2：无法连接

临时清空规则测试
```bash
iptables -F
```

检查是否允许已建立的连接
```bash
iptables -L -v -n | grep ESTABLISHED
```

检查端口是否开放
```bash
netstat -tlnp | grep <端口>
```

测试连接
```bash
telnet localhost <端口>
nc -zv localhost <端口>
```


### 问题3：规则丢失

检查是否安装持久化包
```bash
dpkg -l | grep iptables-persistent  # Ubuntu
rpm -qa | grep iptables-services    # CentOS
```

手动保存
```bash
iptables-save > /etc/iptables/rules.v4
```

检查开机启动
- CentOS
```bash
systemctl is-enabled iptables
```
- Ubuntu
```bash
systemctl is-enabled netfilter-persistent
```


### 问题4：NAT 不工作

检查 IP 转发是否开启
```bash
cat /proc/sys/net/ipv4/ip_forward
```

临时开启
```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

永久开启
```bash
echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.conf
sysctl -p
```

检查 NAT 规则
```bash
iptables -t nat -L -v -n
```


### 问题5：查看被阻止的连接

添加日志规则
```bash
iptables -A INPUT -j LOG --log-prefix "iptables denied: " --log-level 7
```

查看日志
```bash
tail -f /var/log/syslog | grep iptables
tail -f /var/log/messages | grep iptables
tail -f /var/log/kern.log | grep iptables
```



## 命令速查表


### 基本操作

| 操作 | 命令 |
|------|------|
| 查看规则 | `iptables -L -v -n --line-numbers` |
| 查看指定表 | `iptables -t nat -L -v -n` |
| 清空规则 | `iptables -F` |
| 清空指定链 | `iptables -F INPUT` |
| 保存规则 | `iptables-save > file` |
| 恢复规则 | `iptables-restore < file` |


### 添加/删除规则

| 操作 | 命令 |
|------|------|
| 允许端口 | `iptables -A INPUT -p tcp --dport 80 -j ACCEPT` |
| 拒绝端口 | `iptables -A INPUT -p tcp --dport 80 -j DROP` |
| 允许 IP | `iptables -A INPUT -s 1.2.3.4 -j ACCEPT` |
| 封禁 IP | `iptables -A INPUT -s 1.2.3.4 -j DROP` |
| 删除规则 | `iptables -D INPUT 3` |
| 插入规则 | `iptables -I INPUT 1 ...` |


### NAT 操作

| 操作 | 命令 |
|------|------|
| SNAT | `iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -j SNAT --to 1.2.3.4` |
| MASQUERADE | `iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE` |
| DNAT | `iptables -t nat -A PREROUTING -d 1.2.3.4 -p tcp --dport 80 -j DNAT --to 192.168.1.100:80` |
| 端口重定向 | `iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080` |