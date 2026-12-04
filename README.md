# 代理分流规则集

从 OpenClash 生效配置和客户端分流设置整理的规则，供多个客户端订阅同一份文件。

| 规则集 | 匹配范围 | 订阅 |
| --- | --- | --- |
| [Siri AI](rules/ai/siri-ai.list) | 8 条，覆盖 Siri、相关中继、iCloud 网关和定位服务域名 | [Raw 订阅地址](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/ai/siri-ai.list) |
| [Meta AI](rules/ai/meta-ai.list) | 6 条域名后缀规则，含 Meta 共享域名及其子域名 | [Raw 订阅地址](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/ai/meta-ai.list) |

## 导入

- **OpenClash / Mihomo**　参考 [YAML 配置片段](examples/mihomo/siri-ai.yaml)，将 provider 合并到现有的 `rule-providers`，将 `RULE-SET` 放到原 Siri AI 规则段的位置。示例每 24 小时更新一次。
- **Surge / Shadowrocket**　将 [配置片段](examples/surge-shadowrocket/siri-ai.conf) 中的 `RULE-SET` 行加入现有的 `[Rule]` 段，放在通用 Apple 规则和兜底规则之前。

Siri AI 示例沿用原配置的策略组 `🇸🇬 ChatGPT节点`。在其他设备上，请换成该设备已有的策略组。

Meta AI 可使用 [Mihomo 配置片段](examples/mihomo/meta-ai.yaml) 或 [Surge / Shadowrocket 配置片段](examples/surge-shadowrocket/meta-ai.conf)。在图形界面中，名称填 `meta-ai`，Behavior 选 `classical`，Format 选 `text`，URL 填上表的 Meta AI 订阅地址。在原有 6 条规则的位置引用该规则集，策略选择 `美国🇺🇸`。

## 目录约定

`rules/<类别>/<服务>.list` 是长期订阅路径。每行一条匹配条件，保留规则顺序。更新规则时直接修改原文件，已订阅的客户端会在刷新后取得变更。

`examples/<客户端>/<服务>` 下存放导入片段。支持同一语法的客户端共用示例。
