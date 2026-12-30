---
updated: 2026-08-04
status: WATCH_LOCAL_ONLY
confidence: HIGH
sources:
  - C:\Users\26014\Documents\自媒体运营\TASK_STATE.md
next_review: 2026-08-11
---

# AI Global Trade OS

## 范围

面向外贸业务的多租户 Web/移动系统，包含行业研究、证据、线索审核、客户情报、社交情报、外联草稿、收入、分析、团队、计费、审计和受控 AI 员工。实际代码工作树位于 `E:\codex\worktrees\excluded product domain-trade-saas-stage0`，分支 `codex/stage0`。

## 已完成快照

- 截至 2026-07-22，已实现 Tenant/Organization 隔离、强制 RLS、RBAC、审计、领域事件、幂等和不可变历史。
- 已实现澳大利亚排除产品领域行业研究工作流、受控模型策略、四平台 Social Intelligence、证据约束的外联草稿、Revenue、响应式 Web 和 Expo 移动端。
- 已实现自助注册、14 天试用、数据导出/删除请求、生产前置检查和合规社交运营的本地运行面。
- 最新记录的验证为 Node 324/324、Python Worker 23/23、Social Operations Playwright 桌面/移动 2/2，以及类型检查、lint 和构建通过。

这些是 2026-07-22 的快照，不是 2026-08-04 重新运行的结果。

## 当前状态

- `WATCH_LOCAL_ONLY`：没有公共生产部署、正式域名/TLS、生产模型提供商、正式社交凭据、真实外联发送或商店上架。
- 当时的本地 API/Web/Metro 运行信息依赖本机持续开机，不能满足跨设备在线服务；不应视为现在仍在运行。
- 2026-08-04 检查到工作树存在大量未提交和未跟踪改动，属于该项目现有工作，必须保留并先理解后继续。

## 阻塞项

- 公共部署主机、域名/TLS、托管数据库/Redis/对象存储/密钥引用、监控、备份恢复演练和法律页面。
- 生产提供商凭据、公司自有社交账号与官方权限、真实 webhook 和对外发送证明。
- EAS/Apple/Google 用户自有账号、签名、物理设备测试、商店费用与审核资料。
- 新工作区单成员无法自我批准，需要第二审批人邀请/入驻流程。

## 授权边界

- 代码、测试、沙盒和本地环境可在项目规则内继续。
- 生产部署、购买、账号创建、真实社交连接、真实发送、商店提交和法律发布需要用户提供目标与授权。
- 草稿、审批和人工交接不能显示为 `sent` 或 `published`；只有提供商证明可升级状态。

## 恢复步骤

1. 进入 `E:\codex\worktrees\excluded product domain-trade-saas-stage0`，读取当地 `AGENTS.md`、计划、文档和 Git 状态。
2. 不清理或覆盖当前未提交改动；先按文件和最新任务状态确认所有权。
3. 不复用 2026-07-22 的运行进程结论，按当前资源重新执行聚焦测试和串行完整验证。
4. Docker 或移动工具链启动/安装前重新估算磁盘与内存，并取得所需确认。
5. 把新验证结论写回原 `TASK_STATE.md` 和本项目页。

## 证据路径

- `C:\Users\26014\Documents\自媒体运营\TASK_STATE.md`
- `E:\codex\worktrees\excluded product domain-trade-saas-stage0\docs`
- `E:\codex\worktrees\excluded product domain-trade-saas-stage0\output`


## 2026-12-30 采购公告与进口记录复核

目标是从公开资料筛出值得人工核验的企业。使用 factory-global-trade 组织任务，trade-public-procurement 和 trade-import-records 分查公告与历史进口，trade-evidence-review 复算。

1. 浏览器查 [TED](https://ted.europa.eu/) 原公告和 [加拿大进口商目录](https://ised-isde.canada.ca/site/canadian-importers-database/en)。输入产品同义词、分类、年份和地区，分别留存采购中、已授标、历史进口三类结果。模型提取标段文字，人工核对产品和截止日。宽分类命中办公家具时，检查具体标段，剔除只买座椅的办公桌候选。
2. 公开 API 分页保存查询条件与游标。CLI 按公告号和标段去重，比较总数与末页，再独立汇总月值核对年度值。断页时从最后完整页重放，保留原表与排除理由。复查重复页、空页、跨类误报后才替换筛选表。
3. 进口商名称只作线索，另核主体、本人需求、联系方式归属和送达记录。公开查询及离线回放已测，未购买商业库。MCP 和广告实盘未接入。店铺写入、内容发布、销售发送和预算调整分别核授权及费用，模拟结果不能触发操作。
