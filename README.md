



# AGENTS.md — 通用全栈 AI 研发路由与质量规范

skill 列表：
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


## 如何使用
1.小问题：直接说“修复房间列表偶发不刷新的问题” → AI 会按 S 级 自动走定位、测试和 verification-before-completion。

2.做常规功能：说“新增一个动态点赞列表弹窗（M 级）” → AI 自动先定契约和 UI 状态，再 TDD 编码和浏览器实测。

3.做大型长需求：直接贴出你的长文档并说“按 L 级流程推进这个需求” → AI 自动先走 brainstorming + 契约/UI 冻结并等你确认，再分阶段拆任务合入。

## 1. 工作流总则（进入开发前先自检仓库）
1. **先识别技术栈**：开工前先读取项目根目录配置文件（如 `package.json`、`go.mod`、`pyproject.toml`、`Cargo.toml`、`pom.xml`、`docker-compose.yml` 等），明确前后端框架、目录边界、构建与测试命令。
2. **垂直栈 Skill 自动叠加**：若当前环境已安装对应语言/框架的垂直 Skill（如 `golang-concurrency`、`golang-testing`、`vue-best-practices` 等），在对应模块开发中自动启用；若无对应垂直 Skill，则遵守该技术栈生产级最佳实践。
3. **四大底线**：契约先行、前后端解耦、测试左移、先设计后编码、真实取证后才宣称完成。

---

## 2. 复杂度自动分级与 Skill 路由

收到需求后先判断规模，**按对应级别自动触发已安装的 Skills**：

### S 级：小修小改（修小 Bug、改文案/样式、单一局部调整）
- **流程**：跳过 PRD 与任务拆分 → 定位根因 → 修改代码并补测 → 交付门禁。
- **必用 Skill**：`verification-before-completion`。

### M 级：常规单模块功能（单个接口/数据流 + 对应页面/组件交互）
- **流程**：
  1. **契约与 UI 先行**：用 `api-and-interface-design` 明确接口/事件契约与错误码；涉及前端页面时用 `frontend-design` + `web-design-guidelines` 明确视觉风格与状态机（Loading / Empty / Error / 禁用态）。
  2. **TDD 实现**：按 `test-driven-development` 先写失败测试再写实现，并叠加当前项目技术栈对应的并发、架构与组件规范。
  3. **联调与评审**：用 `webapp-testing`（可联动内置 `chrome-devtools`）做真实浏览器流程验证；用 `code-review` 自审 diff；最后执行 `verification-before-completion`。

### L 级：长需求 / 跨模块功能 / 从 0 到 1 新子系统（三阶段文档接力）
> 遇到长需求或复杂架构改造时，严格按以下 3 阶段推进，禁止跳过前置设计直接写代码：

- **Phase A：需求澄清 + 契约与视觉冻结（⏸ 产出后暂停等待人工确认）**
  1. 用 `brainstorming` 反问澄清业务边界、权限、并发指标与异常场景，输出编号化验收标准至 `docs/<feature>/prd.md`（`AC-001`、`AC-002`…）。
  2. 并行冻结两边边界：
     - 用 `api-and-interface-design` 冻结前后端接口/WebSocket/Schema 契约与错误码至 `docs/<feature>/api-contract.md`；
     - 用 `frontend-design` 与 `web-design-guidelines` 冻结 Design Tokens（色彩/排版/间距/动效）与交互状态规范至 `docs/<feature>/ui-spec.md`。
  3. **人工卡点**：除非用户明确指令“跳过确认直接实现”，否则先请用户确认上述文档，再进入 Phase B。

- **Phase B：长需求切片 + 隔离上下文 TDD 合成**
  1. 用 `writing-plans` 结合已冻结文档切分为 `Task 0`（共享契约/表结构/基础 Tokens）+ `Task 1..N`（按业务闭环垂直切片），写入 `docs/<feature>/plan.md`；每项任务必须标注 `Covers: [AC-xxx]` 与验证命令。
  2. 用 `subagent-driven-development` + `test-driven-development` 逐个执行切片：
     - 前后端依据 `api-contract.md` 独立并行推进（并行阶段允许用 Mock 跑通 UI，合入前必须撤除 Mock 完成真实联调）；
     - 每个子任务结束后，必须完成 **Spec 对齐审查 + 代码质量审查** 两阶段检查才推进下一个任务。

- **Phase C：端到端验收 + 双轴评审 + 交付门禁**
  1. 用 `webapp-testing`（联动内置 `chrome-devtools` / `a11y-debugging`）启动真实前后端服务，验证核心交互路径、无障碍与控制台无报错。
  2. 用 `code-review` 对全量变更与 `docs/<feature>/prd.md` 进行双轴评审（代码规范 + Spec 一致性）。
  3. 严格执行 `verification-before-completion`，运行真实构建与测试后输出《`AC` 逐条覆盖核对表》。

---

## 3. 通用全栈质量约束
- **前后端独立与协调**：改动接口字段或消息协议前，先更新契约定义再改代码；前端接口请求统一收口在 API 层，禁止在 UI 组件中硬编码散落的请求地址。
- **前端流畅度与交互体验**：复用项目 Design Tokens / 样式变量；动画优先使用 GPU 合成属性（`transform`、`opacity`）；表单提交必须防抖/防重复提交，列表与异步状态需覆盖骨架屏、空态与错误重试。
- **后端质量与并发安全**：接口入参强制校验并统一错误结构；关注并发安全（锁粒度、竞态、幂等性、超时与取消传递、连接/协程/任务资源释放）；数据库写操作控制事务粒度。

---

## 4. 交付前必跑验证门禁（严禁省略或编造结果）
严格遵守 `verification-before-completion`，宣称完成前必须实际运行当前项目存在的相关检查命令并附上真实输出：
1. **静态检查 / 类型检查**（如 `tsc --noEmit`、`go vet ./...`、`ruff`、`eslint` 等）；
2. **自动化测试与竞态/覆盖检查**（如 `go test -race ./...`、`vitest`、`pytest`、`jest` 等）；
3. **生产构建校验**（如 `npm run build`、`go build`、`docker compose build` 等）；
4. **涉及 UI 或全栈链路时**：启动服务并通过真实浏览器验证核心页面渲染、交互与无控制台异常。

