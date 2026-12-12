# StaffDeck 工作台部署指南

## 目标、能力与组件
用于数字员工工作台：Python后端负责任务和模型接入，Node前端提供操作界面；与跨对话知识中枢是两套组件。[官方项目](https://github.com/OpenBMB/StaffDeck)、[中文README](https://github.com/OpenBMB/StaffDeck/blob/main/README.zh.md)。源码服务、桌面安装包和模型任务分别验收。

## 准备、权限与顺序
1. 阅读当前README并记录版本；准备受支持Python/Node、git与真正可用的npm。Node存在不等于npm可用，Windows没有py启动器时使用已知Python可执行文件。
2. 克隆至独立目录，创建backend/.venv，按README装backend开发依赖；用npm --prefix frontend-enterprise ci遵循锁文件，勿擅换安装器。
3. 从示例创建backend/.env；由用户填写真实OpenAI兼容接口与Key，示例地址不是已接通模型，不公开配置或秘密。
4. 用官方PowerShell dev_up.ps1 --detach启动，检查日志、health与gallery；中文Windows读取清单报gbk时核编码并用PYTHONUTF8=1恢复。
5. 模型接入后再发最小任务，分别检查请求、响应、工具执行及产物；桌面版若另装需再核版本，不能从网页服务推定已装桌面包。

## 使用的技能与工具
本次已用git、Python3.12.14、Node24.22.1、npm、PowerShell官方启动脚本和HTTP路由检查；无专用Skill已读证据，不编造Skill来源。模型由用户配置，未调用生成模型。输入为仓库和依赖锁文件，输出为依赖环境、日志及可响应页面。

## 费用、验收和恢复
源码服务启动不证明模型免费；模型API、托管与工具服务分别按实际计划核价，本次未购买。历史health返回status ok、gallery HTTP200；模型对话与完整数字员工任务未验。重用前核服务进程与日志，保留原配置安全备份；失败先核编码、运行时、端口和依赖，不接管其他聊天服务。2026-11-12建立稳定入口，后续回写本页。


## 2026-12-04：老板驾驶舱研究与共用销售台分层

前日晚公开研究对比 CEO Dashboard、DataEase、Metabase、Tremor、Evidence 及制造业指标设计；这些是看板和数据呈现候选，没有部署或接入企业经营数据。目标从老板看板进一步明确为公司共用销售工作台，个人微信历史、企业微信会话存档、人工业务摘要三种来源权限和覆盖不同，不能把 BI 部署当聊天采集完成。

来源：[CEO Dashboard](https://github.com/SamSamala/CEO-Dashboard)、[DataEase](https://github.com/dataease/dataease)、[Metabase](https://github.com/metabase/metabase)、[Tremor](https://github.com/tremorlabs/tremor)、[Evidence](https://github.com/evidence-dev/evidence)。实际是公开文档研究和方案回复，无专用 Skill/新模型/安装/经营数据导入证据。输入用户目标，输出候选与实施边界；公司多销售账户、客户权限和数据存档授权均需另核，费用不能按开源标签推为免费部署。

个人微信离线试点、模拟验证与真实接入缺口统一见 [微信销售工作台](PROJECT_WECHAT_SALES_WORKBENCH.md)，不在此另建并行有效指南。恢复先从已获准样本做导入与归属验收，再讨论汇总看板；本轮只维护知识。


## 2026-12-04：晚间汇总新增方法

多端工作台将设计容量、模拟接入、真实业务导入分别记录。其他代理报告产出文件不等本机已验证运行；先取得获准业务明文样本，验证来源、方向、脱敏、重放去重和承诺约束，再推进多台电脑。工具层仅处理输入和查询，模型提炼输出保留人工待审。
