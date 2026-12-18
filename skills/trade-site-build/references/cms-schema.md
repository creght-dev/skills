# CMS 设计

## 原则
- 能动态的都放 CMS：产品、品类、案例、新闻 / 博客、解决方案、FAQ。目标是让客户以后能自己改数据。
- 改原有站点时**保持布局不变**，只把写死的数据迁进 CMS；不要改原有导航和页面结构，除非用户同意。
- 详情页统一用动态路由 `/<集合>/<slug>`，slug 用英文、不翻译。
- 改字段前备份集合定义和数据。
- 清理前检查集合引用和历史内容，先列出候选项供用户确认。

## 常用集合与字段

| 集合 | 关键字段 |
|---|---|
| products | name、slug、category（引用）、series、images、cover、size、material、specs、colors、description（长文案）、faq、seo_title、seo_description、sort |
| categories | name、slug、cover（**必须有图片字段**，首页分类图从这里读）、parent、sort |
| projects | title、slug、country、type、images、products（引用） |
| solutions | title、slug、cover、recommended_products（**引用 products，做成下拉选择**） |
| posts / blog | title、slug、cover、body、category、published_at、seo 字段 |

## 字段好不好录入
- 引用关系做成下拉选择，不要让客户手填型号。
- 字段排好顺序，加中文说明；长文本用 textarea；颜色、日期之类有专门类型就用专门类型（按平台实际支持能力选择）。
- 有原生多语言就不要单独加「语言」字段。
- 首页和详情页用同一张图，避免两处不一致。

## 健壮性
- 页面要兼容 CMS 返回空数据（`undefined.map`、`.body` 报错），编辑器里会直接报错。

## 平台细节
creght 代码站的字段扩展（x-cmsReference 引用、x-propertyOrder 排序、textarea、enumLabels）和取字段定义的方法，见 `platform-creght.md`。
