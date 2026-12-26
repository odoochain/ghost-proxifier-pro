# CODEBUDDY.md

This file provides guidance to CodeBuddy Code when working with code in this repository.

## 仓库定位

这是 Ghost Proxifier Pro 的**官网静态站点 + 发布配套仓库**（GitHub Pages，`CNAME` 指向 `ghostproxifier.com`），不包含客户端源码（客户端为闭源 Windows 程序，另有 MIT 开源命令行版）。没有 `package.json`、构建流程、测试框架或 lint 配置；页面直接由 Pages 从仓库根目录发布。

## 常用命令

```bash
# 修改 icons/ 下的应用图标，或调整 tools/sync-readme-apps.mjs 中的 apps 列表后，同步生成卡片与两份 README 的应用列表
node tools/sync-readme-apps.mjs

# 将 docs-plugin-sdk.html 中的可复制示例与公共 SDK 仓库保持同步（SDK 默认路径为 ../ghost-plugin-sdk）
python3 tools/sync-plugin-examples.py
python3 tools/sync-plugin-examples.py --check   # 只校验，不写入；不一致时返回 1

# 校验脚本语法 / 静态检查
node --check tools/sync-readme-apps.mjs
python3 -m py_compile tools/sync-plugin-examples.py .github/scripts/telegram_notify.py
git diff --check
```

发布 Telegram 频道通知：`.github/workflows/telegram-notify.yml`（仅 `workflow_dispatch` 手动触发，依赖 `secrets.TELEGRAM_TOKEN`），执行 `python3 .github/scripts/telegram_notify.py`。脚本会拉取最新 GitHub Release、通过 GitHub Markdown API 转为 Telegram 支持的 HTML 子集，超过 4096 字符会直接报错。

本地预览直接对根目录起静态服务器即可（如 `python3 -m http.server 8000`）。

## 架构与文件组织

**主页（双语）**：`index.html`（en）与 `index_zh.html`（zh-CN）结构基本对称，共用 `index.css`、`site-navigation.css`、`plugin-showcase.css` 与 `script.js`（移动端汉堡菜单、滚动淡入、锚点平滑滚动）。两页都带 `canonical` / `hreflang` 交替链接，改文案或链接时需同步两页并更新 `sitemap.xml`。

**文档页**：`docs-quickstart.html`（zh-CN）与 `docs-quickstart-en.html`（en）共用 `docs-quickstart.css` 与左右分栏 TOC 布局；`docs-plugin-sdk.html` 为自包含单文件（样式内联、代码块带 `id="code_N"` 和 `copyCode()` 复制按钮）。`services.html` 是定制开发/技术顾问落地页，含独立的 PostHog 埋点（`surface = services_landing`）。

**客户端内嵌广告页**：`ad.html` 供客户端内嵌展示赞助商广告，带有基于 `localStorage` 的 PostHog 事件队列（`ph_event_queue`，失败重试、国内 IP 探测、跨本地午夜补报 pageview）。`ad-v1.1.3.html` ~ `ad-v1.2.2.html` 是按版本保留的历史快照，埋点里的 `version` 字段使用各自文件名；不要原地改写历史版本文件，改动应落在 `ad.html` 并按需新增版本快照。

**README 与应用卡片**：`README.md` / `README-EN.md` 的 `<!-- apps:start -->` … `<!-- apps:end -->` 区块由 `tools/sync-readme-apps.mjs` 生成。脚本以 `apps` 数组为唯一数据源，把 `icons/` 中的 PNG/SVG（含伪装成 `.png` 的 JPEG，通过 `0xff` 文件头识别）以 base64 内联进 `icons/apps/*.svg` 自包含卡片，再更新两份 README；因此 README 里的 `<img>` 不能直接引用同级图标文件。新增/改名应用时改脚本并重新运行，不要手改生成区块。

**图标资源**：`icons/apps/`（README 卡片 SVG）、`icons/plugins/`（插件中心图标）、`icons/` 顶层（应用与插件的原始图标）；`icons/NOTICE.txt` 与 `icons/plugins/NOTICE.txt` 记录来源声明。

**自动更新清单**：`update/personal.json` 与 `update/personal.json.sig` 由发版流水线生成并签名，同时作为 Release 资产发布（站点与 GitHub 兜底地址必须是同一份签名字节）。**绝不能手工编辑或做换行符转换**：签名覆盖文件原始字节，任何字节变化都会导致所有客户端拒收更新；`.gitattributes` 已对这两个文件设置 `-text`。校验方式见 `update/README.md`。

**技术排障记录**：`docs/skydive-uwp-alias-fix.md` 是面向 ChatGPT Skydive / App Execution Alias / `uiAccess` 钩子冲突的根因分析与修复建议，记录了闭源客户端的 RVA、钩子链与日志关键字，不参与站点导航，可作为排查类似问题的参考。

## 关键约束

- 站点是纯静态文件，无构建产物；修改 CSS/JS 时注意 `index.html` 与 `index_zh.html` 的 `?v=` 缓存戳约定。
- `docs-plugin-sdk.html` 中 `code_32`（`manifest.json`）和 `code_33`（`main.py`）来自 `ghost-plugin-sdk/examples/flow-guard/`，需用 `tools/sync-plugin-examples.py` 同步，且 `<code id="...">` 必须恰好各出现一次。
- 任何涉及 `update/` 签名字节的改动都必须先确认发版流程，而不是直接改文件。
