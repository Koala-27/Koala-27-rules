# Koala-27 Mihomo 私有规则

- `mihomo/domain/Private` 合并私有域名与原 ZYC-direct。
- `mihomo/ip/PrivateIP` 保留原 ZYC-directIP 的 IPv4 和 IPv6 地址段。
- `mihomo/domain/fakeip-filter` 从上游 Private 中选取本地命名与反查、路由器管理、NTP、STUN 和联网检测域名。原自定义直连域名仍允许 Fake-IP。

Private 的上游来源为 666OS/rules 的 release 分支提交 75a46b27cf378872a11ccc81e9ae5b1ff6428f55，列表原作者为 YYDS666。TXT 是可审核源文件，MRS 由 Mihomo v1.19.34 生成。其余规则由客户端继续使用上游地址。

[上游 Private 源文件](https://github.com/666OS/rules/blob/release/mihomo/domain/Private.txt)
