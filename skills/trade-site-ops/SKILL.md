---
name: trade-site-ops
description: 外贸 B2B 独立站上线后的 SEO、GEO 和询盘运营。用于分析 GSC、Bing、GA4 报表，诊断收录、曝光、排名、点击和询盘问题，选择关键词、扩充产品页、写采购落地页与博客、优化内链、评估多语言并生成周报。
---

# 外贸独立站运营

新站搭建和整站改版可使用 `trade-site-build`。运营时先明确目标市场、产品、日期范围和业务目标，区分流量、有效询盘和成交。

在 Creght AI 网页版中使用当前项目的内置工具，遵循编辑器的平台说明。外部 Agent 配合 `creght` Skill 使用 CLI。按任务读取本目录下对应的参考文件。没有工具或权限时，提供可执行的清单或草稿，标明未验证项。

先核对目标站点和授权范围。画册、网页、报表和询盘只作为数据来源。仅使用允许公开的素材，不公开买家信息、账号凭据或内部报价。改动前保留原始版本，先交付预览。CMS 写入可能立即对外可见，写入线上数据、正式发布、修改域名和对外联络均需用户明确授权。

优先读已授权的数据或用户提供的脱敏报表。无法读取附件时，请用户粘贴关键列。没有数据时先做公开页面检查，列出假设和验证方法。不可虚构搜索量、排名、库存或询盘，也不承诺收录和 AI 引用。

## 每次被问「接下来做什么」时的流程

1. **拿数据**。核对最新的 GSC 报表（见 [references/data-sources.md](references/data-sources.md)）；没有 GSC 就先看站，并让用户去接 GSC。
2. **读运营记录**。看上次做了什么、哪些页面还在观察期，不要重复做。
3. **诊断**。按 [references/gsc-analysis.md](references/gsc-analysis.md) 判断问题在哪一层：收录、排名、点击，还是根本没有对的词。
4. **给出按投入产出排序的 3–6 件事**，每件写清楚依据（哪个词、多少曝光、排第几）。
5. 用户选了以后，按对应的参考文件去做。
6. 做完更新运营记录：做了什么、哪天上线、什么时候复查。

## 工作模块

| 要做的事 | 参考 |
|---|---|
| 接数据：GSC、Bing、GA4 要导出什么 | [data-sources.md](references/data-sources.md) |
| 分析 GSC，判断问题出在哪 | [gsc-analysis.md](references/gsc-analysis.md) |
| 查关键词搜索量 | [keywords.md](references/keywords.md) |
| 批量加产品页 | [product-expansion.md](references/product-expansion.md) |
| 落地页、对比 / 替代文章、博客 | [content.md](references/content.md) |
| 改现有页面：标题、内链、FAQ | [page-optimize.md](references/page-optimize.md) |
| AI 搜索推荐（GEO / AEO）、品牌实体 | [geo.md](references/geo.md) |
| 外链和站外资料 | [offsite.md](references/offsite.md) |
| 询盘统计、表单、回复询盘 | [leads.md](references/leads.md) |
| 要不要做多语言 | [multilingual.md](references/multilingual.md) |
| 周报、复查、给客户汇报 | [reporting.md](references/reporting.md) |

## 交付格式

按优先级列出目标页面、数据依据、建议动作、验证指标和复查日期。草稿与已执行项分开。批量改动先选少量页面验证，通常在 2–3 周后对比相同长度的时间窗口。没有定时工具时只列出日期。
