# Orbit · 详细设计候选数据表目录

> V1.0｜168张唯一候选业务表；DD-02 90张、DD-03 78张。设计决策已确认，表结构、字段类型、完整约束及索引尚待DD-08统一收敛。第三方框架内部表不计入。

| 专题 | 模块 | Schema | 表数 |
| --- | --- | --- | --- |
| DD-02 | MOD-12 | organization | 21 |
| DD-02 | MOD-13 | access | 17 |
| DD-02 | MOD-14 | configuration | 22 |
| DD-02 | MOD-15 | content | 12 |
| DD-02 | MOD-17 | execution | 10 |
| DD-02 | MOD-19 | audit | 8 |
| DD-03 | MOD-07 | workflow | 20 |
| DD-03 | MOD-08 | quality | 24 |
| DD-03 | MOD-09 | baseline | 11 |
| DD-03 | MOD-10 | risk | 9 |
| DD-03 | MOD-11 | collaboration | 14 |

## 完整表目录

| 专题 | 模块 | Schema | 原表名 | 原主要字段/职责 | 状态 | 原文定位 |
| --- | --- | --- | --- | --- | --- | --- |
| DD-02 | MOD-12 | organization | `organization` | id、code、name、parent_id、status | 候选 | DD-02:L116 |
| DD-02 | MOD-12 | organization | `team` | id、code、name、status | 候选 | DD-02:L117 |
| DD-02 | MOD-12 | organization | `organization_team` | organization_id、team_id、有效期 | 候选 | DD-02:L118 |
| DD-02 | MOD-12 | organization | `application_system` | id、system_code、name、description、lifecycle_status | 候选 | DD-02:L119 |
| DD-02 | MOD-12 | organization | `organization_system` | organization_id、system_id、relation_type、有效期 | 候选 | DD-02:L120 |
| DD-02 | MOD-12 | organization | `team_system` | team_id、system_id、relation_type、有效期 | 候选 | DD-02:L121 |
| DD-02 | MOD-12 | organization | `system_domain` | system_id、code、name、parent_id | 候选 | DD-02:L122 |
| DD-02 | MOD-12 | organization | `system_component` | system_id、domain_id、code、name、component_type | 候选 | DD-02:L123 |
| DD-02 | MOD-12 | organization | `system_environment` | system_id、code、name、environment_type | 候选 | DD-02:L124 |
| DD-02 | MOD-12 | organization | `system_dependency` | system_id、依赖目标、dependency_type、有效期 | 候选 | DD-02:L125 |
| DD-02 | MOD-12 | organization | `project_group` | id、code、name、status | 候选 | DD-02:L126 |
| DD-02 | MOD-12 | organization | `project_group_system` | project_group_id、system_id | 候选 | DD-02:L127 |
| DD-02 | MOD-12 | organization | `person` | id、person_code、name、person_type、employment_status | 候选 | DD-02:L128 |
| DD-02 | MOD-12 | organization | `account` | id、person_id、login_name、account_status | 候选 | DD-02:L129 |
| DD-02 | MOD-12 | organization | `identity_binding` | account_id、provider_code、external_subject | 候选 | DD-02:L130 |
| DD-02 | MOD-12 | organization | `organization_membership` | person_id、organization_id、有效期 | 候选 | DD-02:L131 |
| DD-02 | MOD-12 | organization | `team_membership` | person_id、team_id、有效期 | 候选 | DD-02:L132 |
| DD-02 | MOD-12 | organization | `system_appointment` | person_id、system_id、role_code、duty_type、有效期 | 候选 | DD-02:L133 |
| DD-02 | MOD-12 | organization | `service_identity` | id、service_code、purpose、status、credential_ref | 候选 | DD-02:L134 |
| DD-02 | MOD-12 | organization | `handover_case` | person_id、handover_type、status、effective_at | 候选 | DD-02:L135 |
| DD-02 | MOD-12 | organization | `handover_item` | case_id、source_module、source_object_id、original_person_id、target_person_id、status | 候选 | DD-02:L136 |
| DD-02 | MOD-13 | access | `role` | role_code、name、role_type、status | 候选 | DD-02:L323 |
| DD-02 | MOD-13 | access | `permission` | permission_code、resource_type、action_code | 候选 | DD-02:L324 |
| DD-02 | MOD-13 | access | `role_permission` | role_id、permission_id、condition_ref | 候选 | DD-02:L325 |
| DD-02 | MOD-13 | access | `role_assignment` | subject_type、subject_id、role_id、scope_id、有效期 | 候选 | DD-02:L326 |
| DD-02 | MOD-13 | access | `data_scope` | scope_type、scope_code、status | 候选 | DD-02:L327 |
| DD-02 | MOD-13 | access | `data_scope_member` | scope_id、target_type、target_id | 候选 | DD-02:L328 |
| DD-02 | MOD-13 | access | `object_grant` | 主体、对象、动作、范围及有效期 | 候选 | DD-02:L329 |
| DD-02 | MOD-13 | access | `condition_policy` | 受控条件类型、条件配置、版本 | 候选 | DD-02:L330 |
| DD-02 | MOD-13 | access | `deny_policy` | 强制禁止规则及适用范围 | 候选 | DD-02:L331 |
| DD-02 | MOD-13 | access | `sod_policy` | 职责分离规则及适用版本 | 候选 | DD-02:L332 |
| DD-02 | MOD-13 | access | `role_conflict` | 互斥角色组合 | 候选 | DD-02:L333 |
| DD-02 | MOD-13 | access | `temporary_grant` | 临时授权对象、动作、范围、期限及依据 | 候选 | DD-02:L334 |
| DD-02 | MOD-13 | access | `delegation` | 原责任人、代理人、对象范围、动作及有效期 | 候选 | DD-02:L335 |
| DD-02 | MOD-13 | access | `authorization_change` | 权限变更申请、审核、实际生效及撤销 | 候选 | DD-02:L336 |
| DD-02 | MOD-13 | access | `authorization_guard` | 当前授权版本及并发保护对象 | 候选 | DD-02:L337 |
| DD-02 | MOD-13 | access | `session_registry` | 会话引用、账号、授权版本、有效性 | 候选 | DD-02:L338 |
| DD-02 | MOD-13 | access | `resource_policy` | 字段、附件、导出及用途级专项访问规则 | 候选 | DD-02:L339 |
| DD-02 | MOD-14 | configuration | `dictionary` | 字典目录及稳定代码 | 候选 | DD-02:L561 |
| DD-02 | MOD-14 | configuration | `dictionary_item` | 字典项稳定身份 | 候选 | DD-02:L562 |
| DD-02 | MOD-14 | configuration | `dictionary_item_version` | 字典值语义及历史版本 | 候选 | DD-02:L563 |
| DD-02 | MOD-14 | configuration | `dictionary_usage` | 字典引用及使用追踪 | 候选 | DD-02:L564 |
| DD-02 | MOD-14 | configuration | `metadata_definition` | 业务元数据稳定标识 | 候选 | DD-02:L565 |
| DD-02 | MOD-14 | configuration | `metadata_version` | 类型、格式、单位、值域、来源及敏感级别 | 候选 | DD-02:L566 |
| DD-02 | MOD-14 | configuration | `metadata_standard_mapping` | 外部数据标准及编码映射 | 候选 | DD-02:L567 |
| DD-02 | MOD-14 | configuration | `metadata_usage` | 需求、字段及质量规则引用 | 候选 | DD-02:L568 |
| DD-02 | MOD-14 | configuration | `config_definition` | 配置定义、类型、风险及允许覆盖策略 | 候选 | DD-02:L569 |
| DD-02 | MOD-14 | configuration | `config_version` | 配置值、范围、状态及正式版本 | 候选 | DD-02:L570 |
| DD-02 | MOD-14 | configuration | `config_preference` | 合法个人偏好 | 候选 | DD-02:L571 |
| DD-02 | MOD-14 | configuration | `template_catalog` | 专项模板目录及所有者 | 候选 | DD-02:L572 |
| DD-02 | MOD-14 | configuration | `template_version` | 公共版本生命周期及专项版本引用 | 候选 | DD-02:L573 |
| DD-02 | MOD-14 | configuration | `template_dependency` | 模板继承、依赖及组合关系 | 候选 | DD-02:L574 |
| DD-02 | MOD-14 | configuration | `configuration_validation` | 版本验证记录 | 候选 | DD-02:L575 |
| DD-02 | MOD-14 | configuration | `configuration_publication` | 实际发布、生效范围及依据 | 候选 | DD-02:L576 |
| DD-02 | MOD-14 | configuration | `configuration_migration` | 受控在途迁移申请及结果 | 候选 | DD-02:L577 |
| DD-02 | MOD-14 | configuration | `calendar` | 工作日历定义 | 候选 | DD-02:L578 |
| DD-02 | MOD-14 | configuration | `calendar_version` | 已发布日历版本 | 候选 | DD-02:L579 |
| DD-02 | MOD-14 | configuration | `calendar_day` | 日期、工作日属性及工作时间 | 候选 | DD-02:L580 |
| DD-02 | MOD-14 | configuration | `calendar_binding` | 研发、容量、投产、生产计时的适用关系 | 候选 | DD-02:L581 |
| DD-02 | MOD-14 | configuration | `effort_unit_version` | 工作量单位及换算规则版本 | 候选 | DD-02:L582 |
| DD-02 | MOD-15 | content | `stored_object` | storage_provider、object_key、hash、size、实际存储状态 | 候选 | DD-02:L754 |
| DD-02 | MOD-15 | content | `document` | document_code、title、category、owner、生命周期 | 候选 | DD-02:L755 |
| DD-02 | MOD-15 | content | `document_version` | document_id、version_no、stored_object_id、hash、版本状态 | 候选 | DD-02:L756 |
| DD-02 | MOD-15 | content | `document_reference` | version_id、source_module、object_type、object_id、object_version、purpose | 候选 | DD-02:L757 |
| DD-02 | MOD-15 | content | `upload_session` | 上传主体、目标用途、暂存身份、完整性状态 | 候选 | DD-02:L758 |
| DD-02 | MOD-15 | content | `document_access_grant` | 专项文档访问范围及授权依据 | 候选 | DD-02:L759 |
| DD-02 | MOD-15 | content | `document_parse_result` | version_id、解析类型、结果引用及状态 | 候选 | DD-02:L760 |
| DD-02 | MOD-15 | content | `knowledge_entry` | 知识身份、类别、适用范围 | 候选 | DD-02:L761 |
| DD-02 | MOD-15 | content | `knowledge_version` | 文档版本、正式状态、适用及审核依据 | 候选 | DD-02:L762 |
| DD-02 | MOD-15 | content | `retention_policy` | 适用资料分类、候选保留及清理策略 | 候选 | DD-02:L763 |
| DD-02 | MOD-15 | content | `content_cleanup_request` | 授权清理申请、影响核验、结果 | 候选 | DD-02:L764 |
| DD-02 | MOD-15 | content | `content_integrity_check` | 实际校验结果、缺失及损坏情况 | 候选 | DD-02:L765 |
| DD-02 | MOD-17 | execution | `job_definition` | 受控任务类型及处理器定义 | 候选 | DD-02:L880 |
| DD-02 | MOD-17 | execution | `job_schedule` | 调度配置及生效版本 | 候选 | DD-02:L881 |
| DD-02 | MOD-17 | execution | `job` | 逻辑任务身份、来源、状态、优先级 | 候选 | DD-02:L882 |
| DD-02 | MOD-17 | execution | `job_item` | 任务独立处理分项 | 候选 | DD-02:L883 |
| DD-02 | MOD-17 | execution | `job_attempt` | 实际执行尝试及执行者 | 候选 | DD-02:L884 |
| DD-02 | MOD-17 | execution | `job_effect` | 已确认的本地或外部执行效果 | 候选 | DD-02:L885 |
| DD-02 | MOD-17 | execution | `job_reconciliation` | 未知结果及恢复对账 | 候选 | DD-02:L886 |
| DD-02 | MOD-17 | execution | `resource_policy` | 资源池、并发限制及配额策略 | 候选 | DD-02:L887 |
| DD-02 | MOD-17 | execution | `command_receipt` | 通用命令幂等登记机制 | 候选 | DD-02:L888 |
| DD-02 | MOD-17 | execution | `event_consumption` | 必要消费者效果幂等记录 | 候选 | DD-02:L889 |
| DD-02 | MOD-19 | audit | `audit_event` | 统一审计身份、主体、对象、动作、时间及结果 | 候选 | DD-02:L1057 |
| DD-02 | MOD-19 | audit | `business_audit_detail` | 业务变更、原值、新值、版本及正式依据 | 候选 | DD-02:L1058 |
| DD-02 | MOD-19 | audit | `security_audit_detail` | 认证、授权判定、拒绝及策略版本 | 候选 | DD-02:L1059 |
| DD-02 | MOD-19 | audit | `data_access_audit_detail` | 数据范围、访问用途、字段及实际结果 | 候选 | DD-02:L1060 |
| DD-02 | MOD-19 | audit | `ai_audit_detail` | 模型身份、调用用途、上下文引用及结果依据 | 候选 | DD-02:L1061 |
| DD-02 | MOD-19 | audit | `audit_evidence_ref` | 关联合法证据及版本 | 候选 | DD-02:L1062 |
| DD-02 | MOD-19 | audit | `audit_correction` | 授权追加更正记录 | 候选 | DD-02:L1063 |
| DD-02 | MOD-19 | audit | `audit_archive_batch` | 审计归档及完整性核验 | 候选 | DD-02:L1064 |
| DD-03 | MOD-07 | workflow | `workflow_definition` | 流程模板身份 | 候选 | DD-03:L213 |
| DD-03 | MOD-07 | workflow | `workflow_version` | 正式流程模型、版本及部署引用 | 候选 | DD-03:L214 |
| DD-03 | MOD-07 | workflow | `stage_definition` | 流程阶段配置 | 候选 | DD-03:L215 |
| DD-03 | MOD-07 | workflow | `node_definition` | 节点及控制机制绑定 | 候选 | DD-03:L216 |
| DD-03 | MOD-07 | workflow | `transition_definition` | 连线、条件及分支 | 候选 | DD-03:L217 |
| DD-03 | MOD-07 | workflow | `workflow_instance` | Orbit流程运行实例 | 候选 | DD-03:L218 |
| DD-03 | MOD-07 | workflow | `stage_instance` | 实际阶段履历 | 候选 | DD-03:L219 |
| DD-03 | MOD-07 | workflow | `activity_instance` | 实际活动及执行状态 | 候选 | DD-03:L220 |
| DD-03 | MOD-07 | workflow | `workflow_transition_log` | 实际流程流转历史 | 候选 | DD-03:L221 |
| DD-03 | MOD-07 | workflow | `approval_policy` | 审批策略稳定身份 | 候选 | DD-03:L222 |
| DD-03 | MOD-07 | workflow | `approval_policy_version` | 审批规则版本 | 候选 | DD-03:L223 |
| DD-03 | MOD-07 | workflow | `approval_group_definition` | 普通组及必要组定义 | 候选 | DD-03:L224 |
| DD-03 | MOD-07 | workflow | `approval_instance` | 实际审批实例 | 候选 | DD-03:L225 |
| DD-03 | MOD-07 | workflow | `approval_group_instance` | 实际审批组及完成条件 | 候选 | DD-03:L226 |
| DD-03 | MOD-07 | workflow | `approval_assignment` | 实际人员办理任务 | 候选 | DD-03:L227 |
| DD-03 | MOD-07 | workflow | `approval_decision` | 不可覆盖的实际审批决定 | 候选 | DD-03:L228 |
| DD-03 | MOD-07 | workflow | `approval_basis_ref` | 审批材料、范围、基线及门禁依据 | 候选 | DD-03:L229 |
| DD-03 | MOD-07 | workflow | `approval_operation_log` | 转办、代理、加签、撤回及退回历史 | 候选 | DD-03:L230 |
| DD-03 | MOD-07 | workflow | `workflow_migration` | 授权实例迁移 | 候选 | DD-03:L231 |
| DD-03 | MOD-07 | workflow | `workflow_exception` | 流程执行异常及恢复记录 | 候选 | DD-03:L232 |
| DD-03 | MOD-08 | quality | `checklist_template` | 检查模板稳定身份 | 候选 | DD-03:L710 |
| DD-03 | MOD-08 | quality | `checklist_template_version` | 专项检查模板版本 | 候选 | DD-03:L711 |
| DD-03 | MOD-08 | quality | `check_item_definition` | 检查项及实际规则 | 候选 | DD-03:L712 |
| DD-03 | MOD-08 | quality | `checklist_binding` | 业务对象、阶段及模板适用关系 | 候选 | DD-03:L713 |
| DD-03 | MOD-08 | quality | `checklist_instance` | 实际检查对象及版本 | 候选 | DD-03:L714 |
| DD-03 | MOD-08 | quality | `check_item_instance` | 当前适用检查项 | 候选 | DD-03:L715 |
| DD-03 | MOD-08 | quality | `check_assignment` | 检查责任人及责任组 | 候选 | DD-03:L716 |
| DD-03 | MOD-08 | quality | `check_result` | 实际检查结论 | 候选 | DD-03:L717 |
| DD-03 | MOD-08 | quality | `check_evidence_ref` | 固定证据版本引用 | 候选 | DD-03:L718 |
| DD-03 | MOD-08 | quality | `check_review` | 独立复核结果 | 候选 | DD-03:L719 |
| DD-03 | MOD-08 | quality | `check_remediation_ref` | 整改事项及任务引用 | 候选 | DD-03:L720 |
| DD-03 | MOD-08 | quality | `gate_definition` | 门禁稳定身份 | 候选 | DD-03:L726 |
| DD-03 | MOD-08 | quality | `gate_version` | 门禁规则版本 | 候选 | DD-03:L727 |
| DD-03 | MOD-08 | quality | `gate_condition` | 条件定义及规则树结构 | 候选 | DD-03:L728 |
| DD-03 | MOD-08 | quality | `gate_binding` | 对象、阶段及准入准出适用关系 | 候选 | DD-03:L729 |
| DD-03 | MOD-08 | quality | `gate_evaluation` | 一次实际门禁评估 | 候选 | DD-03:L730 |
| DD-03 | MOD-08 | quality | `gate_condition_result` | 单个条件实际判定 | 候选 | DD-03:L731 |
| DD-03 | MOD-08 | quality | `gate_basis_ref` | 当前基线及证据关联 | 候选 | DD-03:L732 |
| DD-03 | MOD-08 | quality | `quality_exception` | 质量异常及处置状态 | 候选 | DD-03:L733 |
| DD-03 | MOD-08 | quality | `waiver_request` | 豁免或风险接受申请 | 候选 | DD-03:L734 |
| DD-03 | MOD-08 | quality | `waiver_scope` | 具体适用对象及检查条件 | 候选 | DD-03:L735 |
| DD-03 | MOD-08 | quality | `waiver_obligation` | 补偿措施及后续整改 | 候选 | DD-03:L736 |
| DD-03 | MOD-08 | quality | `waiver_authorization` | 正式批准、有效期限及撤销记录 | 候选 | DD-03:L737 |
| DD-03 | MOD-08 | quality | `alternative_review` | 合法人工替代审查及后续补审依据 | 候选 | DD-03:L738 |
| DD-03 | MOD-09 | baseline | `baseline` | 公共基线稳定身份 | 候选 | DD-03:L1021 |
| DD-03 | MOD-09 | baseline | `baseline_version` | 具体业务基线版本 | 候选 | DD-03:L1022 |
| DD-03 | MOD-09 | baseline | `baseline_component` | 基线组成内容及实际版本 | 候选 | DD-03:L1023 |
| DD-03 | MOD-09 | baseline | `baseline_reference` | 其他对象对具体版本的引用 | 候选 | DD-03:L1024 |
| DD-03 | MOD-09 | baseline | `baseline_guard` | 当前有效代次及并发保护 | 候选 | DD-03:L1025 |
| DD-03 | MOD-09 | baseline | `baseline_change` | 合法基线变更申请及效果 | 候选 | DD-03:L1026 |
| DD-03 | MOD-09 | baseline | `baseline_change_item` | 具体变更内容 | 候选 | DD-03:L1027 |
| DD-03 | MOD-09 | baseline | `impact_assessment` | 一次影响分析 | 候选 | DD-03:L1028 |
| DD-03 | MOD-09 | baseline | `impact_assessment_item` | 各依赖对象的三态影响结果 | 候选 | DD-03:L1029 |
| DD-03 | MOD-09 | baseline | `baseline_validity_record` | 实际有效性及合法复用依据 | 候选 | DD-03:L1030 |
| DD-03 | MOD-09 | baseline | `baseline_comparison` | 新旧基线对比证据 | 候选 | DD-03:L1031 |
| DD-03 | MOD-10 | risk | `risk_record` | 根源风险及风险生命周期 | 候选 | DD-03:L1183 |
| DD-03 | MOD-10 | risk | `risk_source` | 人工或规则识别来源 | 候选 | DD-03:L1184 |
| DD-03 | MOD-10 | risk | `risk_assessment` | 可能性、影响、等级及判断依据 | 候选 | DD-03:L1185 |
| DD-03 | MOD-10 | risk | `risk_relation` | 风险归并及根源关系 | 候选 | DD-03:L1186 |
| DD-03 | MOD-10 | risk | `risk_impact` | 实际受影响对象 | 候选 | DD-03:L1187 |
| DD-03 | MOD-10 | risk | `blocker` | 已存在的实际阻塞 | 候选 | DD-03:L1188 |
| DD-03 | MOD-10 | risk | `risk_action` | 处置方案及责任 | 候选 | DD-03:L1189 |
| DD-03 | MOD-10 | risk | `risk_evidence_ref` | 风险证据 | 候选 | DD-03:L1190 |
| DD-03 | MOD-10 | risk | `risk_history` | 状态、责任及等级变化历史 | 候选 | DD-03:L1191 |
| DD-03 | MOD-11 | collaboration | `todo` | 统一履职待办 | 候选 | DD-03:L1379 |
| DD-03 | MOD-11 | collaboration | `todo_assignment` | 责任及分配关系 | 候选 | DD-03:L1380 |
| DD-03 | MOD-11 | collaboration | `todo_source_ref` | 源业务动作关联 | 候选 | DD-03:L1381 |
| DD-03 | MOD-11 | collaboration | `todo_history` | 状态及实际办理历史 | 候选 | DD-03:L1382 |
| DD-03 | MOD-11 | collaboration | `reminder_rule` | 临期及超期提醒规则 | 候选 | DD-03:L1383 |
| DD-03 | MOD-11 | collaboration | `escalation_record` | 实际升级处理 | 候选 | DD-03:L1384 |
| DD-03 | MOD-11 | collaboration | `notification_template` | 消息类型及模板引用 | 候选 | DD-03:L1385 |
| DD-03 | MOD-11 | collaboration | `notification_rule` | 通知触发及适用配置 | 候选 | DD-03:L1386 |
| DD-03 | MOD-11 | collaboration | `notification` | 实际消息内容及来源 | 候选 | DD-03:L1387 |
| DD-03 | MOD-11 | collaboration | `notification_recipient` | 接收人及阅读状态 | 候选 | DD-03:L1388 |
| DD-03 | MOD-11 | collaboration | `notification_delivery` | 渠道投递及实际状态 | 候选 | DD-03:L1389 |
| DD-03 | MOD-11 | collaboration | `notification_delivery_attempt` | 实际发送尝试 | 候选 | DD-03:L1390 |
| DD-03 | MOD-11 | collaboration | `notification_digest` | 合法汇总及原消息关联 | 候选 | DD-03:L1391 |
| DD-03 | MOD-11 | collaboration | `notification_preference` | 个人通知偏好 | 候选 | DD-03:L1392 |

同一Schema+表名唯一。未生成DDL、未执行数据库迁移；禁止按候选表目录直接宣称数据库设计完成。
