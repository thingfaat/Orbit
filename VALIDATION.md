# PD10 核验报告

## 实际核验
| 项目 | 结果 |
| --- | --- |
| GitHub main 读取文件SHA与本地SRS批准包逐个比较 | 31/31一致 |
| 原始详细需求索引、SRS05行及台账集合 | 804，唯一且集合一致（768 FR + 36 NFR） |
| 原始专项验收 | 416个唯一编号（380+36） |
| 既有SRS05验收关系 | 627项直接相关（部分）、100项仅间接、77项未匹配；不作升级 |
| 原E2E | 16 |
| 候选页面ID | 138个唯一标识 |
| 功能需求主页面候选 | 768条按名称及页面职责人工初判；具体操作授权和验收语义待复核 |
| 已保留原包文件（生成本报告前） | 101 |
| 正式验收 | 未执行 |
| 远端修改 | 无 |

| 追踪状态 | 条数 |
| --- | --- |
| 人工定位／公共复用候选 | 399 |
| 页面承接＋后续设计 | 55 |
| 人工定位／专项歧义待核验 | 21 |
| 人工定位／直接承接候选 | 293 |
| 后续设计及真实测试 | 36 |

## 核验限制
本轮不是全仓库树/commit固定快照，连接器实际读取31个文件并比对blob SHA，其他原文件来自批准ZIP。无法确认仓库其余文件或本地后续修改，推荐增量包。完整804行是索引及候选语义定位，不是逐条业务语义审查通过。名称及既有能力分类仅用于辅助预筛，768项功能需求主页面经过按名称和页面职责人工初判；具体操作、实际动态角色和验收充分性尚未独立逐项语义复核。部分专项歧义、后台设计及NFR后续测试保留。既有SRS05父需求/DEC/AC关系保持候选状态。原PD06/07精确页面编号和操作族原文未恢复，统一别名不冒充历史；PD01～26按确认摘要重建，非逐字记录。原型为本次轻量重建，不是历史原型完整复刻，无实际权限、持久化、完整专业编辑器；未做真实浏览器/用户/业务验收。正式制度、177项候选补充、44指标口径、性能环境及UX阈值继续开放。PD10交付属于可审阅整理版，不可作为架构准入或逐项闭环证明。

## GitHub SHA 核对清单
| 仓库路径 | 本轮远端blob SHA | 本地批准包 |
| --- | --- | --- |
| AGENTS.md | e02b6bb2cbb49f1d109e1b3f716540e0340c5361 | 一致 |
| README.md | 254797d9585cdf396314a541bde3b6c5f2d6df10 | 一致 |
| docs/02-requirements/SRS-V1.0/06-正式软件需求规格说明书-V1.0.md | 1451fce6ab1de71f005d95b7395dbf3c2d43c415 | 一致 |
| docs/02-requirements/SRS-V1.0/07-需求基线评审记录.md | 8da164c5f7cab1d09c8576286b2623d478f5bf2e | 一致 |
| docs/02-requirements/SRS-V1.0/06B-SRS细化规格及专项验收.md | e7264f279b47fcc6f7e1955340c8705eb30119ea | 一致 |
| docs/02-requirements/SRS-V1.0/06D-端到端验收候选规格.md | 3f75586016d9bda11ef061dc83b72c465b39fd4d | 一致 |
| docs/02-requirements/SRS-V1.0/SRS-05-逐项需求追踪矩阵.md | 55d1526f4362e7d644384d1e44e4013edd9bce48 | 一致 |
| docs/03-business-rules/BDR.md | d43f55fc9bf71c39b1a92deb96b8bc727326c4d5 | 一致 |
| docs/04-traceability/功能需求台账.md | ec966bc0dab27f63cb1cb2925faab5394033095a | 一致 |
| docs/04-traceability/非功能需求台账.md | 2adc4fad3af462d8e50773081eb94fd6dd3dbde6 | 一致 |
| docs/04-traceability/需求追踪矩阵.md | 2820e176e4f92892fcfba30581847550ab58b486 | 一致 |
| docs/05-acceptance/业务验收标准.md | 5543509e86c78329dfbcd17b02a75f69733de053 | 一致 |
| docs/05-acceptance/非功能验收标准.md | f3175ca43806247118ad978d5bfcb802a4f52463 | 一致 |
| docs/05-acceptance/跨专题端到端验收场景.md | 90c6eb91848cec872eb34a2eaf3e8e9603f547f8 | 一致 |
| docs/99-management/PROJECT-STATUS.md | 807e6fc16f3c9cd65e1b7870ca267a31c7ff6bb2 | 一致 |
| docs/99-management/OPEN-ISSUES.md | f6bbc1c7123a9ee00ea3a6bcbf2131cac8503c85 | 一致 |
| docs/99-management/CHANGELOG.md | cdc224098d945aca49196c82ff11c980980c91a7 | 一致 |
| docs/02-requirements/01-工作流与质量门禁-V0.3.md | 809d40e7707eedd35498185c92f5264f3092bdf2 | 一致 |
| docs/02-requirements/02-需求全生命周期管理-V0.4.md | d78e3e623aa8d035bc0dcffc6725d436e17f1cbc | 一致 |
| docs/02-requirements/03-任务及人力资源管理-V0.5.md | 3b12284d1394ca8bc3df32bf6b55ed25d0dc4c95 | 一致 |
| docs/02-requirements/04-AI代码审查-V0.6.md | e60e24fa5e445e51a69f58c6dd94c02d823209b1 | 一致 |
| docs/02-requirements/05-版本及投产管理-V0.7.md | b6289f21400fd6b167f2d2a71893a872ff1548d4 | 一致 |
| docs/02-requirements/06-生产问题与生产维护-V0.8.md | a1d698157912b3e3300cd6b96963c8b2d985cac6 | 一致 |
| docs/02-requirements/07-工作台与统计分析-V0.9.md | 84fb95d2d8ee6b92590fe874eca2724f65210b9e | 一致 |
| docs/02-requirements/08-公共能力及非功能需求-V0.10.md | d4f7112370e5c81b4ae1f5e6fc19ce41eac77206 | 一致 |
| docs/02-requirements/SRS-V1.0/04A-详细需求能力分类索引.md | 294388a51c26a1052c30e04a7c7a8adcef269436 | 一致 |
| docs/02-requirements/SRS-V1.0/06A-177项验收缺口处理台账.md | dd09bf35f1839455cee95565f1f3d1589932c515 | 一致 |
| docs/02-requirements/SRS-V1.0/06C-44项统计指标候选规格.md | 31994244985f4f08e99c713f9ffee58632fc0273 | 一致 |
| docs/02-requirements/SRS-V1.0/07A-SRS-Q-011易用性确认及验收.md | 1857884df75fedf8cdb8287a74c053db22012383 | 一致 |
| docs/03-business-rules/公共业务规则及一致性分析.md | 19f03b6fd2b53c27b58937f15195c1cc0d94c98e | 一致 |
| docs/03-business-rules/统计指标目录.md | 0d18e9472ce0dbb0c36c694e6075910040697972 | 一致 |
