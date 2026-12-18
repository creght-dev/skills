# 上线时的基础 SEO

搭建阶段只把地基打好；后续的关键词、落地页、博客交给 `trade-site-ops`。

## 页面
- 每页 title / description 互不重复；产品页标题可以加材质或品类词（H1 不改）。
- 翻页标题和描述带页码；加 `og:url`、canonical。
- 图片设置 `sizes`、写 alt；产品短描述补上规格。
- 品类页可以放「选购指南 + FAQ」（只在第 1 页显示）。

## 结构化数据
- **Organization**：英文公司名（要和客户确认拼写，并且和同名公司区分开）、英文地址、foundingDate、numberOfEmployees、description、sameAs（阿里国际站、LinkedIn、Instagram、Facebook）。和同名公司容易混时，加 disambiguatingDescription，FAQ 里也加一问。
- **Product**（产品页）、**FAQPage**（FAQ 页和产品 FAQ）。
- 有多语言的话，按语言输出。

## 收录
- sitemap 包含所有页面和语言版本；新增页面要记得加。
- **Google Search Console**：验证站点、提交 sitemap，重点页面逐个「请求编入索引」（要给用户完整网址；可以用浏览器帮用户逐个提交）。
- 在已授权的 Bing Webmaster 站点核对 sitemap。
- `llms.txt`：放公司简介和关键页面链接。
- GA4：配好询盘相关事件。

## 交付后
- 新页面先观察 2–3 周，不要反复改标题。
- 移交数据来源、权限清单和复查计划，按最小权限协作。
