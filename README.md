# AltasCI CNSA 2.0 PQC CA Lab Reference

# 该实验已经完成，详见[AltasCI 后量子CA实验仓库](https://github.com/phil616/altasci-pqc-lab)

参考配置版本 v1.0.0。 实验室周期：2026-12-18 ~ 2026-12-22;

本规范面向完全后量子PKI。参考配置采用一个根 CA、三个用途独立的中间 CA，并定义 ML-DSA-87 证书与吊销列表，以及配套的纯后量子 TLS 1.3 配置。尽力满足CNSA2.0标准。

| 文档 | 内容 |
| --- | --- |
| [PKI 架构与证书配置](pki-profile.md) | 概述、CA 层级、X.509 字段、算法标识和签发约束 |
| [吊销与公开发布配置](revocation-profile.md) | CRL 签名、发布格式、有效期、验证和轮换期间的并行发布 |
| [HTTPS 与 mTLS 配置](tls-profile.md) | TLS 1.3 参数、身份授权、协议扩展状态和互操作判据 |
| [标准与来源](standards.md) | 正式标准、参考资料、草案版本及适用范围 |

文中的“必须”是声明符合本参考配置的必要条件。“应”表示推荐要求，偏离时应记录理由和互操作影响。“可”表示可选项。IETF 和 NIST 文献各自定义其适用的协议或算法。CA 层级、用途划分和验收范围由本配置定义。

[标准状态与配置边界](standards.md)

## 实验室声明

1. 实验室的实验内容均属于公共领域知识，实验给出的策略，结论，推荐做法均只限于特定实验，不保障最终的泛用性。
2. 关于完全后量子的CA机构和具体的通讯标准、工具，可以参考[AltasCI NGP Project](https://github.com/phil616/altasci-ngp)
3. 本仓库镜像在 [AltasCI CNB](https://cnb.cool/altasci/altasci-cnsa-2.0)
