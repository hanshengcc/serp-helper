<div align="center">

![SERP Helper Banner](./assets/banner.png)

# ⚡ SERP Helper (`@serpHelper_bot`)

**一站式 SEO 关键词批量查量 & 百度/Bing 站长批量绑站提 API Key 自动化平台**

[![Telegram Bot](https://img.shields.io/badge/Telegram-@serpHelper__bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/serpHelper_bot)
[![Language](https://img.shields.io/badge/Docs-中文%20%7C%20English-0ea5e9?style=for-the-badge)](./README.en.md)
[![Pay Per Use](https://img.shields.io/badge/计费模式-按量计费%20·%20失败全额退款-10b981?style=for-the-badge)](https://t.me/serpHelper_bot)

**中文文档** | [English Documentation](./README.en.md)

👉 **立即免费体验（新用户点击 Start 即送体验积分）**：[https://t.me/serpHelper_bot](https://t.me/serpHelper_bot)  
📖 **Telegram 极速图文介绍页（适合群内转发）**：[https://telegra.ph/SERP-Helper-SEO-Automation-Guide-12-18](https://telegra.ph/SERP-Helper-SEO-Automation-Guide-12-18)

</div>

---

## 🎯 解决什么痛点？

做中文 SEO、出海独立站、站群或批量内容站时，最消耗时间的三件事：
1. **批量查搜索量太贵、太慢**：市面 SEO 软件动辄按月高价订阅，还限制单次只能导 500~1000 词，几万词筛选全靠手动拆表。
2. **百度站长平台批量加站太折磨**：手动填域名、滑旋转验证码、下载验证文件、点击验证、翻找准入 Token，几十上百个站纯靠手工直接劝退。
3. **Bing Webmaster 绑首站 & 提取 API Key 繁琐**：想调 Bing 官方 API 查搜索量或批量推送 URL，必须先绑定验证第一个站点再提 Key，换账号/换代理/防重定向极易踩坑。

**SERP Helper (`@serpHelper_bot`)** 将以上全部工作流封装为 7×24 在线的 Telegram 自动化机器人：**免安装、免配置环境、大文件直传、按量计费、失败自动全额退积分**。

---

## ✨ 核心功能矩阵

| 功能模块 | 核心能力 | 单次上限 | 交付产物 |
| :--- | :--- | :---: | :--- |
| 🔎 **百度月均搜索量** | PC + 移动月均搜索量、竞争度、指导价、预估展现/点击 | **100,000 词 / 单** | Excel 友好 UTF-8 BOM CSV |
| 🌱 **百度凤巢批量拓词** | 输入种子词自动拓展高相关长尾词并附带月搜索量 | **50 种子词 → 3,000 词** | CSV 表格 |
| 🌐 **Bing 搜索量查询** | 支持 `cn/zh-CN` 与 `us/en-US`，精准 + 宽泛展现量，可选相关词 | **20,000 词 / 单** | CSV 表格 |
| 💡 **百度 + Bing 下拉词** | 双引擎实时下拉联想词抓取 | **每日免费 20 次** | 即时文本结果 |
| 🐻 **百度站长批量绑站** | 自动过旋转验证码 + 批量导出验证文件 + 24h 内免费一键验证 + 提准入 Token；支持 `site_api` 全自动上传 | **500 站 / 批** | 验证汇总 CSV + 单站验证文件 |
| 🚀 **百度 API 推 URL & 续验** | 开放 API 自动按 2,000 条分片推送；支持已有站点批量续验与单提 Token | **50,000 URL / 次** | 推送回执 & Token |
| 🧩 **Bing 首站绑定 + 提 Key** | 独立住宅 IP + 隔离浏览器沙箱双并发，导 XML/Meta/CNAME，验证即自动提 API Key | **200 站 / 批** | 验证信息 & API Key CSV |
| 🔑 **批量提取 Bing API Key** | 对已验证 Bing 站长账号一键批量提取 API Key | **200 个 / 批** | API Key CSV |

> 🛒 **没有自带 Cookie 也能办！**
> 百度绑站、Bing 首站绑定+提 Key、获取 Bing API Key 三项业务均支持 **「🍪 自带 Cookie」** 与 **「🛒 无 Cookie · 平台供号/代购」** 双模式。不想自己注册养号或导 Cookie，只需发送域名或数量，平台有库存秒跑、无库存实时采购并全自动交付。

---

## ⚙️ 自动化工作流示意

```mermaid
flowchart LR
    U["用户发送域名 / 关键词文件 (.txt / .csv)"] --> B["@serpHelper_bot\n先冻结预估积分"]
    B -->|"关键词查量"| KW["分片查询 + 30天缓存加速\n实时进度条推送"]
    B -->|"自带Cookie绑站"| OWN["住宅IP + 临时隔离沙箱\n自动过码 / 加站 / 导验证文件"]
    B -->|"无Cookie平台供号"| MGD["优先号池秒绑\n无库存自动派单采购"]
    MGD --> OWN
    OWN --> V["用户部署验证文件\n24h内免费一键验证"]
    V --> OUT["返回 CSV 表格 + 准入Token / Bing API Key\n按实际成功数结算 · 失败秒退 · 销毁临时Cookie"]
    KW --> OUT
```

---

## 🏷️ 透明按量计费（1 元 = 100 积分）

不强制包月、不浪费额度，**所有业务先冻结后按实际成功条数/站数结算，失败自动全额退回积分**：

| 服务项目 | 自带 Cookie 价格 | 无 Cookie · 平台供号/代购 | 备注 |
| :--- | :---: | :---: | :--- |
| 🔎 百度月均搜索量 | **¥0.20 / 百词** | 无需 Cookie | 不足百词按百词计，支持 ≤10 万词 |
| 🌐 Bing 搜索量（含相关词） | **¥0.20 / 百词** | 无需 Cookie | 支持中/美地区，≤2 万词 |
| 🌱 百度凤巢拓词 | **¥0.30 / 次** | 无需 Cookie | 最多 50 种子词出 3,000 词 |
| 💡 百度 + Bing 下拉词 | **免费** | 无需 Cookie | 每日 20 次免费额度 |
| 🐻 绑定百度站长（过码+验证+Token） | **¥0.50 / 站** | **¥2.00 / 站** | 24h 内验证与提 Token 不另收费 |
| 🧩 绑首个 Bing 站 + 自动提 API Key | **¥0.50 / 站** | **¥5.00 / 站** | 24h 内验证与提 Key 不另收费 |
| 🔑 获取 Bing API Key | **¥0.50 / 个** | **¥5.00 / 个** | 批量导出 CSV |
| 🚀 百度推 URL (≤5万条) / 续验 / 取Token | **¥0.05 / 次** | — | 自动分片推送 |

### 💎 充值方式与大额加赠
- **USDT (TRC20) 链上自动到账**：最低 1U 起充，约 15 秒自动入账；
  - 单笔满 **20 USDT** 自动赠送 **+10%**
  - 单笔满 **50 USDT** 自动赠送 **+20%**
  - 单笔满 **100 USDT** 自动赠送 **+30%**
- **卡密兑换**：支持 `/redeem` 秒兑；大客户更高额度可直接在 Bot 内点击「💬 在线客服」联系定制。

---

## 📦 批量上传文件格式示例

仓库 [`examples/`](./examples/) 目录下提供了开箱即用的示例文件：

- **批量查搜索量**（[`examples/keywords_sample.csv`](./examples/keywords_sample.csv)）：每行一个关键词，支持 `.txt / .csv`（自动识别 UTF-8 / GBK 编码并去重）。
- **批量绑百度站长**（[`examples/baidu_domains_sample.txt`](./examples/baidu_domains_sample.txt)）：每行一个域名，最高 500 站/批。
- **批量绑 Bing 首站**（[`examples/bing_bind_batch_sample.txt`](./examples/bing_bind_batch_sample.txt)）：每行 `域名----微软Cookie----可选代理`（代理留空默认走内置住宅代理）。

---

## 🔒 隐私与安全承诺

1. **隔离沙箱执行**：每个 Bing RPA 任务均在独立临时浏览器上下文与独立粘性住宅 IP 中运行，杜绝串号与关联。
2. **用完即毁**：用户提交的自带 Cookie 全程 AES-256-GCM 加密暂存，验证完成或超过 24 小时后自动彻底销毁。
3. **匿名客服通道**：Bot 内置双向匿名客服，问题反馈与售后处理全程通过机器人中继。

---

## 🚀 1 分钟快速开始

1. 点击直达或 Telegram 搜索：**[@serpHelper_bot](https://t.me/serpHelper_bot)**
2. 点击 **Start** 自动领取新手体验积分
3. 点击底部常驻菜单 **「🔍 查搜索量 / 拓词」** 或 **「🔗 批量绑站 / 提Key」** 即可开始！

---

<div align="center">

⭐ 如果这个工具帮您省下了大量时间，欢迎给本仓库点个 **Star** 支持！

[立即打开 @serpHelper_bot](https://t.me/serpHelper_bot) · [English README](./README.en.md)

</div>
