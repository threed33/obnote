# 检测
**NodeQuality（NQ）**
（基本信息 / IP质量 / 网络质量 / 回程路由）
[https://github.com/LloydAsp/NodeQuality](https://github.com/LloydAsp/NodeQuality)  
`bash <(curl -sL https://run.NodeQuality.com)`

**TcpQuality（TQ）**
（IPv4回程 / 大包回程 / UDP回程 / 单线程测速）
[https://github.com/ibsgss/TcpQuality](https://github.com/ibsgss/TcpQuality)  
`bash <(curl -fsSL https://raw.githubusercontent.com/ibsgss/TcpQuality/main/runTcpQuality.sh)`

- **图 1 · 基本信息 → HardwareQuality（硬件质量体检）**
    - 仓库：[https://github.com/xykt/HardwareQuality](https://github.com/xykt/HardwareQuality)
    - 单独命令：`bash <(curl -sL https://Check.Place) -H`
    - 内容：虚拟化/内核、CPU（Sysbench + Geekbench 5）、内存、磁盘性能。
- **图 2 · IP质量 → IPQuality（IP 质量体检，挑双 ISP 必跑！）**
    - 仓库：[https://github.com/xykt/IPQuality](https://github.com/xykt/IPQuality)
    - 单独命令：`bash <(curl -sL https://Check.Place) -I`
    - 内容：一张表横向查 `IPInfo` / `ipregistry` / `ipapi` / `IP2Location` / `AbuseIPDB` 的**使用类型与公司类型**（是不是双 ISP、是不是广播 IP 一眼看穿），附带 `Scamalytics`、`IPQS` 风险分和流媒体/AI 解锁。
- **图 3 & 图 4 · 网络质量 & 回程路由 → NetQuality（网络质量体检）**
    - 仓库：[https://github.com/xykt/NetQuality](https://github.com/xykt/NetQuality)
    - 单独命令：`bash <(curl -sL https://Check.Place) -N`
    - 内容：BGP 上游与同 `/24` 活跃邻居数、全国三网 TCP 大包延迟色块图、以及基于 **NextTrace API** 的三网回程路由。

