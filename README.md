# Shadowrocket 美国出口分流与 DNS 加强配置

一份面向美国出口节点的小火箭配置：国内常用服务直连，AI、Google 等服务跟随所选节点，并收紧客户端的系统 DNS 使用和回退路径。

配置不含节点、订阅地址、账号或密码。你需要自行添加可用节点。本仓库用于 Shadowrocket，不适用于 Clash / Mihomo 的 YAML 或 JS 配置接口。

## 导入

配置文件：[Shadowrocket-US-DNS-Enhanced.conf](./Shadowrocket-US-DNS-Enhanced.conf)

复制以下 Raw 链接，在 Shadowrocket 的“配置”页点击 `+`，粘贴并下载，然后将下载的配置设为使用中：

```text
https://raw.githubusercontent.com/rockyyve/shadowrocket-us-dns/main/Shadowrocket-US-DNS-Enhanced.conf
```

1. 首页添加并选中自己的美国出口节点。
2. “全局路由”选择“配置”。
3. “🚀 节点选择”保持 `PROXY`，其他服务组可保持默认值。
4. “🧱 DNS 防泄露”保持 `REJECT`。
5. 断开并重新连接后，检查实际访问和 DNS 检测结果。

## DNS 处理

| 查询类型 | 配置方式 |
|---|---|
| 客户端其他本地解析 | Cloudflare DoH，通过首页默认代理节点发送 |
| 显式命中直连域名规则 | 国内 AliDNS DoH |
| 节点域名启动解析 | 单独使用直连的 AliDNS DoH，减少系统 DNS 依赖 |
| 备用 DNS | Google DoH，通过默认代理节点发送 |
| 局域网与反向解析 | 保留限定的系统 DNS 例外 |

普通直连域名不再默认使用系统 DNS；进入 Shadowrocket 的普通 53 端口 DNS 查询使用 `hijack-dns = :53` 接管。公共苹果域名的 `server:system` 例外已移除。

## 使用边界与验证情况

- 这是客户端 DNS 加强配置，不承诺“零泄露”。代理域名仍可能由节点服务器解析，服务器使用的上游 DNS 不由本文件控制。
- 保留原有微信 HTTPDNS 兼容例外；规则集未覆盖的 App 自带 DoH/DoT，以及没有进入 Shadowrocket 的流量，不在统一接管保证内。
- 国内直连域名使用国内加密 DNS 是预期行为。检测页出现国内解析器不应直接等同于故障，需要结合测试域名和实际命中规则判断。
- 配置结构、策略引用已检查；2026-12-02 对两台国内 DoH 入口进行了开启 TLS 校验的查询验证，均返回正常响应。
- 尚未完成 Shadowrocket 实际设备上的 DNS 泄露端到端验证，导入后仍需按设备和网络实测。
- 主配置没有设置自动更新地址；它引用的远程规则集仍由对应维护者管理，更新可能改变匹配范围。

## 来源与许可

基于 [LingJingMaster/Shadowrocket-Rules](https://github.com/LingJingMaster/Shadowrocket-Rules) 的配置整理并加强 DNS 设置，保留上游服务分流。参数参考 [LOWERTOP/Shadowrocket 社区手册](https://github.com/LOWERTOP/Shadowrocket/wiki/)。

本仓库按 [MIT License](./LICENSE) 分发，保留原作者版权与许可声明。
