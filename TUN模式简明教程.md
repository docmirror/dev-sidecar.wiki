## 说明
有些软件不识别系统代理设置和系统证书库（比如uv/gradle/各类弱智构建脚本），而且硬要访问google/github等。

dev-sidecar本体仅支持通过端口代理，在这种情况下无能为力。

借助clash meta(mihomo)的TUN模式,我们就可以通过Clash建立一张虚拟网卡，让流量走这张网卡全部导向dev-sidecar,这样对应用而言即可无感接入dev-sidecar服务。

## 如何使用
~~**注意以下配置仍处于实验阶段，仅供参考。**~~ 据部分用户反馈确认可行，TUN模式进入正式支持阶段。

正常开启dev-sidecar后（建议打开dev-sidecar中的【系统代理-代理HTTP请求】），请使用任意支持 **clash meta内核（旧版clash不行！）** 的clash软件，导入如下配置并选择 **【虚拟网卡/TUN模式】** 启动（**注意不是订阅地址！**）：

```yaml
mode: rule
log-level: info

tun:
  enable: true
  stack: gvisor
  auto-route: true
  auto-detect-interface: true

proxies:
  - name: "LOCAL-HTTP"
    type: http
    server: 127.0.0.1
    port: 31180
  - name: "LOCAL-HTTPS"
    type: http
    server: 127.0.0.1
    port: 31181

dns:
  enable: true
  listen: 0.0.0.0:53
  ipv6: false
  hijack:
    - 0.0.0.0:53
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/16
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - time.*.com
    - "*.pool.ntp.org"
  nameserver:
    - 223.5.5.5
    - tls://1.1.1.1
  fallback:
    - https://dns.google/dns-query
    - 223.6.6.6
  fallback-filter:
    geoip: true
    geoip-code: CN
    ipcidr:
      - 240.0.0.0/4

find-process-mode: always
rules:
  # 0. 防止dev-sidecar流量循环
  # Linux GUI 路径
  - PROCESS-PATH,/opt/dev-sidecar/@docmirrordev-sidecar-gui,DIRECT
  # Windows 文件名
  - PROCESS-NAME,dev-sidecar.exe,DIRECT
  # Mac GUI 路径（手头没有Mac设备，不知道路径和文件名，用AI猜的）
  - PROCESS-PATH,/Applications/Dev\ Sidecar.app/Contents/MacOS/dev-sidecar,DIRECT

  # 1. IPv6 全部直连（最高优先级）
  - IP-CIDR,::/0,DIRECT

  # 2. 本机流量
  - IP-CIDR,127.0.0.0/8,DIRECT
  - IP-CIDR,::1/128,DIRECT

  # 3. 内网/LAN（必须在端口规则前！）
  - IP-CIDR,192.168.0.0/16,DIRECT
  - IP-CIDR,10.0.0.0/8,DIRECT
  - IP-CIDR,172.16.0.0/12,DIRECT
  - IP-CIDR,100.64.0.0/10,DIRECT
  - IP-CIDR,169.254.0.0/16,DIRECT
  - IP-CIDR,224.0.0.0/4,DIRECT
  - IP-CIDR,240.0.0.0/4,DIRECT

  # 4. 剩余 UDP 直连（HTTP 代理无法处理 UDP）
  - NETWORK,udp,DIRECT

  # 5. 仅非内网的 80/443 走代理
  - DST-PORT,80,LOCAL-HTTP
  - DST-PORT,443,LOCAL-HTTPS

  # 6. 兜底
  - MATCH,DIRECT
```

与使用ds为局域网提供代理同理，也可以由一台局域网设备运行ds服务，其他设备上运行clash并在本机提供TUN模式，仅需在配置中修改LOCAL-HTTP和LOCAL-HTTPS的IP地址即可。

clash软件选择：【广告位招租】（据反馈clash mi似乎不行）
