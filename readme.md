# Creght Skills

This repository provides Codex/agent skills for Creght. They help agents understand Creght project structure, CLI workflows, page development conventions, CMS/Form/Auth/Func backend/SEO features, and other platform capabilities.

## Skills

- **`creght`** — the base platform skill: deploying an existing local website (Vite, React, Next.js, HTML), CLI workflows, pages/components conventions, CMS, forms, Auth, Func backend, SEO, publishing.
- **`site-replica`** — replicate any existing website onto Creght ("复刻网站"): probes the source in a real browser, audits every animation and interaction, rebuilds it as an original React/Tailwind implementation with license-safe placeholder assets, then verifies desktop + mobile against the source in a loop until parity. Builds on top of `creght`.
- **`trade-site-build`** — plan, build, redesign and launch multilingual B2B export sites from catalogs or existing websites, including CMS, inquiry forms and redirects.
- **`trade-site-ops`** — diagnose organic traffic and inquiries using authorized reports, plan buyer-focused content, and track changes after launch.

### 外贸独立站示例

- 搭建或改版 · 「根据这份家具画册，规划面向中东批发商的英阿双语网站，先列资料缺口、产品分类和询盘流程。」
- 上线后运营 · 「用这份脱敏 GSC 报表找出曝光高但点击少的采购词，列出优先改的页面、依据和复查指标。」

两个 Skill 在本地配合 `creght` 使用。Creght AI 网页版由平台加载，用户可以直接描述任务。分析第三方数据需要已授权的数据源或用户提供的报表。

## What This Skill Does

- Guides agents through Creght CLI workflows for creating projects, pulling workspace files, pushing frontend and Func backend file changes, resolving merge conflicts, previewing, and publishing sites.
- Discovers project and site IDs from rendered Creght page URLs through `/.well-known/creght.json`.
- Enforces Creght page development conventions, such as `/pages` routes, the `/components` directory, native `<a>` navigation, and `getServerSideProps` for data loading.
- Helps write React + Tailwind v4 pages and components that follow Creght platform requirements.
- Provides implementation references for common platform capabilities such as CMS, form submissions, Auth, file-based Func backend code under `backend/func`, SEO metadata, sitemaps, and carousel components.
- Helps debug local-to-platform sync, preview, and publishing issues.

## Examples

```text
Add an About page to this Creght project, following the existing pages and components structure. {YOUR_CREGHT_PROJECT_EDIT_URL like https://creght.cn/editor/project/pveao61akhoy/site/pveao646es1u}
```

```text
Connect the homepage to Creght CMS data, using the schema and types that already exist in the project. {YOUR_CREGHT_PROJECT_EDIT_URL like https://creght.cn/editor/project/pveao61akhoy/site/pveao646es1u}
```

```text
Optimize the project's SEO configuration, including title, description, keywords, Open Graph, and related metadata. {YOUR_CREGHT_PROJECT_EDIT_URL like https://creght.cn/editor/project/pveao61akhoy/site/pveao646es1u}
```

```text
https://www.creght.cn/docs/ai/ai-edit-content-guide 新增一个文章，内容是关于 ai 积分的价格
```

```text
复刻 https://example-portfolio.framer.website/ 到 Creght，保留布局和所有动效，独立运行直到完成
```

## Deploy a local website with your AI agent

Already built a site locally with Claude Code, Codex, Cursor or DeepSeek Harness (dsh)? Paste this into your coding agent inside the project folder:

```text
Deploy this local website to Creght.
1. Install the Creght CLI (npm install -g creght-cli) and the Creght skill (npx skills add creght-dev/skills -g -y).
2. Run `creght login` and wait until I finish signing in in the browser.
3. Create a Creght project (`creght project create`) and port my existing pages, styles, imports and local assets to Creght's React + Tailwind format in a separate folder (upload local images with `creght upload`).
4. Push and send me the preview URL. After I confirm, publish (`creght publish`) and give me the live URL and the editor URL.
```

中文版：

```text
把这个本地网站部署到 Creght。
1. 安装 Creght CLI（npm install -g creght-cli）和 Creght Skill（npx skills add creght-dev/skills -g -y）。
2. 运行 creght login，等我在浏览器里登录。
3. 用 creght project create 建项目，在单独的文件夹里把现有页面、样式、依赖和本地图片改成 Creght 的 React + Tailwind 写法（本地图片用 creght upload 上传）。
4. 推到预览，把预览链接发给我；我确认后再 creght publish，把线上网址和编辑器地址发给我。
```

The free plan publishes to a `*.site.creght.cn` address; binding your own domain needs a paid plan. See [免费部署](https://www.creght.cn/free-deploy) for details.

## Installation

Install with `npx`:

```bash
npx skills add creght-dev/skills -g -y
```

Or use `bunx`:

```bash
bunx skills add creght-dev/skills -g -y
```

After installation, supported Codex/agent environments will automatically load the corresponding skill guidance when working with Creght projects.

### WorkBuddy

`npx skills add` has no WorkBuddy target. WorkBuddy loads user skills from `~/.workbuddy/skills/`, so copy all four skill folders there:

```bash
git clone --depth 1 https://github.com/creght-dev/skills /tmp/creght-skills
mkdir -p ~/.workbuddy/skills
cp -R /tmp/creght-skills/skills/* ~/.workbuddy/skills/
```

Or just tell WorkBuddy: "按 https://github.com/creght-dev/skills 的 readme 把 Creght Skill 装到 ~/.workbuddy/skills". To update, run the same commands again.

### DeepSeek Harness (dsh)

This repository is also a dsh bundle, so it installs into a dsh profile directly (requires `pnpm` on `PATH`):

```bash
npx @deepseek-ai/dsh plugin --profile web add github:creght-dev/skills
```

Pin a tag or commit with `github:creght-dev/skills#v1.0.0`. Remove it with `... plugin --profile web remove creght-skills`, update with `... plugin --profile web update creght-skills`.

## Update

Update to the latest version with `npx`:

```bash
npx skills update creght
```

Or use `bunx`:

```bash
bunx skills update creght
```

Re-running the add command above also works — it is idempotent and pulls the latest.
