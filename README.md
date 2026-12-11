# proxy-rules

自用分流规则。上游跟 [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community)，每天自动更新一次，再补上上游没收录的域名。

## 规则集

| 名字 | 内容 | 条数 |
|---|---|---|
| `xai-grok` | xAI / Grok / Grok Bot / X（推特） | 见文件头 |
| `apple-intelligence` | Apple Intelligence / Siri（必须走美国节点） | 见文件头 |
| `openai` | OpenAI / ChatGPT / Sora，含生图、登录风控、语音 | 见文件头 |
| `claude` | Anthropic / Claude，跟 v2fly `anthropic` | 见文件头 |
| `ai` | 常见 AI 服务合集，跟 [ddgksf2013 的 Ai 规则](https://ddgksf2013.top/filter/Ai.yaml)（以前靠 Script-Hub 现场转换） | 见文件头 |

`xai-grok` 比上游多的：

- `grokusercontent.com`：Grok 生成的图片、文件和 MCP 沙盒，上游 `xai` 没收
- `cursorvm.com`：Grok Bot 的云电脑。Grok Bot 跑在 Cursor 上，所以 Cursor 的域名也要一起走代理（来源：[Cursor 网络白名单](https://cursor.com/docs/enterprise/network-configuration)）

`openai` 比上游多的：登录和人机验证用的第三方域名（Arkose、Cloudflare challenges、Auth0、WorkOS）、功能开关（Statsig）、帮助中心（Intercom）、`ai.com`，以及生图结果所在的 `oaidalleapiprodscus.blob.core.windows.net`。这些不跟主站走同一个出口，常见现象是登录卡验证、生图失败。

## 订阅地址

国内建议用 jsDelivr，把 `<name>` 换成规则集名字：

| 客户端 | 格式 | 地址 |
|---|---|---|
| Surge / Loon / 小火箭 | classical 文本 | `https://cdn.jsdelivr.net/gh/drstrangerujn/proxy-rules@main/rules/<name>.list` |
| mihomo（Clash Meta） | classical yaml | `https://cdn.jsdelivr.net/gh/drstrangerujn/proxy-rules@main/rules/<name>.yaml` |
| mihomo | domain mrs（更省内存，无关键词规则的才有） | `https://cdn.jsdelivr.net/gh/drstrangerujn/proxy-rules@main/rules/<name>.mrs` |
| sing-box | srs | `https://cdn.jsdelivr.net/gh/drstrangerujn/proxy-rules@main/rules/<name>.srs` |

GitHub 原地址把前缀换成 `https://raw.githubusercontent.com/drstrangerujn/proxy-rules/main/rules/` 即可。

### Surge

```ini
[Rule]
RULE-SET,https://cdn.jsdelivr.net/gh/drstrangerujn/proxy-rules@main/rules/xai-grok.list,AI
```

### mihomo

```yaml
rule-providers:
  xai-grok:
    type: http
    behavior: domain
    format: mrs
    url: https://cdn.jsdelivr.net/gh/drstrangerujn/proxy-rules@main/rules/xai-grok.mrs
    path: ./ruleset/xai-grok.mrs
    interval: 86400
rules:
  - RULE-SET,xai-grok,AI
```

### sing-box

```json
{
  "tag": "xai-grok",
  "type": "remote",
  "format": "binary",
  "url": "https://cdn.jsdelivr.net/gh/drstrangerujn/proxy-rules@main/rules/xai-grok.srs"
}
```

## 出口

xAI 不对中国大陆提供服务，`xai-grok` 建议走美国、日本、德国等节点。

## 怎么加规则

改 `sources/` 下的文件，push 后 Actions 会重新生成 `rules/`：

- `sources/*.yaml`：`upstream` 填 v2fly 的文件名，`extra` 填自己补的域名
- `sources/*.yaml` 也可以写 `classical_upstream`：别人维护的 Surge/Clash classical 规则地址，每天跟一次；拉不到就保留上次的文件
- `sources/*.list`：手写的 classical 规则（DOMAIN / DOMAIN-SUFFIX / DOMAIN-KEYWORD）

本地预览：`pip install pyyaml && python3 build.py`

## Surge 模块（`modules/`）

- `modules/Reloc_AntiSnapback_Pro.sgmodule`：Reloc Pro 按需防回弹模块（拦截 `gs-loc*`、`gsp10-ssl*`、`iphone-ld.apple.com` 与离线基站库 `cl1~5(-cn)`，开启 `include-all-networks = true`，保留 Apple Maps 底图与搜索）。
- `modules/Reloc_AntiSnapback_Ultra.sgmodule`：极限全拦版，在 Pro 基础上额外拦截 `gsp-ssl.ls.apple.com` 与 `DOMAIN-SUFFIX,ls.apple.com`（需配合 OSM/Esri 底图使用）。
