下面按“日常操作 → 查询排障 → CachyOS 注意事项”给你一份实用速查。
`pacman` 是 Arch Linux / CachyOS 的官方包管理器，负责安装、升级、卸载和查询软件包，并自动处理依赖。

基本格式：

```bash
pacman <操作> [选项] [软件包名]
```

## 1. 日常最常用命令

| 需求 | 命令 | 说明 |
|---|---|---|
| 更新整个系统 | `sudo pacman -Syu` | **推荐定期执行**，同步仓库并升级所有软件 |
| 安装软件 | `sudo pacman -S firefox` | 自动安装依赖 |
| 一次安装多个 | `sudo pacman -S git vim curl` | 包名用空格分隔 |
| 跳过已是最新的包 | `sudo pacman -S --needed git vim` | 批量安装时很实用 |
| 卸载软件 | `sudo pacman -R firefox` | 保留其他依赖包 |
| 连同无用依赖卸载 | `sudo pacman -Rs firefox` | 更常用的卸载方式 |
| 同时删除软件配置 | `sudo pacman -Rns firefox` | 更彻底，执行前确认 |
| 安装本地软件包 | `sudo pacman -U ./xxx.pkg.tar.zst` | 也可用于安装缓存中的旧版本 |

**不要单独执行 `sudo pacman -Sy` 或 `sudo pacman -Sy 包名`。**  
这可能造成“部分升级”，导致新软件与旧系统库不兼容。仓库提示 `404` 或找不到软件时，通常应执行：

```bash
sudo pacman -Syu
```

## 2. 搜索和查询

这些查询命令不需要 `sudo`：

```bash
pacman -Ss firefox       # 搜索仓库中的软件
pacman -Qs firefox       # 搜索已安装的软件
pacman -Si firefox       # 查看仓库软件详情
pacman -Qi firefox       # 查看已安装软件详情
pacman -Q               # 列出所有已安装软件
pacman -Qe              # 只列出主动安装的软件
pacman -Qm              # 列出非官方仓库软件，例如 AUR 包
pacman -Qdt             # 查找可能成为孤儿的依赖包
```

查文件与软件包的关系：

```bash
pacman -Ql firefox       # 查看 firefox 安装了哪些文件
pacman -Qo /usr/bin/firefox
                         # 查询某个文件属于哪个软件包
pacman -F usr/bin/firefox
                         # 反向搜索：哪个仓库软件提供该文件
sudo pacman -Fy         # 文件数据库不存在或过旧时，先刷新
```

查看某个命令由哪个包提供：

```bash
pacman -Qo "$(command -v vim)"
```

## 3. 缓存与维护

已下载的软件包通常保存在：

```text
/var/cache/pacman/pkg/
```

建议保留最近几个版本，方便升级出问题后回退：

```bash
sudo pacman -S pacman-contrib
sudo paccache -r
```

`paccache -r` 默认保留每个软件包最近 **3 个缓存版本**。不建议随便执行 `pacman -Scc`，它会清空全部缓存。

常用记录和配置位置：

```bash
less /var/log/pacman.log     # 查看安装、升级、卸载历史
/etc/pacman.conf            # pacman 主配置
/etc/pacman.d/mirrorlist    # Arch 镜像源配置
```

## 4. CachyOS 中安装 AUR 软件

`pacman` **不能直接安装 AUR 软件包**。如果系统已经安装 `paru`：

```bash
paru -Ss 软件名       # 搜索官方仓库和 AUR
paru -S 软件名        # 安装
paru -Syu            # 更新官方仓库及 AUR 软件
```

AUR 包由社区维护，安装前注意查看 `PKGBUILD`，不要无确认地使用 `--noconfirm`。

## 5. 常见故障

**提示数据库被锁定：**

```text
unable to lock database
```

先检查是否仍有 pacman 或系统更新程序运行：

```bash
pgrep -a pacman
```

只有确认没有更新进程时，才删除遗留锁文件：

```bash
sudo rm /var/lib/pacman/db.lck
```

**升级后需要回退，且缓存里还有旧版本：**

```bash
ls /var/cache/pacman/pkg/ | less
sudo pacman -U /var/cache/pacman/pkg/软件包旧版本.pkg.tar.zst
```

日常只需先记住这五行：

```bash
sudo pacman -Syu          # 更新系统
sudo pacman -S 包名       # 安装
sudo pacman -Rs 包名      # 卸载及无用依赖
pacman -Ss 关键词         # 搜索仓库
pacman -Qs 关键词         # 搜索已安装软件
```

---

在 `pacman` 里，**大小写含义不同**：大写字母通常表示主要操作，小写字母表示附加选项。

## 大写 `-S`：同步／安装软件

`-S` 等价于 `--sync`，表示针对**软件仓库**执行操作，常用于安装或升级软件：

```bash
sudo pacman -S vim       # 安装 vim
sudo pacman -Syu         # 同步仓库数据库并升级整个系统
```

这里的“同步”不只是同步软件列表，也包括把仓库中的软件包安装到本机。

## 小写 `-s`：取决于前面的大写操作

### `-Ss`：搜索仓库中的软件

```bash
pacman -Ss vim
```

- `S`：操作软件仓库
- `s`：search，搜索
- 合起来：在仓库软件名称和描述中搜索 `vim`

### `-Qs`：搜索已安装的软件

```bash
pacman -Qs vim
```

- `Q`：query，查询本机软件数据库
- `s`：search，搜索
- 合起来：只搜索本机已经安装的软件

### `-Rs`：卸载时递归处理依赖

这里的 `s` **不是搜索**，而是 recursive（递归）：

```bash
sudo pacman -Rs vim
```

- `R`：remove，卸载软件
- `s`：recursive，同时卸载不再被其他软件需要的依赖

## 对照记忆

| 命令 | 含义 |
|---|---|
| `pacman -S vim` | 安装 vim |
| `pacman -Ss vim` | 搜索仓库里的 vim |
| `pacman -Qs vim` | 搜索已安装的 vim |
| `pacman -Rs vim` | 卸载 vim 及不再需要的依赖 |

简单记：**`S` 是安装/同步，`s` 在 `S/Q` 后表示搜索，在 `R` 后表示递归。**