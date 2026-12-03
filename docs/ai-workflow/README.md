# AI 工程工作流手册

本目录是根目录 `AGENTS.md` 的专项规则库。根目录文件定义“必须遵守什么”和“应该读哪份指南”；本目录定义“某类任务具体怎么做”。

## 阅读原则

- 先读根目录 `AGENTS.md`。
- 按任务路由只读必要的工作流指南，不必一次读完所有文件。
- 同一任务包含多个目标时，按 `00-task-routing.md` 组合工作流。
- 模板是建议的交付结构，可结合项目规模精简，不要求机械填满每一节。

## 工作流目录

### 通用原则与路由

- `00-core-principles.md`：证据、复杂度、确认闸门、图文表达和工作模式。
- `00-task-routing.md`：任务自动识别、组合顺序和模式切换。

### 常规工作流

1. `01-existing-system-analysis.md` — 现有系统梳理与逆向分析。
2. `02-requirements-analysis.md` — 需求分析。
3. `03-system-design.md` — 系统架构与详细设计。
4. `04-technical-solution.md` — 技术方案设计与评估。
5. `05-page-frontend-development.md` — 页面设计与前端开发。
6. `06-backend-module-development.md` — 后端模块开发。
7. `07-third-party-integration.md` — 第三方系统对接。
8. `08-troubleshooting.md` — 故障排查与根因分析。
9. `09-testing-quality.md` — 测试设计与质量验证。
10. `10-code-review.md` — 代码评审与变更审查。
11. `11-refactoring.md` — 重构与技术债治理。
12. `12-deployment-release.md` — 部署发布与运维变更。

### 按需触发的专项工作流

- `specialties/13-scheduled-jobs.md` — 定时任务与调度设计。
- `specialties/14-performance-capacity.md` — 性能与容量工程。
- `specialties/15-database-migration.md` — 数据库与数据迁移。
- `specialties/16-security-review.md` — 安全与权限审查。

### 横向规范

- `17-documentation-governance.md` — 文档分类、维护、ADR 和一致性检查。

## 模板目录

`templates/` 提供任务简报、现状分析、需求、系统设计、页面、第三方对接、定时任务、故障、测试、代码评审、ADR、数据库迁移、发布验收等模板。

## 输出质量底线

所有工作流都必须做到：

1. 有项目上下文，不脱离现有实现。
2. 复杂内容图文结合、分步解释。
3. 区分事实、推断、假设和建议。
4. 基础方案优先，可选增强单独说明。
5. 重大架构、成本或风险变更先确认。
6. 验证结果如实报告。
7. 按变更内容同步项目文档。
