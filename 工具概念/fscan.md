# fscan

# https://github.com/shadow1ng/fscan

# go语言写的开源自动化内网综合漏洞扫描工具

# `fscan.exe -h 192.168.31.13` :只扫单个IP
# `fscan.exe -h 192.168.31.0/24` :扫描整个C段(默认全开模块)
# `fscan.exe -h 192.168.31.0/24 -nobr` :禁用爆破(只扫描端口、漏洞,不跑密码)
# `fscan.exe -h 192.168.31.0/24 -ao` :只做存活主机探测
# `fscan.exe -h 192.168.31.13 -p 80,3306,22` :指定端口扫描

# nmap :侧重端口、服务指纹,不带爆破、漏洞POC
# fscan :一站式,扫完端口自动爆破+漏洞检测,内网横向渗透神器



# 原文
```
# fscan（shadow1ng/fscan）
Go语言写的**开源内网一键综合扫描工具**，红队/CTF/内网渗透最常用，单文件、无依赖、Windows/Linux都能用



## ✅ 核心功能
1. **存活探测**：ping/icmp，扫C段、B段
2. **端口扫描 + 服务识别**：内置大量常用端口，识别SSH、RDP、SMB、MySQL、Redis等
3. **弱口令爆破**：SSH、RDP、SMB、MySQL、MSSQL、Redis、FTP等
4. **漏洞POC检测**：MS17-010（永恒之蓝）、Web漏洞、中间件漏洞等
5. **Web指纹**：CMS、中间件、WAF识别，web poc扫描
6. **内网横向模块**：Redis写公钥、SMB hash登录、反弹shell、域控识别、netbios信息收集

## 📌 常用命令（你靶场直接用）
```bash
# 扫描整个C段（默认全开模块）
fscan.exe -h 192.168.31.0/24

# 只扫单个IP
fscan.exe -h 192.168.31.13

# 禁用爆破（只扫端口、漏洞，不跑密码）
fscan.exe -h 192.168.31.0/24 -nobr

# 只做存活主机探测
fscan.exe -h 192.168.31.0/24 -ao

# 指定端口扫描
fscan.exe -h 192.168.31.13 -p 80,3306,22
```

## 🆚 和nmap对比
- nmap：侧重端口、服务指纹，**不带爆破、漏洞POC**
- fscan：一站式，扫完端口自动爆破+漏洞检测，内网横向渗透神器，上手简单

```