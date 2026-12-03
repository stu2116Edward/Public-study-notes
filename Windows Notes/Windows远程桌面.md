# Windows远程桌面

## Windows家庭版使用RDPWrap实现mstsc

默认情况下家庭版的windows是不支持直接使用mstsc进行远程连接目标主机的，仅支持被远程连接  
这里使用了https://github.com/stascorp/rdpwrap项目实现windows家庭版的远程连接  

### RDPWrap安装
1. 下载后并解压运行文件夹内的 `install.bat` 进行安装  
2. 防火墙和端口设置  
打开高级安全 Windows Defender 防火墙，添加入站规则，允许 TCP 3389 命名为 Remote Desktop
3. 运行 `RDPConf.exe` 进行管理  
Enable Remote Desktop 用于开启或关闭远程服务  
其他默认保持如下配置即可  
<img width="401" height="336" alt="屏幕截图 2026-12-03 124657" src="https://github.com/user-attachments/assets/c9987aee-4780-416d-8934-03e7cd4fd8a7" />  

### 修复 RDP Wrapper 停止工作的问题

当 RDP Wrapper 停止工作时，通常是由于系统更新、配置文件损坏或服务未启动导致的。以下是解决该问题的步骤。
示例问题  
<pre>
Service state: stopped
Listener state: not listening
</pre>

1. 更新 rdpwrap.ini 配置文件

RDP Wrapper 的版本可能与系统不兼容，需更新配置文件。  

解决方法：  
下载最新的 rdpwrap.ini 文件：  
```
https://github.com/sebaxakerhtc/rdpwrap.ini/raw/master/rdpwrap.ini
```
替换原文件： 将下载的 `rdpwrap.ini` 文件复制到 `C:\Program Files\RDP Wrapper\`  确保使用管理员权限  

重启服务：
```
net stop termservice
net start termservice
```

2. 检查服务状态并启动

如果服务未启动，需手动启用  
解决方法： 在命令提示符中以管理员身份运行：
```
net start termservice
```

3. 修复缺失的 rdpwrap.dll

如果 Wrapper ver 显示为 N/A，可能是文件丢失或损坏  
解决方法：  
从 GitHub 下载最新的 `rdpwrap.dll` 文件  
替换到 `C:\Program Files\RDP Wrapper\` 目录  
重启计算机  

4. 修复一连接就断开
`Win+R` 打开 `services.msc` 重启 `Remote Desktop Services`  

通过以上步骤，RDP Wrapper 应该可以恢复正常工作。如果问题仍未解决，请检查杀毒软件是否阻止相关文件或服务  

### 将 RDP 提升到 60 FPS

打开注册表编辑器：`Win + R` → 输入 `regedit`  
定位到：
```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations
```
新建 `DWORD (32位) 值`：`DWMFRAMEINTERVAL`  
双击修改 → 选择 十进制 → 输入：  
15（代表 15ms ≈ 60 FPS）  

### 启用硬件图形加速  
打开注册表编辑器：`Win + R` → 输入 `gpedit.msc`  
组策略编辑器 → 计算机配置 → 管理模板 → Windows 组件 → 远程桌面服务 → 远程桌面会话主机 → 远程会话环境  
启用：`将硬件图形适配器应用于所有远程桌面服务会话`  
执行：  
```
gpupate /force
```
重启  



## Windows远程桌面与默认RDP端口修改

任务描述：将Windows远程桌面默认端口修改为其他端口，防止端口扫描攻击  

### 安装远程桌面服务
1. 专业版Windows中打开“控制面板”->“程序”->“程序和功能”->“启用或关闭Windows功能”->勾选“**远程桌面服务**”->点击“确定”->等待安装完成
2. 如果是Windows Server 2016，需要安装“远程桌面服务”的“角色和功能”->“添加角色和功能”->“远程桌面服务”->“角色服务”->勾选“**远程桌面会话主机**”和“远程桌面授权”->点击“下一步”->等待安装完成

### 创建远程用户
1. 右键“此电脑”->“管理”->“本地用户和组”->“用户”->右键“新建用户”
2. 输入用户名和密码，勾选“用户不能更改密码”和“密码永不过期”，点击“创建”
3. 在隶属于中添加“Remote Desktop Users”组，点击“确定”（为了保障安全性如果仅需要远程桌面访问的权限可以删除Users组）

### 开启远程桌面服务
1. 右键“此电脑”->“属性”->“高级系统设置”->“远程”->“远程桌面”->勾选“允许远程连接到此计算机”->点击“确定”
2. 如果不放心可以检查一下，右键“此电脑”->“属性”->“高级系统设置”->“远程”->“远程桌面”->“选择用户”中是否有你创建的远程连接用户

### 设置远程桌面策略
1. “Win+R”打开“运行”->输入“gpedit.msc”打开“本地组策略编辑器”->“计算机配置”->“Windows设置”->“安全设置”->“本地策略”->“**用户权限分配**”->双击“**拒绝本地登陆**”->“添加用户或组”->添加你创建的远程连接用户->点击“确定”（这里实现了拒绝远程账户的本地登陆）
2. 在“本地组策略编辑器”->“计算机配置”->“Windows设置”->“安全设置”->“本地策略”->“用户权限分配”->双击“**从远程系统强制关机**”->**删除远程账户的远程关机权限**（这里实现了远程远程账户无法从远程强制关机）
3. 在“本地组策略编辑器”->“计算机配置”->“管理模板”->“Windows组件”->“远程桌面服务”->“远程桌面会话主机”->“**远程会话环境**”->双击“**从‘关机’对话框删除‘断开连接’选项**”->选中“**已启用**”->点击“确定”（这里实现了移除远程桌面会话中的“断开连接”选项）
4. 在“本地组策略编辑器”->“计算机配置”->“管理模板”->“Windows组件”->“远程桌面服务”->“远程桌面会话主机”->“**会话时间限制**”->双击“**设置活动的远程桌面服务会话的时间限制**”->设置为“**未配置**”或“**已禁用**”即可（这里实现了允许会话无时间限制地保持活动状态）

## 修改默认RDP端口
### 修改注册表
1. 打开注册表编辑器按下“Win + R”组合键，打开“运行”对话框，输入 **regedit** 并回车  
2. 在注册表编辑器中，依次导航到以下路径并修改端口号：
```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\Wds\rdpwd\Tds\tcp
```
```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp
```
“Ctrl+F”在每个路径下找到名为 **PortNumber** 的项，双击打开后将默认值（3389）修改为新的端口号（建议选择 1024 到 65535 之间的未被占用端口），并确保选择“十进制”
3. 重启计算机或服务：修改完成后，重启计算机或通过 **services.msc** 重启“Remote Desktop Services”服务以使更改生效

### 修改防火墙规则
1. 打开“控制面板”->“系统和安全”->“Windows Defender 防火墙”->“高级设置”->“入站规则”->右键“入站规则”->“新建规则”->“端口”->“下一步”->选中TCP和“特定本地端口”->在“特定本地端口”中输入PortNumber中修改的端口号->“下一步”->“允许连接”->“下一步”->“三个选项都要勾选”->“下一步”->名称随便填写->点击“完成”
