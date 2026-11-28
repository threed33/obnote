# Topsecctf

# web

```
Fakebook (网鼎杯2018)
提示
    view.php存在SQL注入
    用户数据使用了序列化存储
    getBlogContents()使用了curl，存在SSRF
    反序列化+SQLi+SSRF组合利用
    38.55.146.39:32997
PHP文件上传
一个简单的文件上传功能，只允许上传GIF图片。
你能绕过限制，上传webshell获取flag吗？
提示
    检查前端验证和后端验证的区别
    MIME类型可以伪造
    38.55.146.39:32840

SQL盲注
网站有一个登录页面，但使用User-Agent头进行了额外的查询。
提示
    User-Agent头直接拼接到SQL查询中
    没有回显，需要盲注
    SQLite注入：使用sqlite_master代替information_schema
    字符串连接使用||操作符
    38.55.146.39:32949

XSS基础
某网站有一个留言板功能，管理员会定期查看留言。
你能利用XSS漏洞获取管理员的flag吗？
提示
    留言板内容没有过滤
    管理员使用bot自动查看留言
    尝试构造XSS payload
    38.55.146.39:32871

文件上传与文件包含
网站有一个ping工具和一个文件上传功能，还有一个隐藏的文件包含点。
提示
    ping.php有命令注入，但过滤了特殊字符
    you_find_upload.php有LFI漏洞
    使用php://filter绕过
    38.55.146.39:32903
胖虎 - Web压轴题
综合Web安全挑战，包含文件上传、SQL注入、认证绕过。
提示
    filter函数使用str_ireplace，可以双写绕过（uniunionon → union）
    file_checked.php存在SQL注入
    需要绕过filter提取flag表中的数据
    管理员账号: panghu / gangtianwu666
    38.55.146.39:32931
```

# crypto

```
Hafuhafu
哈希函数的单向性真的无法破解吗？
提示
    观察哈希值的长度和格式
    尝试在线MD5查询平台
    常见弱密码字典
    附件地址："C:\Users\Endur\Desktop\topsecctf\crypto\Hafuhafu附件.zip"
    9c6bf34003876e0b4d2071ede03d77ca
Not Only Base
这看起来像Base编码，但不是Base64。
提示
    观察字符集范围
    尝试Base32、Base16等变体
    注意等号填充符
    附件地址："C:\Users\Endur\Desktop\topsecctf\crypto\NotOnlyBase附件.zip"

RSA
RSA是最经典的非对称加密算法。
提示
    公钥中的n非常小（3233）
    分解n为p=61和q=53
    计算私钥d，解密每个字符
    附件地址："C:\Users\Endur\Desktop\topsecctf\crypto\RSA基础附件.zip"
    
凯撒加密
凯撒大帝的加密方式流传至今。
提示
    密文是ASCII码数字
    注意数字与明文字符的偏移关系
    密钥是经典数字5
    "C:\Users\Endur\Desktop\topsecctf\crypto\凯撒加密附件.zip"
多次编码
某个神秘组织使用了一种多层编码方式来隐藏信息。
提示
    观察密文特征
    尝试Base家族+HTML实体编码
    从最外层逐层解码
    "C:\Users\Endur\Desktop\topsecctf\crypto\多次编码附件.zip"

Trace The Hacker - Crypto压轴题
一个黑客入侵了服务器，留下了网络流量痕迹。
提示
    使用Wireshark分析PCAP文件
    关注TCP流中的命令执行痕迹
    从流量中还原攻击者的操作步骤
    "C:\Users\Endur\Desktop\topsecctf\crypto\TraceTheHacker附件.zip"
```

# misc

```
Word隐写
看似普通的Word文档暗藏玄机。
下载附件，层层解密。
提示
    注意zip伪加密
    Word文档本质是zip
    多层嵌套结构

图片隐写
嫌疑人A的U盘中发现一张图片，里面藏着证据。
下载附件，提取隐藏的信息。
提示
    使用binwalk分析
    检查是否有嵌入文件
    尝试strings命令

文件恢复
某银行人员的电脑中了病毒，重要文件被篡改。
下载附件，还原被破坏的文件。
提示

    检查文件头Magic Bytes
    使用file命令识别真实文件类型
    修复文件头

流量分析
网络流量中包含SQL注入攻击的记录。
下载PCAP文件，分析攻击流量。
提示
    使用Wireshark打开PCAP
    关注HTTP请求
    按数据包大小排序，找到成功的注入
```

# deepseek才是ctf之神
