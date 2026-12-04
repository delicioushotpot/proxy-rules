# OpenClash 分流规则集

基于 2026-12-04 的运行快照。23 个 classical / text 规则集共 3,545 条，主规则末尾另有 GEOIP 和 MATCH。整套使用时，将[完整 Mihomo 分流配置](mihomo.yaml)中的 provider 合并到现有配置，并按其中的 rules 顺序引用。策略组需在客户端中存在；规则文件每 24 小时刷新。单独订阅时，复制表中对应的 Raw 链接。

| 原顺序 | 规则集 | 条数 | 策略 | 订阅 |
|---|---|---:|---|---|
| 1–3 | [tailscale](rules/network/tailscale.list) | 3 | DIRECT | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/network/tailscale.list) |
| 4–4 | [fast](rules/services/fast.list) | 1 | 🇨🇳 台湾节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/services/fast.list) |
| 5–5 | [dytt](rules/media/dytt.list) | 1 | 🎯 全球直连 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/media/dytt.list) |
| 6–6 | [linkedin](rules/services/linkedin.list) | 1 | ♻️ 自动选择 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/services/linkedin.list) |
| 7–8 | [claude](rules/ai/claude.list) | 2 | 🇸🇬 Claude节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/ai/claude.list) |
| 9–10 | [openai](rules/ai/openai.list) | 2 | 🇸🇬 ChatGPT节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/ai/openai.list) |
| 11–18 | [siri-ai](rules/ai/siri-ai.list) | 8 | 🇸🇬 ChatGPT节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/ai/siri-ai.list) |
| 19–21 | [us-streaming](rules/media/us-streaming.list) | 3 | 🇺🇸 美国节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/media/us-streaming.list) |
| 22–27 | [meta-ai](rules/ai/meta-ai.list) | 6 | 🇺🇸 美国节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/ai/meta-ai.list) |
| 30 | [auto-select](rules/services/auto-select.list) | 1 | ♻️ 自动选择 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/services/auto-select.list) |
| 34–36 | [direct-ip](rules/network/direct-ip.list) | 3 | DIRECT | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/network/direct-ip.list) |
| 37–102 | [direct-0037](rules/profile/direct-0037.list) | 66 | 🎯 全球直连 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/direct-0037.list) |
| 103–691 | [reject-0103](rules/profile/reject-0103.list) | 589 | 🛑 全球拦截 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/reject-0103.list) |
| 692–1706 | [app-filter-0692](rules/profile/app-filter-0692.list) | 1015 | 🍃 应用净化 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/app-filter-0692.list) |
| 1707–1741 | [google-fcm-1707](rules/profile/google-fcm-1707.list) | 35 | 📢 谷歌FCM | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/google-fcm-1707.list) |
| 1742–1786 | [direct-1742](rules/profile/direct-1742.list) | 45 | 🎯 全球直连 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/direct-1742.list) |
| 1787–1865 | [microsoft-1787](rules/profile/microsoft-1787.list) | 79 | Ⓜ️ 微软服务 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/microsoft-1787.list) |
| 1866–1901 | [apple-1866](rules/profile/apple-1866.list) | 36 | 🍎 苹果服务 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/apple-1866.list) |
| 1902–1914 | [telegram-1902](rules/profile/telegram-1902.list) | 13 | 📲 电报信息 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/telegram-1902.list) |
| 1915–1959 | [ai-services-1915](rules/profile/ai-services-1915.list) | 45 | 💬 Ai平台 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/ai-services-1915.list) |
| 1960–2309 | [foreign-media-1960](rules/profile/foreign-media-1960.list) | 350 | 🌍 国外媒体 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/foreign-media-1960.list) |
| 2310–2728 | [proxy-2310](rules/profile/proxy-2310.list) | 419 | 🚀 节点选择 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/proxy-2310.list) |
| 2729–3550 | [direct-2729](rules/profile/direct-2729.list) | 822 | 🎯 全球直连 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/direct-2729.list) |

## 单项导入示例

- **OpenClash / Mihomo**　参考 [YAML 配置片段](examples/mihomo/siri-ai.yaml)，将 provider 合并到现有的 `rule-providers`，将 `RULE-SET` 放到原 Siri AI 规则段的位置。示例每 24 小时更新一次。
- **Surge / Shadowrocket**　将 [配置片段](examples/surge-shadowrocket/siri-ai.conf) 中的 `RULE-SET` 行加入现有的 `[Rule]` 段，放在通用 Apple 规则和兜底规则之前。

Siri AI 示例沿用原配置的策略组 `🇸🇬 ChatGPT节点`。在其他设备上，请换成该设备已有的策略组。

Meta AI 可使用 [Mihomo 配置片段](examples/mihomo/meta-ai.yaml) 或 [Surge / Shadowrocket 配置片段](examples/surge-shadowrocket/meta-ai.conf)。在图形界面中，名称填 `meta-ai`，Behavior 选 `classical`，Format 选 `text`，URL 填上表的 meta-ai 订阅地址。在原有 6 条规则的位置引用该规则集，策略选择 `美国🇺🇸`。

## 目录约定

`rules/<类别>/<服务>.list` 是长期订阅路径。每行一条匹配条件，保留规则顺序。更新规则时直接修改原文件，已订阅的客户端会在刷新后取得变更。

`examples/<客户端>/<服务>` 下存放导入片段。支持同一语法的客户端共用示例。
