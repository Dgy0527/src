# frp(Fast Reverse Proxy)

# https://github.com/fatedier/frp

# go语言写的内网穿透/反向代理工具;可将位于NAT或防火墙后的本地服务器暴露给互联网



# 原文
```
# frp（Fast Reverse Proxy）
开源、Go语言写的**内网穿透/反向代理工具**，红队、CTF、开发调试都高频用，免费开源
> ⚠️ 仅允许在自己授权的靶场、自己服务器测试；未经授权用来打通内网、远程控制属于违法。

## 两个核心程序
- **frps（服务端）**：放在**有公网IP**的云服务器上，监听端口，等待客户端连接
- **frpc（客户端）**：放在内网机器（靶机、本地虚拟机）上，主动向外连frps，建立隧道

## 原理一句话
内网机器没有公网IP，外网本来连不进去；frpc主动出站连接frps，在中间搭一条隧道，**外网访问云服务器的端口 → 转发到内网机器**（防火墙一般不拦出站）

## 支持协议
TCP / UDP / HTTP / HTTPS / STCP（私密隧道），自带加密、流量压缩、身份认证

## 两种场景
✅ 合法场景：本地调试网站、在家连公司内网SSH、靶场练习
🔴 红队渗透场景：拿到内网机器后，上传frpc，把内网端口（RDP、SMB、数据库）映射到公网VPS，方便外网横向、回连，ATT&CK里T1572隧道技术就是它

## 最简配置示例（新版toml格式）
frps.toml（公网服务器）
```toml
bindPort = 7000
auth.token = "abc123456"
```
frpc.toml（内网靶机）
```toml
serverAddr = "你的VPS公网IP"
serverPort = 7000
auth.token = "abc123456"
[[proxies]]
name = "rdp"
type = "tcp"
localIP = "127.0.0.1"
localPort = 3389
remotePort = 13389
```
启动：
```bash
# 服务端
./frps -c frps.toml
# 客户端
./frpc -c frpc.toml
```
配置好之后，访问`VPSIP:13389`就等于连内网机器的3389远程桌面

## 和其他工具对比
- frp：稳定、文档多、红队最常用，TCP/UDP/HTTP都支持
- ngrok：傻瓜式，不用自己VPS，但免费版限速、容易被WAF识别
- socat：简单端口转发，不适合长期稳定隧道

## 官方地址
[https://github.com/fatedier/frp](https://github.com/fatedier/frp)
官网文档：[https://gofrp.org/zh-cn/](https://gofrp.org/zh-cn/)


```