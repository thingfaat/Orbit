# Orbit

Orbit面向银行应用系统负责人及研发团队，建设目标是打造以软件研发全生命周期、工作流、三级质量门禁、AI Code Review 和版本投产管理为核心的研发管理平台。

V0.2 主体建设范围、V0.3 核心业务规则及 DEC-001 至 DEC-018 已确认；V0.4 为详细业务需求草案，等待第四轮 11 项决策确认。详细功能和验收场景不因交接而自动成为已确认需求。

## 当前阶段

当前处于业务需求分析阶段。本次完成首次需求基线文档合并，尚未进入产品设计、技术选型、数据库设计或代码开发阶段。后续阶段目录仅为预留。

所有 AI 协作者须遵守 [AGENTS.md](AGENTS.md)。项目阶段和进度以 [项目状态](docs/99-management/PROJECT-STATUS.md) 为准。

## 文档目录

| 目录 | 用途 |
| --- | --- |
| `docs/00-source` | 原始需求及讨论记录 |
| `docs/01-project` | 项目背景、建设目标、系统边界 |
| `docs/02-requirements` | 总体及分专题业务需求 |
| `docs/03-business-rules` | 业务规则及业务决策 |
| `docs/04-traceability` | 需求台账及需求追踪矩阵 |
| `docs/05-acceptance` | 业务验收标准 |
| `docs/06-product` | 产品设计 |
| `docs/07-architecture` | 概要设计及系统架构 |
| `docs/08-detailed-design` | 详细设计 |
| `docs/09-development` | 研发实施 |
| `docs/10-testing` | 测试管理 |
| `docs/99-management` | 项目进度及变更管理 |

空目录中的 `.gitkeep` 仅用于让 Git 保留目录，不代表业务内容。

## 管理入口

- [项目状态](docs/99-management/PROJECT-STATUS.md)
- [待确认事项](docs/99-management/OPEN-ISSUES.md)
- [变更记录](docs/99-management/CHANGELOG.md)
- [业务决策记录](docs/03-business-rules/BDR.md)
- [需求追踪矩阵](docs/04-traceability/需求追踪矩阵.md)

## 文档维护原则

业务内容须明确标注为已确认需求、候选需求、待确认事项或示例内容。已确认内容应记录来源、确认人和确认日期，并建立到业务决策及验收标准的关联；未获确认的内容不得作为正式研发依据。已导入已确认范围和决策；尚未形成逐项评审完成的 SRS 与验收基线。

本次仅维护本地文档及 Git 仓库，等待用户审阅差异并确认后再提交，不推送远程仓库。未经授权，不得向外部仓库提交银行内部真实业务数据、客户信息、生产配置或敏感代码。

## 需求文档入口

- [来源说明](docs/00-source/来源说明.md)
- [项目背景与建设目标](docs/01-project/项目背景与建设目标.md)
- [系统边界与业务角色](docs/01-project/系统边界与业务角色.md)
- [总体业务需求-V0.2](docs/02-requirements/总体业务需求-V0.2.md)
- [01-工作流与质量门禁-V0.3](docs/02-requirements/01-工作流与质量门禁-V0.3.md)
- [02-需求全生命周期管理-V0.4](docs/02-requirements/02-需求全生命周期管理-V0.4.md)
- [功能需求台账](docs/04-traceability/功能需求台账.md)
- [业务验收标准](docs/05-acceptance/业务验收标准.md)
- [首次需求基线交接核对报告](docs/99-management/首次需求基线交接核对报告.md)

原始交接包为 [Orbit-handoff](docs/00-source/Orbit-handoff/README.md)，业务内容保留；当前进度以项目状态文档为准。
