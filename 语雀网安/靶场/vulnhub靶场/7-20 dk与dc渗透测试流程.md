# 7-20 dk与dc渗透测试流程

这两个靶场渗透测试的流程主要包含以下几个步骤：

1. **网络扫描**：使用nmap工具扫描目标网段以发现存活主机[[1]](https://www.yuque.com/go/doc/278240270)。例如，`nmap -sP ip网段/L`用于扫描网段内存活主机。
2. **信息收集**：通过nmap扫描目标主机开放的服务，识别操作系统版本等信息[[1]](https://www.yuque.com/go/doc/278240270)。例如，`nmap -A -p- 目标ip`用于扫描常用端口和操作系统版本。
3. **目录扫描与网站翻阅**：使用dirb工具扫描目标网站的目录和文件[[1]](https://www.yuque.com/go/doc/278240270)。例如，`dirb 网址`用于扫描80端口上的目录和文件。
4. **利用漏洞获取shell**：通过找到的漏洞，如文件包含漏洞，使用伪协议或反弹shell等方式获取目标系统的shell[[1]](https://www.yuque.com/go/doc/278240270) [[3]](https://www.yuque.com/go/doc/278240270)。例如，`python -c "import pty;pty.spawn('/bin/bash')"`用于在目标系统上启动一个bash shell。
5. **提权操作**：利用具有SUID位的命令或文件进行提权，例如通过find命令找到具有SUID位的文件并执行[[3]](https://www.yuque.com/go/doc/278240270) [[4]](https://www.yuque.com/go/doc/2782401403266-1784512848520-963bd1b6-1043-4f77-ae72-d6aac1baf614.png)。例如，`find ./ -name aaa -exec /bin/sh -p \;`用于执行具有SUID位的文件。
6. **信息收集与操作**：进入shell后，收集系统信息，如用户信息、文件权限等[[3]](https://www.yuque.com/go/doc/278240270)。例如，`find / -perm -u=s -type f 2>/dev/null`用于查找具有SUID位的文件。
7. **利用sudo或su进行提权**：通过sudo或su命令，利用SUID位的特性，切换到更高权限的用户身份[[4]](https://www.yuque.com/go/doc/278240270)。例如，`sudo /bin/bash`或`su`命令用于切换到root用户。
8. **文件上传**：上传木马文件，如一句话木马、图片马等，以获取进一步的控制权限[[3]](https://www.yuque.com/go/doc/278240270)。例如，使用`touch`命令创建文件，然后上传木马文件。
9. **密码修改与爆破**：使用burp suite（bp）修改密码，或者使用字典进行用户名爆破[[3]](https://www.yuque.com/go/doc/278240270)。例如，使用`kali wfuzz字典`进行用户名爆破。
10. **数据库操作**：根据收集到的信息，如settings.php文件中的账户密码，进行数据库操作[[3]](https://www.yuque.com/go/doc/278240270)。例如，使用`/scripts/password-hash.sh`加密要修改的密码。

![](../../../assets/1784549071440-c393fe38-7019-4923-b36-4e1b5354.png)
