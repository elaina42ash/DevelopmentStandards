# 规范变更记录

## v1.0.0 — 首个完整迁移基线（本地候选）

### Agent 编译、运行与验证权限修订（本地候选，未发布）

- 将 Agent 主动编译、编译诊断、项目运行及自动化测试从全面禁止调整为默认允许。
- 明确 Unity 真实工程环境及项目正式工具链要求，禁止脱离 Unity 环境模拟编译。
- 明确 CLI / MCP 优先及 Computer Use 禁止规则。（历史候选记录，反映当时的全面禁止方案；当前正式规则仍以 `main` 分支为准，待 v3.0.0 候选合并后再由隔离式条件允许规则取代。）
- 允许 Agent 在当前任务及实际依赖范围内自主修复相关编译和测试问题。
- 完善代码级、系统级和业务级验证要求，按功能规模选择测试范围。
- 明确临时测试产物清理、正式测试保留、数据副作用保护及无进展修复循环终止条件。
- Player Build、打包发布及主动性能基准 / Profiler 采集不纳入本次默认权限。
- 同步核心入口、AgentWorkflow.md 及 Unity、Runtime、Code、Design、Governance 专项规则。

**发布状态：** 本记录仅用于候选修订审阅；尚未升级 VERSION，未创建 Tag 或 Release。


### 新增
- 建立核心治理入口与六类专项规范目录。
- 将原始单文件规则拆分为30份专项规范。
- 新增 `DataContracts.md`、`ObjectPooling.md` 与 `StandardsMaintenance.md` 的独立职责定义。
- 将规范读取机制整合至 `AgentWorkflow.md`。
- 建立规范文档体系、版本、部署、兼容及长期维护机制。

### 迁移
- 原始 AGENTS.md 的有效规则按职责归口迁移。
- 原有硬性约束、授权条件、默认方案、推荐原则、参考示例及项目保护要求均有迁移映射；语义一致性仍以持续审计结果为准。
- 原始52个代码及文本示例块逐块核对保留，目录示例随对应专业规范迁移。

### 结构审计修正
- 将正式规则正文从“相关规范”章节移出，恢复规范定位、引用和核心规则的清晰边界。
- 调整 Governance 与 Architecture 的基础依赖分类，消除基础依赖循环；将异步业务一致性改为按条件协作。
- 合并 StandardsMaintenance.md 重复章节，补充 `scope` 字段语义。
- 修正 AGENTS.md 空标题、编译限制表述及专项规范索引。
- 修复 Prefab 与 StateConsistency 中依赖文档排列位置的方向性引用。


### 第三轮语义审计修正（本地候选，未发布）
- 更新 `RulePriority.md` 的主定义映射，指向当前30份专项规范及核心入口的实际文件位置。
- 清理旧版单文件协作章节名称及其他过时文档名称引用，改为当前主定义链接。
- 明确 `General` 规范中 Unity 条件性实现的适用边界；将 UI 表现层职责及业务状态一致性规范的跨引擎适用范围写清楚。
- 在 `DataContracts.md` 增加数据语义主定义索引，明确 Config、RuntimeData、Snapshot、InputData、DisplayData、Request、Command、Result、CommitResult、RequestResult 与 SaveData 的归属。
- 统一 `EventSystem.md` 中 Request、Command、Action、Event 的语义定义，避免重复定义；明确新建事件框架的分发期间订阅、取消订阅及回调执行语义。
- 在 `AGENTS.md` 的新建业务 System 任务索引中补充权威状态与数据契约的条件读取要求。
- 增加关键规则级迁移追踪材料，辅助核对原始条款与最终主定义。


### Prefab 专项规则完善（候选，未发布）

- 将 `Standards/Unity/Prefab.md` 扩展为九章节结构，明确 Prefab 对象封装、根节点与命名、职责层级、组件组织及内部协作。
- 明确对象级逻辑组件默认挂载根节点、根节点统一协调跨组件操作，以及 Prefab 内部固定依赖的 Inspector 显式装配原则。
- 补充运行时初始化、状态所有权、实例与租用生命周期、异步任务及资源清理边界。
- 明确 Prefab 对外入口、跨岗位接口的维护方与使用方、Nested Prefab、Prefab Variant 和 Instance Override 的适用边界。
- 补充按业务领域组织资产、既有资产保护及轻量化交付要求。
- 保持 `ProjectConstraints.md`、`CoreRoles.md`、`Naming.md`、`DirectoryStructure.md`、UI 及运行时其他专项规范不变；由 Prefab 专项规范引用其既有主定义。

**发布状态：** 本记录用于当前规范候选基线审阅；未升级 `VERSION`，未创建 Git Tag 或 GitHub Release。


### Odin Inspector 配置与组织规范完善（候选，未发布）

- 将 `Standards/Unity/OdinInspector.md` 的规范定位从分组与字段说明扩展为 Inspector 配置与组织规范，并重组为八个章节。
- 保留原有分组层级、父级声明、分组常量、静态检查、Required、ValidateInput、InfoBox、引用状态区分、校验无副作用及编辑期与运行时边界等有效规则。
- 补充字段中文 LabelText 与 Tooltip 的具体表达要求、ShowIf / HideIf / EnableIf / DisableIf / ReadOnly 的使用边界。
- 补充字段排列、PropertyOrder、HorizontalGroup、TabGroup 的适用原则，以及 List、Dictionary、TableList、InlineProperty、InlineEditor 的展示与序列化边界。
- 补充共享 ScriptableObject 保护、Inspector 静态检查和实际 Unity Inspector 验证范围要求。
- 同步 `AGENTS.md`、`RulePriority.md` 与 `Comments.md` 中的规范名称及职责索引；其他专项规范保持不变。

**发布状态：** 本记录用于当前规范候选基线审阅；未升级 `VERSION`，未创建 Git Tag 或 GitHub Release。


### UI 对象组织与交付规范完善（候选，未发布）

- 将 `Standards/Unity/UIObjects.md` 扩展为八章节结构，明确 UI GameObject 命名、静态与动态分类、页面与区域层级、Root 容器、表现与交互组件组织、跨岗位接口及修改交付边界。
- 保留原有中文命名、默认组件前缀、静态与动态判断、父子对象独立判断、自定义容器、Root 命名与职责、嵌套意义及既有 UI 结构保护等有效规则。
- 补充单个 GameObject 主要组件前缀、页面根对象与业务对象命名、Root 的布局及整组表现控制边界、表现与交互组件共存条件。
- 补充 UI 组件引用、RectTransform、层级路径、动画绑定等跨岗位接口类型，以及维护方、使用方和内部结构自主维护边界。
- 将 `Prefab.md` 中 UI 表现组件与交互组件的具体组织规则归口至 `UIObjects.md`，Prefab 专项保留通用对象封装和职责分层。
- 同步 `AGENTS.md` 与 `RulePriority.md` 中的 UIObjects 专项职责索引；UIArchitecture、UIChangeAuthorization、ProjectConstraints 及其他专项规范保持不变。

**发布状态：** 本记录用于当前规范候选基线审阅；未升级 `VERSION`，未创建 Git Tag 或 GitHub Release。

### 兼容性
- 本次规范文档迁移不自动修改任何 Unity 项目代码。
- 既有项目采用存量保护与增量治理；实际代码迁移须独立确认。

### 发布状态
- 本文件记录的 `v1.0.0` 仍为候选基线，尚未正式发布。
- 本次 Prefab、Odin Inspector、UIObjects 规范及相关索引和变更记录已更新至 GitHub `main`；当前更新不代表创建正式版本。
- `VERSION` 保持 `1.0.0`；尚未创建 Git Tag 或 GitHub Release。

### Unity UI 经典 MVVM 架构与数据绑定规范（候选，未发布）

- 新增 `Standards/Unity/UIMVVM.md`，集中定义 Unity 经典 MVVM、数据绑定、Adapter、Converter、Validation、Command、集合、列表虚拟化、UIContext、导航请求、ModalSession、实例生命周期及资源所有权。
- 重构 `Standards/Architecture/UIArchitecture.md`，确立跨项目经典 MVVM 角色边界，明确 Controller 独立于 MVVM，不兼任 Presenter，也不作为 View 与 ViewModel 通信的中间层。
- 更新 AGENTS.md、RulePriority.md 与 README.md 的规范索引及数量。
- 在 EventSystem、Logging、Async、Performance、ObjectPooling、ResourceManagement、Prefab、UIObjects、AccessControl 中增加 Unity MVVM 的条件协作引用，并修正 UIObjects 中与经典 MVVM 不一致的 Presenter 描述。
- 保持 `VERSION` 不变；本次内容仍为候选修订，不代表已正式发布。

**发布状态：** 候选修订，未创建 Commit、Tag 或 GitHub Release。


### Unity 人物控制与移动规范完善（候选，未发布）

- 将 `Standards/Unity/CharacterMovement.md` 扩展为九大部分，覆盖架构基础、输入与决策、运动贡献与合成、运动执行与后端、碰撞与空间运动、动画表现与相机、运动生命周期、网络预测与回放，以及性能诊断和 Agent 验证要求。
- 整合并落实本次专项讨论确认的运动权威、类型化运动贡献、提交计划、后端能力、重定位、Ragdoll、对象池、场景切换、时间域及回滚数据契约。
- 补充 Unity 2022.3 技术核对参考，并明确 2D/3D API 差异及各项可选能力的适用边界。
- 保持通用架构、异步、资源、对象池、性能及治理规则由各自专项规范主定义；不修改 Unity 项目代码，不触发项目迁移。

**发布状态：** 本条记录当前作为候选规范变更记录；未升级 `VERSION`，未创建 Git Tag 或 GitHub Release。完整规范体系的 v1.0.0 基线仍须按 StandardsMaintenance.md 完成整体审计与发布确认。


### Unity 人物控制与移动规范重大扩展（v2.0.0）

- 将 `Standards/Unity/CharacterMovement.md` 扩展为九大部分，建立完整的人物控制与运动架构规范。
- 明确输入与角色决策、运动贡献与合成、Character Motor、运动后端及其能力契约。
- 补充碰撞、支撑、空间运动、环境作用、Root Motion、动画表现及相机协作规则。
- 补充出生、传送、复位、暂停、死亡、Ragdoll、复活、对象池、场景切换及销毁等运动生命周期契约。
- 补充网络权威、客户端预测、回滚、状态恢复与录像回放的适用边界。
- 补充人物运动性能、诊断、验证及 Agent 执行要求。
- 通用架构、异步、对象池、资源、性能及治理规则继续由各自专项规范主定义；本专项仅定义人物移动领域的协作契约。
- 本次规范变更不自动要求已有 Unity 项目整体迁移或重构，存量项目继续遵循增量治理与授权边界。

**版本说明：** 本次扩展改变人物移动的核心职责契约、运动数据语义及生命周期约束，按《规范文档维护与演进规范》采用 Major 版本升级。

## v3.0.0 — Computer Use 隔离式使用规则（候选，待合并）

### Computer Use 工具使用与交互隔离

- 将原有全面禁止 Computer Use 调整为有条件允许：CLI / MCP 继续优先；任务确需 GUI 交互，或非 GUI 工具无法完成、无法可靠观察或无法充分验证时，可以使用 Computer Use。
- 明确 Computer Use 必须具备独立输入通道与会话隔离能力，并且不得干扰用户正常使用电脑。
- 将独立侧栏、隔离桌面、独立浏览器会话及远程 / 云端会话列为可采用的隔离方式，同时明确界面形态本身不自动证明操作已隔离。
- 明确禁止向用户当前桌面注入鼠标或键盘输入、移动或点击用户当前桌面的指针、抢占窗口焦点，以及控制用户正在操作的窗口。
- 无法确认隔离性或存在干扰风险时，不得使用 Computer Use；应改用其他允许工具，或报告限制并交由用户手动完成。
- 明确 Computer Use 工具许可不替代项目文件、场景、Prefab、资源、配置、外部数据及 Git 操作的既有授权要求。
- 同步 `AGENTS.md`、`AgentWorkflow.md`、`ProjectConstraints.md`、`RulePriority.md` 与 `CharacterMovement.md`，保持工具使用规则一致。

**版本说明：** 本次变更改变 Agent 的工具使用权限边界，按《规范文档维护与演进规范》采用 Major 版本升级。当前记录随主题分支提交，待 Draft Pull Request 审查；尚未合并 `main`，未创建 Git Tag 或 GitHub Release。
