# Personal Proxy Rules

EdmundWong98 的个人 Loon / LoonLite 代理规则仓库。

基于 [Loon0x00/LoonLiteRules](https://github.com/Loon0x00/LoonLiteRules) 克隆。2026-12-28 更新了 ChatGPT 语音 IP、Gemini、Copilot、Grok、Meta AI、YouTube 和 Google 规则。来源和验证范围见 [规则检查记录](AUDIT.md)。

## 规则来源

- 原始规则来自 [LoonLiteRules](https://github.com/Loon0x00/LoonLiteRules)。
- 原始规则与基础分类来自 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)。
- 新域名参考 [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community)，Netflix IP 段参考 [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat)。
- ChatGPT 语音 IP、Claude API IP、Telegram IP 采用平台官方公开列表。各文件头记录具体来源。

## Raw 链接

- [ChatGPT.list](https://raw.githubusercontent.com/EdmundWong98/personal-proxy-rules/main/proxy/ChatGPT.list)
- [Twitch.list](https://raw.githubusercontent.com/EdmundWong98/personal-proxy-rules/main/proxy/Twitch.list)
- [规则索引 list.list](https://raw.githubusercontent.com/EdmundWong98/personal-proxy-rules/main/list.list)

## 分类集合

| 分类 | 覆盖平台 | Raw 订阅 |
| --- | --- | --- |
| 海外流媒体 | YouTube、Twitch、Netflix、HBO / Max | [OverseasStreaming.list](https://raw.githubusercontent.com/EdmundWong98/personal-proxy-rules/main/proxy/OverseasStreaming.list) |
| Gemini | Gemini、Google AI Studio、NotebookLM 等 Google AI 服务 | [Gemini.list](https://raw.githubusercontent.com/EdmundWong98/personal-proxy-rules/main/proxy/Gemini.list) |
| 海外 AI | ChatGPT / Sora、Claude、GitHub / Microsoft Copilot、Grok / xAI、Meta AI | [OverseasAI.list](https://raw.githubusercontent.com/EdmundWong98/personal-proxy-rules/main/proxy/OverseasAI.list) |
| 海外通讯软件 | WhatsApp、LINE、Messenger、Signal、Discord、Viber | [OverseasMessaging.list](https://raw.githubusercontent.com/EdmundWong98/personal-proxy-rules/main/proxy/OverseasMessaging.list) |
| 海外社交软件 | Facebook、Instagram / Threads、Twitter / X、Telegram | [OverseasSocial.list](https://raw.githubusercontent.com/EdmundWong98/personal-proxy-rules/main/proxy/OverseasSocial.list) |
| 微软直连 | Rewards、Bing、微软账号、Xbox / Game Pass、Windows、Microsoft 365、OneDrive 等 | [Microsoft.list](https://raw.githubusercontent.com/EdmundWong98/personal-proxy-rules/main/direct/Microsoft.list) |
| CN 地区直连 | 国内常用域名、微信匹配规则、CN GeoIP | [China.list](https://raw.githubusercontent.com/EdmundWong98/personal-proxy-rules/main/direct/China.list) |

集合基于仓库现有平台列表合并，逐条去重。分类订阅将 Twitter 和 Facebook 列表中的 xAI、Meta AI 专用域名归入海外 AI。海外 AI 需排在社交集合之前，避免 `grok.x.com`、`ai.meta.com` 等子域名先命中 `x.com`、`meta.com`。Gemini 继续独立订阅。

2026-11-16 新增六个平台的通讯规则。WhatsApp、Messenger 的专用域名从社交集合移入通讯集合，Telegram 继续归入社交集合。通讯域名参考 V2Fly 当前分类，LINE 的 IP 规则参考 blackmatrix7 Loon 分类，各平台文件头记录来源版本。LINE 集合覆盖聊天相关域名与 IP，购物、游戏、电视等独立域名由各自业务分类维护。

分类导入条目见 [categories.list](https://raw.githubusercontent.com/EdmundWong98/personal-proxy-rules/main/categories.list)。海外各类可分别绑定到 Gemini、海外 AI、流媒体、通讯、社交策略组，微软和 CN 绑定 `DIRECT`。采用 Gemini、海外 AI、流媒体、通讯、社交、微软、CN 的顺序，Google 等综合代理规则按需插在微软之前。

单独订阅时，将 `Microsoft.list` 放在 `OverseasAI.list` 或 `Copilot.list` 之后、通用代理兜底之前，并刷新已订阅的 AI 规则。这样 Copilot 专用接口继续走代理，`www.bing.com`、`location.microsoft.com`、`services.bingapis.com` 和 Rewards 走直连。只更新 AI 列表时，这三个共享域名将由后续规则决定。微软规则按域名匹配，无法覆盖仅有 IP 的游戏连接，也无法指定 Rewards 账号地区。

通讯集合需排在社交集合及 Facebook 单平台规则之前，使 WhatsApp、Messenger 的域名优先命中。社交集合继承 Facebook 的共享 IP 和 ASN 规则，仅可见 IP 的 Meta 请求仍可能命中社交兜底。通话的 UDP 转发依赖节点与客户端支持。

CN 集合提取 `ChinaDomian.list`、`WeChat.list` 中的域名、关键词和 User-Agent 规则，去重后以 `GEOIP,CN` 覆盖国内 IP。IP 归属依赖客户端 GeoIP 数据库。国内云厂商的海内外混合 IP 清单、旧测试 IP 清单及源列表中的固定 IP/ASN 条目由各自独立列表维护。国内域名或微信请求可以解析至境外服务，CN 集合会按域名或应用规则直连这些请求。

更新单平台列表后，在仓库根目录执行以下命令重新生成集合和分类索引。

```sh
python3 scripts/build_collections.py
```

集合包含来源列表中的辅助登录、遥测、共享 CDN 和 IP 规则。集合覆盖范围以表内平台为准，具体账号、节点与地区可用性按客户端实际结果验证。

仓库为 public，raw 地址支持匿名订阅。其他平台可将地址末尾替换为对应文件名。

`list.list` 是 Loon 远程规则配置条目集合，按客户端导入方式使用。单个平台 `.list` 可直接作为远程规则订阅，`direct/` 下的列表选择 `DIRECT`，`proxy/` 下的列表选择 `PROXY` 或你的实际代理策略组。

平台专用规则排在 Google、Facebook 等综合规则之前，国内域名与 IP 直连规则靠后。按客户端实际规则顺序匹配，避免前置通用规则覆盖平台策略。

ChatGPT 语音使用 UDP 3478，代理节点和客户端需要支持 UDP。规则检查覆盖格式、来源差异和典型域名匹配，账号地区、节点解锁、实际播放与登录效果需要在客户端验证。平台和 CDN 地址会变化，各列表为本次审核时的静态快照。
