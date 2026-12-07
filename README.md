| 所属流程阶段 | Skill 名称 | 安装量 & 来源 | 核心作用 |
| :--- | :--- | :--- | :--- |
| 0. 需求澄清与冻结 | `brainstorming` | 457.5K (`obra/superpowers`) | 编码前反问澄清模糊需求、边界条件与异常流，收敛成结构化需求与可测验收标准（AC），保证实现不跑偏。 |
| 1. 架构与契约冻结 | `api-and-interface-design` | 88.7K (`addyosmani/agent-skills`) | 先行冻结前后端 API 契约、字段类型、错误码与边界规范，使前后端可基于契约独立并行开发并保证协调性。 |
| 2. UI/UX 视觉设计 | `frontend-design` | 1.2M (`anthropics/skills`) | 在写前端代码前确立审美方向、视觉层次与 Design Tokens，避免千篇一律的“AI 模板感”。 |
| 2 / 5. UI 规范与交互审计 | `web-design-guidelines` | 950.6K (`vercel-labs/agent-skills`) | 覆盖 100+ 项 UI/UX、交互反馈（Hover/Focus/Loading/Empty）、视觉层级与可访问性规则检查。 |
| 3. 长需求拆解规划 | `writing-plans` | 328.9K (`obra/superpowers`) | 将长需求与设计文档切分为精确到文件路径、依赖关系、测试点与校验命令的原子任务序列（`Task 1..N`）。 |
| 4A. 后端编码（Go 并发） | `golang-concurrency` | 45.7K (`samber/cc-skills-golang`) | 规范 Goroutine、Channel、锁粒度与 `context.Context` 并发控制，避免数据竞态、死锁与资源泄漏。 |
| 4B. 前端编码（Vue 3） | `vue-best-practices` | 47.7K (`vuejs-ai/skills`) | 规范 Vue 3 Composition API、响应式性能、组件拆分与状态边界，提升前端代码质量与交互流畅度。 |
| 4. 编码实现（TDD） | `test-driven-development` | 305.2K (`obra/superpowers`) | 强制“先写失败测试 -> 最小实现 -> 重构”，确保前后端业务与边界用例有自动化测试兜底。 |
| 4. 多任务协同执行 | `subagent-driven-development` | 278.7K (`obra/superpowers`) | 为每个小任务派发独立上下文的子 Agent 执行，并在每步强制做“Spec 对齐审查 + 代码质量审查”，防止合成失真。 |
| 4A / 5. 后端并发与单测 | `golang-testing` | 47.7K (`samber/cc-skills-golang`) | 规范表驱动单测、并发竞态测试（`go test -race`）与边界 Mock 写法，保障后端并发稳定性。 |
| 5. 联调与 E2E 测试 | `webapp-testing` | 225.1K (`anthropics/skills`) | 驱动真实浏览器对 Web 应用进行端到端流程测试、表单/按钮交互验证、控制台排错与界面截图验收。 |
| 6. 独立代码评审 | `code-review` | 981.1K (`mattpocock/skills`) | 对合入后的代码执行结构化双轴评审（规范一致性 + Spec 对齐），排查模块耦合、潜在 Bug 与过度设计。 |
| 7. 交付前真实校验 | `verification-before-completion` | 305K (`obra/superpowers`) | 交付前最后铁律门禁：要求必须实际运行构建、单测、竞态检测并观察到通过结果后，才允许宣称交付完成。 |
