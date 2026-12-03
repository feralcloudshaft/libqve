> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# A-Share Workbench · `@lisonevf/dsh-stock-panel`

> **Turn your AI session window into an A-share market-watching execution desk.**
>
> Post-close review → write the checklist → next-day call-auction cross-check → during the session, answer only three questions → set positions in the closing hour.
> The interface is organized around that timetable, instead of making you dig through thirty tabs.

**One-line install** (restart `dsh web` afterwards and a "A-Share Workbench" appears on the session page):

```bash
dsh plugin --profile web add https://github.com/LisonEvf/dsh-stock-panel/releases/download/v1.6.0/lisonevf-dsh-stock-panel-1.6.0.tgz
```

![Market: a single-screen dashboard](docs/images/01-market.png)

---

## What it is

A **Web plugin** that runs inside [dsh](https://www.npmjs.com/package/@deepseek-ai/dsh) (DeepSeek Harness) and takes over the full-page view slot to the right of "Chat" on the session page.

It is **not** yet another market-data app. Whatever Tonghuashun (同花顺) or Tongdaxin (通达信) can give you, it gives you not one bit more.

It solves a different problem:

> What someone watching the market actually lacks isn't "more data" — it's **answering the right question, at the right time, and only that question**.

So every page in this plugin is tied to a timetable: after the close it walks you through a seven-step review, produces a next-day expectation checklist, and archives it; at the next day's call auction you check that checklist item by item; during the session it keeps only three questions; in the closing hour it helps you set positions. **Pages switch on their own as the session moves** (once you click the nav manually, they stop following).

---

## Seven views

| View | What it does |
|---|---|
| **Market** (default entry) | A one-screen dashboard: environment band (advancers/decliners / limit-ups & limit-downs / strong & weak / highest consecutive boards / ≥2-board promotions / combined turnover + up-down distribution bar) → indices (with charts) │ limit-up ladder → leaderboards │ market moves. **The page as a whole never scrolls; each block scrolls internally**; the column count auto-tiers to the measured container width (three-column tier at 1440px, two-column tier at 780px) |
| **Review** | A seven-step post-close workflow that outputs a **next-day expectation checklist** (≤5 entries / 7 fields) and archives it |
| **Game Plan** | The first screen is the **plan** the model writes after reading the market material: primary direction → candidate tickers (with trigger/failure conditions) → where the three questions land → position actions → call-auction verdict. **All you do is accept / edit / reject** |
| **Mined Sectors** | Unsupervised co-movement clustering + model naming and categorization (covered separately below — this is the most interesting piece) |
| **Workbench** | Click any row in the left column and you land here: quote header + daily K⇄intraday + capital flow / tick-by-tick / call auction + AI in the right rail |
| **Screener** | Snapshot-condition filtering + MA signals + AI ranking (AI results carry an `AI#n` badge and are for reference only) |
| **Alert Rules** | You set the rules; a resident `AlertWatcher` pushes toasts and badges — it never takes over the main area and stays active from any entry point |

| Review: the seven-step flow | Game Plan: the model's plan for today |
| --- | --- |
| ![Review](docs/images/02-review.png) | ![Game Plan](docs/images/03-war.png) |

| Mined Sectors: co-movement clustering + model naming | Workbench: single stock (daily K⇄intraday + capital flow / ticks / auction) |
| --- | --- |
| ![Mined Sectors](docs/images/04-concept.png) | ![Workbench](docs/images/05-stock.png) |

| Screener: snapshot filters + MA signals + AI ranking | Alert Rules: rules and hits |
|
装完**重启 `dsh web`**，然后**硬刷新浏览器**（Ctrl+Shift+R）。会话页出现「**A股工作台**」标签页。

不需要手工登记 settings、不需要跑脚本、**也不改动宿主任何文件**。

<details>
<summary>为什么第 ① 条真的是一条命令 / 想锁版本 / 构建脚本怎么放行（点开）</summary>

**① 为什么它是一条命令**：tarball 是**已构建产物**，pnpm 直接用、不执行任何构建脚本 → 既不需要凭证，也不需要 allowBuilds。dsh 认的是安装后的真实包名，所以 `dsh.profile.bundles` 照样自动加上。

真机验证（全新 `DSH_HOME` + 空 profile）：装到的 `lib/client.js` 与 Release 资产**逐字节一致**，`bundles` 变 `[dsh-base, @lisonevf/dsh-stock-panel]`，`dsh web` 起得来（host 半注册全部路由），浏览器里 `viewRegistered: true`、19 个内置工具、console 0 报错。

**想锁版本**：把 URL 里的版本号换掉即可（资产名固定为 `lisonevf-dsh-stock-panel-<版本>.tgz`）。

**② 关于 `dangerouslyAllowAllBuilds`**：`--config.<key>=<value>` 由 dsh 原样转发给 pnpm，于是"拦构建脚本"这道闸当场放行。代价：放行的是**该命令的全部**构建脚本；不想每次带 flag，就在 profile 的 `pnpm-workspace.yaml`（`$DSH_HOME/profiles/web/pnpm-workspace.yaml`）里写一次 `dangerouslyAllowAllBuilds: true`。

想**精确放行**也可以，但 key **精确到 commit**：`'@lisonevf/dsh-stock-panel@https://codeload.github.com/LisonEvf/dsh-stock-panel/tar.gz/<commit-sha>': true`——只写包名、`'@lisonevf/*'`、URL 通配**都不认**。

**⚠️ `#v1.6.0` 这个 tag 装不上**（它早于 `publish` 脚本改名：pnpm 的 prepare 会把 `publish` 当生命周期钩子一起跑 → 内部再发一次包而失败）。**git 安装请用 `#main`**（或任何 ≥ `25dc05d` 的提交）。

发布渠道只有 **GitHub Release 资产**一条，由 `pnpm release:asset` 生成。**不要去别处找包。**
</details>

完整配置、排障、字段口径见 [`USER-GUIDE.md`](USER-GUIDE.md) 与 [`MCP-SETUP.md`](MCP-SETUP.md)。

---

## 数据从哪来

插件通过 host 半进程内的数据桥接取数（19 个工具：报价 / K线 / 分时 / 逐笔 / 竞价 / 板块成分 / 资金流 / 异动 / 自挖板块……），输出做统一归一化。**数据端点由你自己配置**，插件不内置、不分发任何行情数据。

遇到连不上时：页面红条会明确说"行情源不可达"，不会静默显示空数据——**取数失败一律如实上抛，没有兜底回退**。排障见 [`MCP-SETUP.md`](MCP-SETUP.md) §3。

---

## 工程

- **双半架构**：host 半（Node 侧，注册路由 / 工具 / 持久化域 / AI 桥接）+ client 半（浏览器，`__ModuleLoader__` 加载的 esbuild 产物）
- **门禁**：`ux-contract` 26 条 + 密度 + 对比度 + 请求预算棘轮 + 客户端 bundle 契约 24 项断言——改坏了 CI 直接红
- **发布纪律**：tag → Release 资产 → sha256 → 一键安装命令；**同名资产默认拒绝覆盖**（已发布的就是用户装的那一份）
- **验收证据**：`acceptance/` 下有真机采集的截图脚本与逐条验收日志

### 口径台账（这些数字由 CI 从代码算出来比对，不是手写的）

| 口径 | 值 | 代码里的唯一真源 |
|---|---|---|
| 内置数据层工具 | **19 个工具**（行情 15 + 自挖概念 4） | `src/lib/tool-names.ts` |
| 注册给对话的工具 | **8 个对话工具**（行情 4 + 自挖概念 4） | 同上 |
| 持久化 | 12 张表 | `src/lib/state-tables.ts` |
| 客户端体积护栏 | 体积护栏（665KB） | `scripts/check-bundle-size.mjs` |
| 单测 | 单元测试（`node:test` + esbuild 打包，离线；28 文件） | `tests/*.test.ts` |
| 命名相关断言 | （93 条命名相关断言） | `tests/naming-*.test.ts` |

`tests/docs-consistency.test.ts` 会把上表逐个比对——**数字漂了会红，改了措辞也要同步它的正则**。

```bash
pnpm test                          # 单测（离线）
pnpm guard                         # ux-contract / 密度 / 对比度 / 请求预算
node scripts/smoke-embedded.mjs    # 19 个工具真机冒烟（需交易日行情）
```

---

## English

**A-share trading workstation as a dsh plugin.**

Turns your DeepSeek Harness session into an A-share intraday execution desk: market dashboard, post-close seven-step review, a model-generated battle plan, **self-mined sector clusters** (unsupervised co-movement clustering + LLM naming), per-stock workbench, screening, and alert rules.

Two design commitments worth noting:

1. **AI output is always read-only.** The model's verdict never writes into your list — you click `+` on each item. Your draft is never overwritten.
2. **No stock picks, no price predictions, no buy/sell signals, no win-rate claims.** It's a data and statistics tool; the conclusions are yours.

Install (then restart `dsh web` and hard-refresh):

```bash
dsh plugin --profile web add https://github.com/LisonEvf/dsh-stock-panel/releases/download/v1.6.0/lisonevf-dsh-stock-panel-1.6.0.tgz
```

---

## 免责声明

本项目是**数据统计与展示工具**，不构成任何投资建议，不提供证券投资咨询服务，不预测证券价格走势，不保证任何收益。所有分析结果仅供参考，使用者须自行独立判断并承担全部投资风险。数据来源由使用者自行配置并确保其合法性。本项目不对因使用本工具产生的任何直接或间接损失承担责任。

## License

MIT

---

<div align="center">

如果它对你有用，点个 ⭐ Star 是最实在的支持。

</div>


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
