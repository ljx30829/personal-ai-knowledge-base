---
updated: 2026-10-12
status: PASS_OFFLINE_ATLAS_READY
confidence: HIGH
sources:
  - docs/workflows/coverage-report.json
  - docs/workflows/diagrams/archify-overview.finalize.json
  - docs/workflows/diagrams/email-outreach.finalize.json
next_review: 2026-11-12
---

# 知识库离线工作流地图

## 目标

把知识库从文档目录提升为可离线浏览的工作系统：先选工作目的，再查看完整流程、底层判断逻辑、人工授权门、对应技能和仓库内完整原文。

## 当前结果

- `PASS_OFFLINE_ATLAS_READY`：入口为 `docs/workflows/index.html`。
- 13 类工作目的、每类 10 个阶段、1 张总览和 13 张独立 Archify 流程图。
- `docs/workflows/index.html` 默认直接内嵌 Archify 总览；进入任一工作目的会把主画布切换到对应交互流程图，文字字段和技能卡作为图下方的证据说明。
- 219 个技能来源实例、161 个不同名称；同名来源没有合并丢失。
- 搜索、来源筛选、重复来源筛选、技能详情、哈希链接、主题切换和本地原文链接可用。
- 真实浏览器已验证 390×844 和 1280×720 下图表非空、流程切换正确、无外层水平溢出且控制台零错误；全量测试与验证结果记录在 `TASK_STATE.md`。

## 真实性边界

- 所有技能卡目前为 `WATCH`，因为很多原文没有显式说明全部结构化字段。
- 分类用于导航。名称不能可靠判断的技能保留“分类待复核”，不能据此声称已经运行。
- 图是指导流程，不代表已经发送、发布、部署或执行外部动作。
- Git 仓库提供文档、源码、配置和离线页面；目标电脑仍需按技能原文验证依赖和环境。

## 恢复与重建

1. 从私有 Git 仓库克隆到短路径。
2. 直接打开 `docs/workflows/index.html`。
3. 需要重建目录时运行 `python scripts/build_workflow_atlas.py . --archify-candidates`。
4. 运行 `python scripts/validate_workflow_atlas.py .` 和 `python scripts/validate_vault.py .`。
5. Archify HTML 已生成，无需在目标电脑重新安装 Archify才能浏览。

## 证据入口

- 使用和限制：`docs/workflows/README.md`
- 覆盖报告：`docs/workflows/coverage-report.json`
- 图表浏览器凭证：`docs/workflows/diagrams/*.browser-check.json`
- 图表最终交付凭证：`docs/workflows/diagrams/*.finalize.json`
- 设计：`docs/superpowers/specs/2026-10-11-knowledge-vault-workflow-atlas-design.md`
- 实施计划：`docs/superpowers/plans/2026-10-12-knowledge-vault-workflow-atlas.md`


## 2026-12-26 数字商品下载权限验收

适用于本机 WooCommerce 试卖前验收。配置含义见 [WooCommerce 数字商品指南](https://woocommerce.com/document/digital-downloadable-product-handling/)。以下是本地实测步骤。用 PHP 与 SQLite 运行隔离站，后台管理员配置测试 PDF、下载次数和有效期，浏览器以买家身份下单。仅模拟付款，无真实扣款。未使用专用 Skill、模型或外部支付 API，生产费用另核。

1. 用独立测试订单验证付款前取消。买家不能获取文件。另一单模拟付款后逐次请求下载，核对文件可读、剩余次数逐次递减及超限拒绝。
2. 再用两笔订单分别测试付款后撤销权限和模拟到期。重新访问原链接，核对拒绝结果及后台权限记录。用 CLI 保存去标识化的状态和时间，不记录可转发链接。
3. 服务中断后先查订单与权限，再恢复本地服务，用新测试单重跑失败项。将正式收款、邮件送达与上线分别列为待验项。
