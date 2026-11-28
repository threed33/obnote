# 介绍脚本功能和架构
# 附上真实操作截图

## 关闭BitLocker

！！！在所有操作前务必保证BitLocker已经解锁
在win设置中搜索设备加密，关掉设备加密
![[Pasted image 20261126210727.png|454]]
使用`manage-bde -status C:`检查，确保完全解密
![[Pasted image 20261126210811.png|502]]

---

## win默认restrict，导致脚本无法执行的案例

![[6084a805270bfcae12dfbb93068a72ca.jpg|476]]

用管理员powershell执行命令，**对整台电脑所有用户生效**
`Set-ExecutionPolicy -Scope LocalMachine -ExecutionPolicy RemoteSigned`

## 使用管理员执行01audit脚本结果
![[927753f35ff9e928487a7b19079bd1f6.png]]

 **迁移前准备**
- **把工具挪出 `C:\Users`**
    - 确保整个 `WinProfileFixer` 文件夹放在 `D:\WinProfileFixer`（没 D 盘就放 `C:\WinProfileFixer`），**绝对不要放在桌面或下载目录里**。
- **关闭常驻软件 & 关掉 Docker 自启**
    - 打开 **Docker Desktop → 设置**，取消勾选 **「登录时自动启动（Start Docker Desktop when you sign in）」**（或在任务管理器「启动应用」里禁用），然后托盘右键 **Quit Docker Desktop**；
    - 托盘彻底退出 **OneDrive、WPS / WPS 云盘、豆包、百度网盘、Maye Nano**（火绒不用卸载，进安全模式会自动绕过）。
## 02执行备份脚本

`.\scripts\02-Backup-BeforeMigrate.ps1 -BackupDir D:\WinProfileBackup`

## 03开始正式迁移

首先要有一个本地的管理员账户，下面命令临时启用 `Administrator`
```powershell 
net user Administrator /active:yes
```

- 开始菜单 → 点头像 → **注销（Sign out）**（不要用「切换用户」，也不要没注销直接重启）。
- 退到登录界面后，**按住键盘 `Shift` 键不放** → 点右下角电源图标 → **重启**。
- 蓝屏恢复菜单依次选：**疑难解答 → 高级选项 → 启动设置 → 重启**。
- 出现 1~9 数字选项后，按键盘 **`4`**（启用安全模式）。
- 登录界面左下角选 Administrator(首次进该账号初始化桌面需等 10~20 秒。)
### 未使用安全模式，执行失败截图
![[267d90aad367f9fb49b88a9b81a4a354.jpg|572]]

### 使用安全模式迁移脚本执行成功
![[1337447902d9e008a5b421947a87b65e.jpg|573]]

全绿后直接重启即可

---
## 04切回日常账户做阶段 4 收尾（wsl必看！！！）
`.\scripts\04-PostMigrate-Cleanup.ps1`

## 05处理乱码幽灵目录
`.\scripts\05-Clean-MojibakeDirs.ps1`
核对目录名和体积无误后再按脚本提示加 `-TargetNames ... -Execute` 清理。

---
## rollback回滚
