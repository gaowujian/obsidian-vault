# HTTPS URL 访问链路与排查工具

## 示例 URL

```text
https://speech-saas-eu.byted.org/admin-console
```

浏览器会拆解为：

```text
协议: https
域名: speech-saas-eu.byted.org
端口: 443
路径: /admin-console
```

注意：`ping` 只能处理域名或 IP，不能处理完整 URL。

```bash
# 错误
ping https://speech-saas-eu.byted.org/admin-console

# 正确
ping speech-saas-eu.byted.org
ping6 speech-saas-eu.byted.org
```

## 1. URL 与浏览器入口

目标：确认 URL、协议、域名、路径是否正确。

常用工具：

- 浏览器地址栏：直接验证用户访问体验。
- Chrome DevTools：查看页面请求、跳转、控制台错误。
- `curl`：从命令行验证 HTTP/HTTPS 访问。

常用命令：

```bash
curl -Iv https://speech-saas-eu.byted.org/admin-console
curl -I -L https://speech-saas-eu.byted.org/admin-console
```

关注点：

- 是否能连接到远端 IP。
- TLS 是否握手成功。
- HTTP 状态码是多少。
- 是否发生 301/302 跳转。

## 2. DNS 解析

目标：确认域名是否能解析，解析到 IPv4 还是 IPv6，是否存在 CNAME。

常用工具：

- `nslookup`：快速查看 DNS 解析结果。
- `dig`：详细查看 A、AAAA、CNAME、TTL 等记录。
- `dscacheutil`：macOS 系统解析器结果，更接近浏览器实际使用结果。
- `scutil --dns`：查看 macOS 当前 DNS 配置。

常用命令：

```bash
nslookup speech-saas-eu.byted.org

dig speech-saas-eu.byted.org
dig A speech-saas-eu.byted.org
dig AAAA speech-saas-eu.byted.org
dig CNAME speech-saas-eu.byted.org

dscacheutil -q host -a name speech-saas-eu.byted.org
scutil --dns
```

常见现象：

```text
NXDOMAIN: 域名不存在，或当前 DNS 环境看不到
SERVFAIL: DNS 服务端异常
timeout: DNS 服务器不可达
只有 AAAA: 只有 IPv6，需要用 ping6 或 IPv6 工具
CNAME 无 A/AAAA: 别名存在，但最终地址没有解析出来
```

## 3. VPN、代理与网络环境

目标：确认当前机器是否处在能访问目标内网域名的网络环境中。

常用工具：

- `env`：查看 shell 代理环境变量。
- `scutil --proxy`：macOS 查看系统代理配置。
- `ifconfig`：查看网卡和 VPN 虚拟网卡。
- `netstat -rn`：查看路由表。
- `curl -v`：查看是否走代理、连接到哪个远端 IP。

常用命令：

```bash
env | grep -i proxy
scutil --proxy
ifconfig
netstat -rn

curl -Iv https://speech-saas-eu.byted.org/admin-console
curl -Iv --noproxy '*' https://speech-saas-eu.byted.org/admin-console
```

关注点：

- 是否连接公司 VPN 或内网。
- DNS 服务器是否切换到内网 DNS。
- 是否被代理影响。
- 路由是否能到达目标地址段。

## 4. IP 连通性

目标：确认本机到目标 IP 是否有基础网络连通性。

常用工具：

- `ping`：IPv4 ICMP 连通性。
- `ping6`：IPv6 ICMP 连通性。
- `traceroute`：IPv4 路由路径。
- `traceroute6`：IPv6 路由路径。

常用命令：

```bash
ping speech-saas-eu.byted.org
traceroute speech-saas-eu.byted.org

ping6 speech-saas-eu.byted.org
traceroute6 speech-saas-eu.byted.org
```

注意：

- `ping` 失败不一定代表 HTTPS 失败。
- 目标可能禁 ICMP。
- 目标可能只有 IPv6，需要用 `ping6`。

## 5. TCP 端口连通性

目标：确认目标的 443 端口是否能建立 TCP 连接。

常用工具：

- `nc`：测试 TCP 端口是否可达。
- `telnet`：老工具，可测 TCP 连接，但不适合分析 HTTPS 内容。
- `curl`：更实用，可同时验证 TCP、TLS、HTTP。

常用命令：

```bash
nc -vz speech-saas-eu.byted.org 443
nc -4 -vz speech-saas-eu.byted.org 443
nc -6 -vz speech-saas-eu.byted.org 443

curl -Iv -w '\nremote_ip=%{remote_ip}\n' \
  https://speech-saas-eu.byted.org/admin-console
```

常见现象：

```text
succeeded: TCP 端口可达
Connection refused: 端口没开，或服务没有监听
Operation timed out: 网络不通、防火墙拦截、路由不通
No route to host: 本机没有到目标地址的路由
```

## 6. TLS / HTTPS 握手

目标：确认 HTTPS 证书、SNI、TLS 握手是否正常。

常用工具：

- `curl -v`：查看 TLS 握手和 HTTP 请求过程。
- `openssl s_client`：专门查看证书链、SNI、TLS 版本。

常用命令：

```bash
curl -Iv https://speech-saas-eu.byted.org/admin-console

openssl s_client \
  -connect speech-saas-eu.byted.org:443 \
  -servername speech-saas-eu.byted.org \
  -showcerts
```

常见问题：

```text
certificate verify failed: 证书不被信任或证书链不完整
hostname mismatch: 证书域名不匹配
SSL handshake failure: TLS 协议、加密套件或网关配置问题
```

## 7. HTTP 请求与状态码

目标：确认服务端是否正常处理 `/admin-console` 这个路径。

常用工具：

- `curl -I`：查看响应头。
- `curl -v`：查看完整请求过程。
- `curl -L`：跟随重定向。
- 浏览器 DevTools Network：查看页面内每个请求。

常用命令：

```bash
curl -I https://speech-saas-eu.byted.org/admin-console
curl -I -L https://speech-saas-eu.byted.org/admin-console
curl -v https://speech-saas-eu.byted.org/admin-console
```

常见状态码：

```text
200: 页面入口正常
301/302: 重定向，需要继续看 Location
401: 未登录
403: 无权限、网关策略或 ACL 拦截
404: 路径不存在或路由未配置
502: 网关到后端失败
503: 后端服务不可用
504: 网关等待后端超时
```

## 8. 网关、负载均衡与后端

目标：确认请求是否经过正确网关，是否打到正确后端。

常用工具：

- `curl -v`：查看响应头里的网关信息。
- Trace ID / Log ID：用于服务端链路日志排查。
- 内部监控平台：查看网关、LB、后端服务状态。

常用命令：

```bash
curl -Iv https://speech-saas-eu.byted.org/admin-console
```

重点记录响应头：

```text
Server
X-Tt-Logid
x-tt-trace-id
x-tt-trace-host
X-Ggw-Config-Version
```

给后端或网关同学排查时，最好提供：

```text
URL
访问时间
HTTP 状态码
X-Tt-Logid
x-tt-trace-id
remote_ip
```

## 9. 前端资源与接口请求

目标：入口 HTML 是 200，但页面白屏、登录失败、功能异常时继续排查。

常用工具：

- DevTools Network：查看 JS、CSS、图片、接口请求是否失败。
- DevTools Console：查看前端运行时报错。
- DevTools Application：查看 Cookie、LocalStorage、登录态。

重点看：

```text
JS/CSS 是否 404
接口是否 401/403/500
是否被重定向到登录页
Cookie 是否缺失或域名不匹配
CORS 是否报错
Console 是否有 JS runtime error
```

## 推荐排查顺序

```bash
# 1. DNS
dscacheutil -q host -a name speech-saas-eu.byted.org
nslookup speech-saas-eu.byted.org

# 2. 连通性，按解析结果选择 IPv4 或 IPv6
ping6 speech-saas-eu.byted.org

# 3. TCP 端口
nc -6 -vz speech-saas-eu.byted.org 443

# 4. HTTPS + HTTP
curl -Iv https://speech-saas-eu.byted.org/admin-console

# 5. 页面内问题
# 使用浏览器 DevTools 查看 Network / Console / Application
```

## 当前案例结论

当前域名解析链路为：

```text
speech-saas-eu.byted.org
  -> CNAME inner-rd.internal-lb-seed.be2a.byted.org
  -> IPv6 fdbd:dccd:cdc4:115e:0:107::
```

验证结果：

```bash
curl -I -L https://speech-saas-eu.byted.org/admin-console
# HTTP/1.1 200 OK

ping6 -c 4 speech-saas-eu.byted.org
# 4 packets transmitted, 4 packets received, 0.0% packet loss
```

结论：

- HTTPS 页面入口可达。
- 该域名当前主要解析到 IPv6。
- 普通 `ping` 默认走 IPv4，因此不适合作为这个 URL 的唯一验证方式。
- 对这个站点，更推荐使用 `curl -Iv` 和 `ping6`。
