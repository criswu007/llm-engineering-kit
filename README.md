# LLM Engineering Kit

面向软件研发项目的 LLM / Codex 工程协作规范包。目标是让 AI 在真实项目中先理解上下文、按任务选择工作流、控制设计复杂度、按需可视化表达、完成验证并同步项目文档。

## 1. 快速安装

1. 解压本 Kit。
2. 将 `AGENTS.md` 合并到目标项目根目录的现有 `AGENTS.md`。若项目没有该文件，可直接复制。
3. 将 `docs/ai-workflow/` 复制或合并到目标项目的 `docs/ai-workflow/`。
4. 检查项目中是否已有同名文档或规则，合并冲突内容，不要直接覆盖项目规范。
5. 在 Codex 或其他支持项目指令的工具中，确认它能读取项目根目录 `AGENTS.md`。

> 不建议把整个 Kit 全部复制进根目录，也不建议把每份专项规则完整塞进 AGENTS.md。根目录文件保持为统一入口和路由索引；专项细则按需读取。

## 2. 包内体系

本包包含 **12 个常规工作流 + 5 个按需触发的专项工作流**：

常规工作流使用 W01—W12 编号；专项工作流从 S01 独立编号，两套序号互不衔接。横向文档治理指南不属于工作流编号。

### 常规工作流

| 编号 | 工作流 | 主要产出 |
|---|---|---|
| W01 | 现有系统梳理与逆向分析 | As-Is 业务、数据、技术、页面现状地图 |
| W02 | 需求分析 | 需求基线、业务规则、验收标准、MVP 边界 |
| W03 | 系统架构与详细设计 | 架构图、模块设计、接口/数据模型、交互时序 |
| W04 | 技术方案设计与评估 | 方案比较、推荐意见、实施路径和权衡 |
| W05 | 页面设计与前端开发 | 页面结构、交互状态、视觉实现、运行验收 |
| W06 | 后端模块开发 | 最小范围代码变更、测试和文档同步 |
| W07 | 第三方系统对接 | 协议映射、交互时序、报文样例、联调结果 |
| W08 | 故障排查与根因分析 | 证据链、根因结论、修复和复测 |
| W09 | 测试设计与质量验证 | 测试矩阵、用例、执行记录、缺陷结果 |
| W10 | 代码评审与变更审查 | 分级问题清单、影响和修复建议 |
| W11 | 重构与技术债治理 | 重构边界、行为保持、分阶段变更和回归 |
| W12 | 部署发布与运维变更 | 环境/发布步骤、健康检查、回滚方案 |

### 按需触发的专项工作流

| 编号 | 专项 | 典型触发条件 |
|---|---|---|
| S01 | 定时任务与调度设计 | Cron、周期/延迟/一次性任务、分布式调度、补跑 |
| S02 | 性能与容量工程 | 并发、吞吐、延迟、资源瓶颈、容量规划 |
| S03 | 数据库与数据迁移 | DDL、索引、SQL、生产迁移、数据修复和回滚 |
| S04 | 安全与权限审查 | 认证、授权、信任边界、敏感数据、漏洞治理 |
| S05 | 工程可视化与绘图设计 | 按需选择图形类型、模板和格式，生成并检查工程图示 |

此外，`00-task-routing.md` 规定自动路由及组合工作流；`documentation-governance.md` 规定文档维护闭环。

## 3. 推荐使用方式

用户只需自然描述目标，代理应自动识别主工作流和必要的辅助工作流。例如：

- “梳理会议模块” → W01。
- “新增会议预约功能” → W02 → W03 → W05/W06 → W09。
- “解释页面点击后到数据库的完整链路” → W01，重点追踪页面、API、服务、消息和存储。
- “每天凌晨清理过期数据” → S01 + W06；涉及数据结构迁移时再加入 S03。
- “Docker 容器启动失败” → W08；若最终涉及发布变更，再加入 W12。
- “评估系统支持 10 万 WebSocket 连接” → S02 + W04，必要时 W09。
- “梳理跨服务会议流程并绘制时序图” → W01 + S05；图中事实以代码、配置和文档证据为准。
- “检查这次代码改动” → W10，默认只审查不修改。

工作流不是僵化流水线。简单任务只执行必要步骤，复杂任务可以串联，但不应为了流程而流程。

## 4. 重要设计

- **统一入口**：根目录 `AGENTS.md` 放全局原则、路由表、确认闸门和文档导航。
- **专项分离**：每个工作流单独维护，避免 AGENTS.md 过长。
- **自动路由**：由任务意图决定工作流，用户不必每次手动选模板。
- **模式约束**：区分分析、设计、执行、审查；“分析/审查”不等于授权修改。
- **最小必要设计**：新中间件、复杂分布式机制、大范围重构、生产数据变更等先确认。
- **证据驱动**：区分已验证事实、推断、假设和建议。
- **图文表达**：复杂逻辑优先用图、表、步进解释和具体样例。
- **绘图流程**：S05 是按需调用的横向专项；直接生成可编辑源文件为默认方向，Computer Use 仅在需要视觉精修且当前 Desktop 能力可用时采用。
- **文档闭环**：完成工作后核对并更新相关项目文档。

## 5. 文件结构

```text
AGENTS.md
README.md
docs/
└── ai-workflow/
    ├── README.md
    ├── 00-core-principles.md
    ├── 00-task-routing.md
    ├── 01-existing-system-analysis.md
    ├── 02-requirements-analysis.md
    ├── 03-system-design.md
    ├── 04-technical-solution.md
    ├── 05-page-frontend-development.md
    ├── 06-backend-module-development.md
    ├── 07-third-party-integration.md
    ├── 08-troubleshooting.md
    ├── 09-testing-quality.md
    ├── 10-code-review.md
    ├── 11-refactoring.md
    ├── 12-deployment-release.md
    ├── documentation-governance.md
    ├── specialties/
    │   ├── 01-scheduled-jobs.md
    │   ├── 02-performance-capacity.md
    │   ├── 03-database-migration.md
    │   ├── 04-security-review.md
    │   └── 05-visualization-drawing.md
    ├── drawing/
    │   ├── README.md
    │   ├── design-system.md
    │   ├── format-selection.md
    │   └── quality-check.md
    └── templates/
        └── drawing/
            ├── README.md
            ├── diagram-delivery-template.md
            ├── architecture-diagram-template.md
            ├── business-flow-diagram-template.md
            ├── data-flow-diagram-template.md
            ├── data-model-diagram-template.md
            ├── deployment-diagram-template.md
            ├── sequence-diagram-template.md
            └── state-machine-diagram-template.md
```

## 6. 自定义建议

- 将项目特定的技术栈、构建命令、测试命令、目录结构和部署环境补充到项目根目录 `AGENTS.md`，不要把通用规范改成项目事实。
- 将真实架构、接口和业务规则沉淀到项目自身文档，不要把项目业务知识写死在通用 Kit 中。
- 使用过程中发现重复、冲突或不适合团队的规范，优先修订专项指南，再更新 AGENTS.md 的导航。
- 绘图格式、工具和视觉 token 以 drawing/ 专项规范为准；具体字体、字号、颜色、渲染环境和 Desktop 操作能力须通过实例验证后再定稿。
