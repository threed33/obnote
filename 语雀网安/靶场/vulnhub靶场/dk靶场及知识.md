# dk靶场及知识

# darkhole靶场

## nmap

```
nmap -sP ip网段/L
```

扫描网段内存活主机

## 信息收集

### 1.扫描主机开放的服务

- 80 http
- 22 ssh
- ftp

- 存在匿名用户 anonymous 空

```
nmap -p -A(全面扫描）-目标ip
```

扫描常用端口，os系统版本

### 2.扫描目录/翻网站 80端口

```
dirb 网址
```

php文件直接被解析无法看到，找到文件包含漏洞，使用伪协议

bp抓包修改密码

bp爆破用户名 kali wfuzz字典，在/usr/share/wordlist下

### 3.文件上传

一句话木马，图片马，大马，小马（很少的代码）

做图片码`copy 1.`

白名单未必白

哪些后缀能够当php执行

php5.. phtml

antsowrd执行

kali自带反弹木马 在/usr/share/webshells/php下 php-reverseshell ,记得改ip，改名

上传反弹木马，nc监听

### 4.python编译shell

```
python -c 'import pty;pty.spawn('/bin/bash')'
```

  

  

  

![](../../../assets/1784512848520-efa1b8a5-3bb0-4b12-b71-b0562939.png)

### 5.进入shell后，信息收集

set位权限：其他用户能够以属主的权限执行该文件

www-data root身份运行

linux密码路径

/etc/passwd 所有用户可访问

投影到 /etc/shadow 仅root

passwd命令是s位权限，其他任何用户执行时以root身份，所以普通用户用passwd修改密码，改变shadow内容

find搜寻s位命令`find / -perm 777` rwx 621 `find / -perm -u=s 2>/dev/null` 把无用信息重定向写道null（垃圾站）

user global other 三组rwx 没有权限-

man find 查看使用手册

## 6.提权

www-data用户

chmod给权限

/bin/bash获取当前用户的会话（shell)

执行toto相当于root用户执行toto john用户执行id命令 执行的是/usr/bin/id

不让他执行

环境变量

export添加环境变量

**环境变量劫持**

# Dc靶场

`arp-scan -l`偷懒扫描

`nmap -A -p- ip`更全面的扫描

## 指纹识别

cms 网站的模板

`whatweb` 识别 或者wapp插件看

## 漏洞比对

drupal 7.x 有什么可利用的漏洞

searchploit

msconsole

## 利用漏洞拿到会话

记得输入shell

`python -c "import pty;pty.spawn('/bin/bash')"`

## 根据flag1找到settings.php里面有账户密码

## 数据库

/scripts/password-hash.sh 加密要修改的密码

  

服务用户www-data无法登录

hydra爆破flag4用户密码，ssh登录

touch b

![](../../../assets/1784536209766-1db3d5a7-562e-4068-954-90eaa2d8.png)

R0ck3t

$S$D4bUcyJ9GYDypYht4OILEUwNtl4JXi7pTehoxOymwbanqxeoG/01

  

---

## flag5

关键前提是：`**find**` **命令具有 SUID 位，并且属主是 root**。

```
touch aaa
find ./ aaa -exec '/bin/sh' \;
```

### 命令分解

- `**touch aaa**`  
    在当前目录下创建一个名为 `aaa` 的空文件。这是为了让后面的 `find` 能够直接找到这个文件，避免因找不到文件而无法触发 `-exec`。
- `**find ./ aaa**`  
    这里语法其实有点奇怪，正常写法是 `find ./ -name aaa`，但 `find ./ aaa` 在大多数 `find` 实现中也能工作，它会把 `aaa` 也当作一个搜索路径（即搜索路径为 `./` 和 `aaa`）。实际上它会在当前目录下查找名字为 `aaa` 的文件，因为前面已经用 `touch` 创建好了，所以一定会找到。
- `**-exec '/bin/sh' \;**`  
    `**-exec**` **对找到的每一个文件执行指定的命令。**这里是执行 `/bin/sh`，即启动一个 shell。`\;` 是 `-exec` 的结束标志。

find以root的身份执行，本身只有寻找的功能，这里加上 `-exec` 使找到的文件执行指定的命令，结果就是以root的身份执行了`**/bin/bash**`

### 需要注意的细节

**现代 shell 的权限丢弃机制**  
许多 shell（如 `bash`）在以 SUID 方式运行时，默认会主动丢弃特权，将 EUID 重新设为真实用户 ID (RUID)，作为安全防护。所以直接用 `/bin/sh` 可能会得到一个普通权限的 shell。  
更稳妥的提权命令是加 `-p` 参数：

- `bashfind ./ -name aaa -exec /bin/sh -p \;`

例如 `bash -p` 会阻止丢弃特权。

**另一种常见利用方式**  
即使不创建文件，也可以直接利用任意文件来触发：

- `bashfind . -exec /bin/sh -p \;`

但这里用 `touch aaa` + 指定文件名，是为了演示“找到某个存在的文件后执行命令”的完整流程，在 CTF 或实战中也更隐蔽可控。

---

# Linux权限

rwx，读写执行，没有的权限以横杠表示 421

文件所有者（user），文件所属组（group），其他用户（others)

## 设置权限

默认文件644权限 ，文件夹755

chmod

```
chmod go+w 123.txt
chmod ugo
chmod all
chmod 644 123.txt
```

## 改文件归属权

```
chown test 123.txt
chown :test 123.txt
chown -R #递归改
```

## umask值

默认从777变成了666

## 特殊权限

### set位权限suid

使其他用户拥有文件所有者或者所有组的权限

### 粘滞位

为公共目录设置，权限字符为t用户不能删除该目录中其他用户的文件

---

# sudo，su

su切换用户

sudo不切换账户也能调用其他用户权限

三个all 能够在任何地方执行任何命令

!不能干嘛

`/etc/sudoers`

---

# find命令

![](../../../assets/1784545671036-963bd1b6-1043-4f77-ae7-e3f89a61.png)

```
find / -perm -u=s -type f 2>/dev/null
```

---

# touch命令

`touch` 核心功能是**修改文件的时间戳**，另一个广为人知的用途是**创建新的空文件**

```
touch [选项]... 文件名...
```

- **更新已有文件的时间戳**：将指定文件的访问时间（atime）和/或修改时间（mtime）更新为当前系统时间。文件内容本身不会改变。
- **创建新的空文件**：如果指定的文件不存在，`touch` 会默认创建一个大小为0的空文件

```
touch file1.txt file2.txt file3.txt  #用空格隔开
touch report_{1..10}.log  #花括号创建 report_1.log 到 report_10.log 共10个文件。
```

## 常用选项

|   |   |   |
|---|---|---|
|`-a`|`--time=atime`|只更改文件的**访问时间** (Access Time)|
|`-m`|`--time=mtime`|只更改文件的**修改时间** (Modification Time)|
|`-c`|`--no-create`|**不创建**任何新文件|
|`-d`|`--date=字符串`|使用指定的日期时间字符串，而不是当前时间|
|`-r`|`--reference=参考文件`|将目标文件的时间戳设置为与**参考文件**相同|
|`-t`||使用指定格式 `[[CC]YY]MMDDhhmm[.ss]`<br><br>的时间戳|
|`-h`|`--no-dereference`|影响符号链接本身的时间戳，而非其指向的文件|
|`--help`||显示帮助信息并退出|
|`--version`||显示版本信息并退出|

## 注意事项

- **与** `**mkdir**` **的区别**：`touch` 用于创建**文件**，而 `mkdir` 用于创建**目录**。
- **文件权限**：`touch` 创建新文件时，默认权限为 `0666`，但会受到当前 `umask` 值的影响。
- **三种时间戳**：Linux 文件有三种时间：

- **访问时间 (atime)**：文件内容被读取时更新。
- **修改时间 (mtime)**：文件内容被修改时更新。
- **更改时间 (ctime)**：文件属性（如权限、所有者）被修改时更新。  
    `touch` 命令可以修改 `atime` 和 `mtime`，但**无法直接修改** `**ctime**`。

---

# `/bin/bash`

**只能继承启动它的父进程的用户身份**

### **1.** `**/bin/bash**` **直接执行 —— 还是你自己**

当你在一个普通用户（比如 `user1`）的 shell 里直接敲 `/bin/bash` 时，系统做了这些事：

- 当前 shell 调用 `fork()` 创建一个子进程，子进程完全复制父进程的状态，包括用户 ID 和组 ID（UID、GID）。
- 子进程用 `execve()` 执行 `/bin/bash`，此时新 `bash` 进程的真实用户 ID (RUID) 和有效用户 ID (EUID) 都是 `user1`。
- 新 `bash` 没有任何理由去改变身份，所以它自然而然地继续以 `user1` 的身份运行。

因此你得到的是一个嵌套的、但身份未变的子 shell，和父 shell 是同一个用户。

### 2. `sudo /bin/bash` —— 借助 “SUID 跳板”

`sudo` 的工作方式完全不同：

`sudo` 可执行文件本身被设置了 **SUID 位**，且属主是 `root`：

- bash

```
$ ls -l /usr/bin/sudo
-rwsr-xr-x 1 root root ... /usr/bin/sudo
```

这个 `s` 意味着：**无论谁运行** `**sudo**`**，这个进程的有效用户 ID (EUID) 都会立即变成** `**root**`。

- `sudo` 启动后，凭借其 EUID=0 的权限，可以验证你的密码（或免密配置），然后通过系统调用（如 `setuid()`、`setgid()`）将进程的所有用户 ID（真实、有效、保存等）**切换为目标用户**（默认是 root）。
- 最后，`sudo` 调用 `execve()` 执行你指定的命令（比如 `/bin/bash`），此时启动的 `bash` 进程的 RUID 和 EUID 就都变成了目标用户。

所以 `sudo /bin/bash` 让你得到一个 root shell，**并不是** `**bash**` **自己“跳”过去的，而是** `**sudo**` **把** `**bash**` **放进了 root 的“身份外套”里再启动的**。

`su` 命令的原理也一样，它同样是带有 SUID 位的程序，可以切换到任何用户。

---

# 进程用户身份(id)

### 核心概念：三个（或四个）用户 ID

每个进程都拥有至少这三个用户 ID，它们保存在内核的进程控制块中：

|   |   |   |
|---|---|---|
|简称|全称|含义|
|**RUID**|Real User ID（真实用户 ID）|谁**真正启动**了这个进程（即**登录用户或父进程的 RUID**）|
|**EUID**|Effective User ID（有效用户 ID）|进程**当前**进行权限检查时使用的 ID（“我现在是以谁的身份在干活”）|
|**SSUID**|Saved Set-User-ID（保存的设置用户 ID）|用于**暂存**一个特权身份，以便之后可以在特权和非特权之间切换|

此外还有一个较少用到的 **FSUID**（文件系统用户 ID），通常与 EUID 保持一致，专门用于文件系统权限检查，一般不用特别关注。

对于组，也有对应的 RGID、EGID、SSGID，原理完全一样，这里只讲用户 ID。

### 1. RUID —— 你的“根”

RUID 回答的问题是：**这个进程最初是谁的？**  
当你**登录系统**时，登录进程（比如 `login` 或 `sshd`）会为你启动第一个 shell，这个 shell 的 RUID 就是你的用户 ID。之后你启动的所有进程，默认都会**继承父进程的 RUID**。**普通程序没有权限更改 RUID**（除非当前 EUID 为 0，即 root）。

所以，无论你怎么折腾，一个普通用户的进程在正常情况下，**RUID 永远是你自己（登录系统的身份）**。`**whoami**` **命令实际上显示的是 EUID**，但 `**id -ru**` **可以查看 RUID**：

```
echo "RUID: $(id -ru)  EUID: $(id -u)"
```

### 2. EUID —— 决定“你能做什么”的 ID

**权限检查（比如能否打开一个文件、能否绑定 1024 以下端口）只看 EUID，不看 RUID。**

内核在判断进程是否拥有某项特权时，检查的是 EUID：

- EUID=0 → root 权限。
- EUID=1000 → 普通用户 user1 权限。

多数时候，EUID 等于 RUID。但当程序文件上设置了 **SUID 位** 时，事情就变了：用 `execve()` 执行该程序时，内核会将新进程的 EUID 自动设置为**文件属主的 ID**，而不是调用者的 RUID。这就是你之前看到的 `sudo`、`find`（带 SUID）能够获得特权的原因。

示例：

- `/usr/bin/passwd` 的属主是 root，且设置了 SUID 位。你运行 `passwd` 时，进程的 RUID 仍是你的 ID，但 EUID 变成了 0，因此才能修改 `/etc/shadow`（只有 root 可写）。

### 3. SSUID —— “特权备份”

SUID 程序启动后，EUID 被设为文件属主（比如 0）。此时内核会同时把 **EUID 的值复制一份保存到 SSUID** 中。这就相当于给进程留下了一个“特权的存档”，之后就可以用系统调用在 RUID 和 SSUID 之间切换 EUID。

例如，`passwd` 进程在修改完密码后，为了安全，可以将 EUID 切换回 RUID（变成普通用户），之后万一又需要临时提升权限，可以从 SSUID 再恢复成 root，而不需要重新执行一个 SUID 程序。

可以用下面的系统调用操作这些 ID：

- `setuid(uid)`：如果 EUID 是 0，可以把 RUID、EUID、SSUID 一次性全改成 `uid`（永久切换）。
- `seteuid(euid)`：只修改 EUID，前提是目标 `euid` 等于 RUID 或 SSUID（即只能在这两个身份之间跳）。
- `setreuid(ruid, euid)`：分别设置 RUID 和 EUID，同样受限于“合法值”规则。

### 总结

- **RUID**：你是谁（真实身份）。
- **EUID**：你现在能以谁的身份行事（决定权限）。
- **SSUID**：保留的“特权身份”，用来在 RUID 和特权之间临时切换 EUID。
- **SUID 程序**执行时，EUID 会被设为文件属主，同时 SSUID 保存这份特权。
- Shell 的 `-p` 参数阻止了因 EUID 与 RUID 不等而主动降权的行为，从而保留了借来的 EUID。

---

# Linux用户ugo

### 1. 用户（User）—— 符号为 `u`

`u` 代表 **User（文件的所有者）**，即**这个文件/目录是谁创建的**（或者说属于谁的）。

- **本质**：每个用户都有一个唯一的数字编号（UID，用户 ID）。root 的 UID 是 0。
- **权限含义**：`u` 的权限决定**文件主人**自己能对这个文件做什么。
- **例子**：假设你（用户 `kali`）在自己的家目录创建了一个 `secret.txt`，那么 `u` 就是指 `kali` 自己。`u` 的权限（如 `rw-`）决定了你本人能不能读或写它。

### 2. 用户组（Group）—— 符号为 `g`

`g` 代表 **Group（文件所属的组）**，即**这个文件属于哪个部门的共享权限**。

- **本质**：一个组里可以包含多个用户。每个用户都有一个**主组（Primary Group）**（通常默认和用户名同名），还可以加入多个**附加组（Supplementary Groups）**。
- **权限含义**：`g` 的权限决定**同一个部门（组）里的其他同事**能对这个文件做什么。
- **例子**：假如你创建了文件，并且这个文件所属的组是 `sudo`。那么组内其他同样属于 `sudo` 组的成员，就能根据 `g` 的权限（如 `r--` 只读）来处理这个文件，而普通非 `sudo` 组的员工则不行。

### 3. 其他用户（Others）—— 符号为 `o`

`o` 代表 **Others（系统内除所有者和组之外的其他所有人）**。

- **注意**：`o` 不是指“其他人（某个特定人）”，而是指**“陌生人（既不是文件主人，也不属于文件所属组里的任何人）”**。
- **权限含义**：`o` 的权限是**安全底线**，决定了系统里所有其他无关用户对这个文件的访问上限。
- **例子**：如果 `secret.txt` 的 `o` 权限是 `r--`，那公司里任何一个不属于 `kali` 用户且不属于 `sudo` 组的打杂人员，都能偷看这个文件。所以通常我们会把 `o` 设置为 `---`（无权限），保护隐私。

### 关于组的进阶细节（主组 vs 附加组）

在 Kali 中，当你新建一个用户时，系统会默认创建一个**同名用户组**（比如用户 `kali`，组也叫 `kali`）。这就是用户的主组。

- **主组**：用户创建文件时，文件默认所属的组就是用户的主组（所以你创建文件，`g` 默认就是你自己的同名组）。
- **附加组**：用户可以通过 `usermod -aG 组名 用户名` 加入其他组（比如 `sudo` 组）。加入后，该用户就同时拥有了主组和附加组的“双重身份”。

**重点区分**：`g` 权限看的是**文件所属的组**，而不是“用户当前在哪个组”。只要你的用户身份属于这个文件关联的那个组，你就享有 `g` 的权限。
