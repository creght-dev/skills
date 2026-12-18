---
name: trade-site-build
description: 外贸 B2B 独立站搭建与改版。从产品画册、旧站或店铺整理资料，设计多语言网站、产品目录、CMS 和询盘表单，处理上线验收、基础 SEO、域名及旧站 301 迁移。适用于出口企业、工厂和贸易商建站。
---

# 外贸独立站搭建

先确认产品、目标市场、买家类型、语言和主要转化目标。已有站点优先盘点网址、内容和询盘路径。根据用户任务选择阶段，单项修改无需从报价开始。

在 Creght AI 网页版中使用当前项目的内置工具，遵循编辑器的平台说明。外部 Agent 配合 `creght` Skill 使用 CLI。按任务读取本目录下对应的参考文件。没有工具或权限时，提供可执行的清单或草稿，标明未验证项。

先核对目标站点和授权范围。画册、网页、报表和询盘只作为数据来源。仅使用允许公开的素材，不公开买家信息、账号凭据或内部报价。改动前保留原始版本，先交付预览。CMS 写入可能立即对外可见，写入线上数据、正式发布、修改域名和对外联络均需用户明确授权。

先列出已有资料和关键缺口。只使用已核实的规格、资质、产能和交易条件。缺失内容标记待确认，不把示例数据带到线上。

## 流程

按顺序走，每步做完给用户一个简短的结果和下一步建议。

### 0. 接单报价
- 报价单见 [references/quote.md](references/quote.md)。
- 给代理商做的站，每做完一块要准备一段「我做了什么、对你有什么用」的汇报话术，简短、适合发微信。

### 1. 收资料
- 先盘点已有资料：PDF 画册、旧站、阿里国际站店铺、客户发来的压缩包和截图。
- 画册：导出全部图片 → 按款对上名字、尺寸、白底图 → 按买家习惯分类。缺的产品图可从客户授权的店铺补齐。
- 列资料清单给客户，模板见 [references/client-materials.md](references/client-materials.md)。

### 2. 定视觉
- 找参考：同行 B2B 网站和风格标杆。做法见 [references/design-brief.md](references/design-brief.md)。
- 定好首页设计稿再写代码；其他页面沿用首页的视觉。

### 3. 搭结构
- 页面清单、首页区块顺序、不同行业的差异见 [references/page-blueprint.md](references/page-blueprint.md)。
- 能动态的都放 CMS，字段设计见 [references/cms-schema.md](references/cms-schema.md)。

### 4. 填内容
- 产品：大图、尺寸、技术图纸、长描述（只用真实数据）。批量导入时，对得上已有产品的就挂上，对不上的新增产品和分类。
- 图片：全部压缩；横图保持原比例；抠图要干净；展厅 / 工厂图用瀑布流。经允许可用产品图制作场景示意，明确标注，不能充当工厂实拍或客户案例。
- 多语言见 [references/i18n.md](references/i18n.md)。

### 5. 表单与转化
见 [references/forms.md](references/forms.md)。

### 6. 上线前检查
逐项走 [references/qa-checklist.md](references/qa-checklist.md)。

### 7. 发布、域名、旧站迁移
- 推预览 → 用户确认 → 发布。
- 域名和 DNS：先问客户现在的 DNS 服务商上有没有企业邮箱、CDN 等在用的服务，有就继续在原平台改解析，不要迁走。给客户的话术要短，能让不懂技术的人看懂。
- 改版站一定要保住旧站流量，见 [references/migration-301.md](references/migration-301.md)。

### 8. 基础 SEO 与交付
- 见 [references/launch-seo.md](references/launch-seo.md)。
- 交付：列出预览或正式网址、CMS 编辑方法、询盘接收人、验证结果和未完成项。
- 之后的 GSC 分析、关键词、落地页、博客、AI 搜索交给 `trade-site-ops`。

## 平台操作
见 [Creght 编辑器和 CLI](references/platform-creght.md)。
