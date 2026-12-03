# 使用danted部署Socks5代理

源项目地址：https://github.com/Lozy/danted


### 部署Socks5代理
拉取镜像
```bash
docker pull lozyme/sockd
```

也可以选择下载好的tar文件导入
```bash
docker load -i lozyme-sockd_image.tar
```

创建文件/文件夹
```bash
mkdir -p /home/dockers/danted
touch /home/dockers/danted/sockd.passwd
```

运行部署命令
```bash
docker run --name mydante \
   -p 12345:2020 --restart always \
   -v /home/dockers/danted/sockd.passwd:/home/danted/conf/sockd.passwd \
   -d lozyme/sockd
```

#### 添加用户和密码
```bash
docker exec mydante script/pam add USER PASSWORD
```

#### Test Proxy
测试Socks5代理是否开启
```bash
curl -v -x socks5://uaername:passwd@127.0.0.1:portnum https://bing.com
```

例如，如果代理服务器运行在端口 12345，没有设置用户名和密码，命令将是：
```bash
curl -v -x socks5://127.0.0.1:12345 https://bing.com
```

如果代理服务器需要认证，并且用户名是 admin，密码是 123456，端口是 12345，命令将是：
```bash
curl -v -x socks5://admin:123456@127.0.0.1:12345 https://bing.com
```

查看配置文件信息
```bash
docker exec -it mydante /bin/sh
```
```bash
cat /home/danted/conf/sockd.conf
```


### 账户管理：  
显示当前存在的账户
```bash
docker exec mydante script/pam show
```

添加或修改账户
```bash
docker exec mydante script/pam add USER PASSWORD
```

删除账户
```bash
docker exec mydante script/pam del USER
```


### 使用 Socks5
在FinalShell中使用如下格式配置Socks5
<pre>
名称：自定义代理名称
类型：SOCKS5
主机：当前用于部署Socks5的服务器IP
端口：暴露在外部的端口如上配置的：12345
用户名：admin
密码：123456
</pre>
