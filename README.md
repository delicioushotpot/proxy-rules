# OpenClash 分流规则集

24 个 classical / yaml 规则集共 3,614 条（主规则末尾另有 GEOIP 和 MATCH），另有独立的国内分流规则集（`Domestic.yaml` / `Domestic-IPs.yaml`）。整套使用时，将[完整 Mihomo 分流配置](mihomo.yaml)中的 provider 合并到现有配置，并按其中的 rules 顺序引用。策略组需在客户端中存在；规则文件每 24 小时刷新。单独订阅时，复制表中对应的 Raw 链接。

| 原顺序 | 规则集 | 条数 | 策略 | 订阅 |
|---|---|---:|---|---|
| 1–3 | [tailscale](rules/network/tailscale.yaml) | 3 | DIRECT | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/network/tailscale.yaml) |
| 4–4 | [fast](rules/services/fast.yaml) | 1 | 🇨🇳 台湾节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/services/fast.yaml) |
| 5–5 | [dytt](rules/media/dytt.yaml) | 1 | 🎯 全球直连 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/media/dytt.yaml) |
| 6–6 | [linkedin](rules/services/linkedin.yaml) | 1 | ♻️ 自动选择 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/services/linkedin.yaml) |
| 7–8 | [claude](rules/ai/claude.yaml) | 24 | 🇸🇬 Claude节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/ai/claude.yaml) |
| 9–10 | [openai](rules/ai/openai.yaml) | 3 | 🇸🇬 ChatGPT节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/ai/openai.yaml) |
| 11–18 | [siri-ai](rules/ai/siri-ai.yaml) | 26 | 🇸🇬 ChatGPT节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/ai/siri-ai.yaml) |
| 新增 | [antigravity](rules/ai/antigravity.yaml) | 28 | 🇺🇸 美国节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/ai/antigravity.yaml) |
| 19–21 | [us-streaming](rules/media/us-streaming.yaml) | 3 | 🇺🇸 美国节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/media/us-streaming.yaml) |
| 22–27 | [meta-ai](rules/ai/meta-ai.yaml) | 6 | 🇺🇸 美国节点 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/ai/meta-ai.yaml) |
| 30 | [auto-select](rules/services/auto-select.yaml) | 1 | ♻️ 自动选择 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/services/auto-select.yaml) |
| 34–36 | [direct-ip](rules/network/direct-ip.yaml) | 3 | DIRECT | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/network/direct-ip.yaml) |
| 37–102 | [direct-0037](rules/profile/direct-0037.yaml) | 66 | 🎯 全球直连 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/direct-0037.yaml) |
| 103–691 | [reject-0103](rules/profile/reject-0103.yaml) | 589 | 🛑 全球拦截 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/reject-0103.yaml) |
| 692–1706 | [app-filter-0692](rules/profile/app-filter-0692.yaml) | 1015 | 🍃 应用净化 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/app-filter-0692.yaml) |
| 1707–1741 | [google-fcm-1707](rules/profile/google-fcm-1707.yaml) | 35 | 📢 谷歌FCM | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/google-fcm-1707.yaml) |
| 1742–1786 | [direct-1742](rules/profile/direct-1742.yaml) | 45 | 🎯 全球直连 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/direct-1742.yaml) |
| 1787–1865 | [microsoft-1787](rules/profile/microsoft-1787.yaml) | 79 | Ⓜ️ 微软服务 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/microsoft-1787.yaml) |
| 1866–1901 | [apple-1866](rules/profile/apple-1866.yaml) | 36 | 🍎 苹果服务 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/apple-1866.yaml) |
| 1902–1914 | [telegram-1902](rules/profile/telegram-1902.yaml) | 13 | 📲 电报信息 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/telegram-1902.yaml) |
| 1915–1959 | [ai-services-1915](rules/profile/ai-services-1915.yaml) | 45 | 💬 Ai平台 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/ai-services-1915.yaml) |
| 1960–2309 | [foreign-media-1960](rules/profile/foreign-media-1960.yaml) | 350 | 🌍 国外媒体 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/foreign-media-1960.yaml) |
| 2310–2728 | [proxy-2310](rules/profile/proxy-2310.yaml) | 419 | 🚀 节点选择 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/proxy-2310.yaml) |
| 2729–3550 | [direct-2729](rules/profile/direct-2729.yaml) | 822 | 🎯 全球直连 | [Raw](https://raw.githubusercontent.com/delicioushotpot/proxy-rules/main/rules/profile/direct-2729.yaml) |

## 单项导入示例

- **OpenClash / Mihomo**　参考 [Siri AI 示例](examples/mihomo/siri-ai.yaml)、[Antigravity 示例](examples/mihomo/antigravity.yaml) 或 [Meta AI 示例](examples/mihomo/meta-ai.yaml)，将 provider 合并到现有的 `rule-providers`（`behavior: classical`、`format: yaml`），并将 `RULE-SET` 放到对应位置。示例每 24 小时更新一次。
- 在图形界面中导入单条规则集时，Behavior 选 `classical`，Format 选 `yaml`，URL 填上表对应的 Raw 订阅地址，策略组请按本机已有策略组调整。

## 目录约定

`rules/<类别>/<服务>.yaml` 是长期订阅路径，统一使用 Clash / Mihomo YAML `payload` 格式，保留规则顺序。更新规则时直接修改原文件，已订阅的客户端会在刷新后取得变更。

`examples/<客户端>/<服务>` 下存放导入片段。支持同一语法的客户端共用示例。
