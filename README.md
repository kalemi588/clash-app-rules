# Clash 分应用分流脚本：让 ChatGPT、YouTube、TikTok 各走各的节点

看 YouTube 用香港节点很快，但 ChatGPT 不支持香港。每次来回切换很麻烦，这个项目就是解决这件事：**给每个 App 建一个自己的节点分组，自动走对地区，互不影响。**

- 下面的代码包含 ChatGPT、YouTube、TikTok、Telegram，另有 17 个 App 的地区对照表
- 按节点名称自动挑选香港、日本、新加坡、美国、台湾节点
- 不改动机场订阅原本的内容，更新订阅后仍然有效
- 不含任何节点和订阅，需要你自己有一份 Clash 订阅

## 快速开始（Clash Verge Rev）

1. 复制下面“分流代码”里的全部内容，代码框右上角有复制按钮。
2. 在 Clash Verge Rev 打开“订阅”页，双击“全局扩展脚本”。
3. 清空原来的内容，贴上代码，保存。原本就有自己脚本的人，请先备份。
4. 到“代理”页，会看到“好用·ChatGPT”“好用·YouTube”等分组。模式要选“规则”。
5. 点开分组，选一个节点。换节点只影响这一个 App。

其他 App 或想改地区，用网页版的[分组代码生成器](https://clashhyjd.blog/shezhi/)勾选后复制，不用自己写。

## 分流代码

```js
// 常用 4 个：ChatGPT、YouTube、TikTok、Telegram
// 用法：贴进 Clash Verge Rev 的“全局扩展脚本”，保存即可
// 说明：https://clashhyjd.blog/shezhi/
function main(config) {
  const all = (config.proxies || []).map((p) => p.name);
  const add = (name, regions, rules) => {
    const nodes = [...new Set(regions.flatMap((r) => all.filter((n) => r.test(n))))];
    if (!nodes.length) return;
    config["proxy-groups"] = [...(config["proxy-groups"] || []), { name, type: "select", proxies: nodes }];
    config.rules = [...rules.map((r) => { const p = r.split(","); p.splice(2, 0, name); return p.join(","); }), ...(config.rules || [])];
  };

  // ChatGPT：日本、新加坡
  add("好用·ChatGPT", [/日本|东京|大阪|JP|Japan/i, /新加坡|狮城|SG|Singapore/i], [
    "DOMAIN-SUFFIX,chatgpt.com",
    "DOMAIN-SUFFIX,openai.com",
    "DOMAIN-SUFFIX,oaistatic.com",
    "DOMAIN-SUFFIX,oaiusercontent.com",
  ]);

  // YouTube：香港、日本
  add("好用·YouTube", [/香港|港|HK|Hong ?Kong/i, /日本|东京|大阪|JP|Japan/i], [
    "DOMAIN-SUFFIX,youtube.com",
    "DOMAIN-SUFFIX,youtu.be",
    "DOMAIN-SUFFIX,googlevideo.com",
    "DOMAIN-SUFFIX,ytimg.com",
    "DOMAIN-SUFFIX,ggpht.com",
  ]);

  // TikTok：日本、新加坡
  add("好用·TikTok", [/日本|东京|大阪|JP|Japan/i, /新加坡|狮城|SG|Singapore/i], [
    "DOMAIN-SUFFIX,tiktok.com",
    "DOMAIN-SUFFIX,tiktokv.com",
    "DOMAIN-SUFFIX,tiktokcdn.com",
    "DOMAIN-SUFFIX,tiktokcdn-us.com",
    "DOMAIN-SUFFIX,byteoversea.com",
    "DOMAIN-SUFFIX,ibytedtos.com",
    "DOMAIN-SUFFIX,ibyteimg.com",
    "DOMAIN-SUFFIX,muscdn.com",
    "DOMAIN-SUFFIX,musical.ly",
  ]);

  // Telegram：新加坡
  add("好用·Telegram", [/新加坡|狮城|SG|Singapore/i], [
    "DOMAIN-SUFFIX,telegram.org",
    "DOMAIN-SUFFIX,t.me",
    "DOMAIN-SUFFIX,telegram.me",
    "DOMAIN-SUFFIX,telegra.ph",
    "DOMAIN-SUFFIX,tdesktop.com",
    "DOMAIN-SUFFIX,telesco.pe",
    "IP-CIDR,91.108.0.0/16,no-resolve",
    "IP-CIDR,149.154.160.0/20,no-resolve",
  ]);

  return config;
}
```

## 哪个 App 用哪个地区的节点

| App | 首选地区 | 备选地区 | 避开 |
|---|---|---|---|
| ChatGPT | 日本、新加坡 | 美国、台湾 | 香港、澳门 |
| Claude | 日本、新加坡 | 美国、台湾 | 香港、澳门 |
| Gemini | 日本、新加坡 | 美国、香港 | AI Studio 避开香港 |
| Copilot | 香港、日本 | 新加坡、美国 | 无 |
| Google Play | 香港、台湾 | 日本、新加坡 | 和账号地区不同的节点 |
| YouTube | 香港、日本 | 新加坡、台湾 | 高倍率节点 |
| TikTok | 日本、新加坡 | 美国、台湾 | 香港 |
| Spotify | 香港、台湾 | 日本、新加坡 | 和注册地不同的节点（免费版） |
| Twitch | 香港、日本 | 台湾、新加坡 | 高倍率节点 |
| Telegram | 新加坡 | 香港、美国 | 只配域名不配 IP |
| WhatsApp | 香港、新加坡 | 日本、台湾 | 频繁换地区 |
| Discord | 香港、日本 | 新加坡、美国 | 不支持 UDP 的节点 |
| Instagram | 日本、新加坡 | 香港、台湾 | 自动切换地区 |
| X（推特） | 日本、香港 | 新加坡、美国 | 自动切换地区 |
| GitHub | 香港、日本 | 新加坡、美国 | 只开系统代理就用 SSH |
| Steam | 香港、日本 | 新加坡、台湾 | 用节点下载游戏 |
| Google 学术 | 日本、美国 | 新加坡、香港 | 多人挤的热门节点 |

地区依据各 App 官方支持名单和使用特点整理，核对于 2026 年 12 月。每个 App 选这个地区的原因，见 [Clash好用节点](https://clashhyjd.blog/)。

## 各客户端能不能用

| 客户端 | 能不能用这段代码 |
|---|---|
| Clash Verge Rev | 可以，贴进“全局扩展脚本” |
| Clash Party（原 Mihomo Party） | 可以，放进 JavaScript 覆写 |
| Clash Meta for Android | 不支持，在“代理”页手动选节点 |
| Clash for Windows | 已停更，不建议使用 |

## 常见问题

**贴上以后没有出现新分组？**
订阅里没有对应地区的节点时，脚本会跳过那个 App，不会报错。先看节点名称有没有写“日本”“JP”这类地区名。

**节点名称没有写地区怎么办？**
脚本靠名称判断地区。名称只写编号的，需要在脚本的正则里加上你的节点名称。

**换了节点，App 还是打不开？**
到“连接”页关闭全部连接，再重新打开 App。还是不行，看[代理页怎么选节点](https://clashhyjd.blog/clash-verge-jiedian/)。

**脚本安全吗？**
代码全部公开，只在本机修改 Clash 配置，不联网、不收集资料。

## 测试情况

- 这段代码生成的配置通过了 mihomo 内核的配置检查。
- 没有在每一个客户端版本上逐一实测。遇到问题请开 Issue，写明客户端名称和版本，**不要贴订阅链接**。

## 更新记录

- 2026-12-25：第一版。

## 说明

本项目不是 Clash、Mihomo 或表格中任何 App 的官方项目，也不提供节点。请遵守所在地的法律法规。代码可以自由使用和修改。
