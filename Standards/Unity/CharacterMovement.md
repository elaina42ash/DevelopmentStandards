---
id: unity.character-movement
title: Unity 人物控制与移动默认规范
category: Unity
scope: Unity
---

# Unity 人物控制与移动默认规范

## 01. 规范定位与架构基础

### 1.1 规范定位与适用范围

本规范定义 Unity 人物控制与运动的职责边界、输入与决策、运动贡献与合成、运动执行后端、碰撞与支撑、动画表现、相机、生命周期、网络扩展、性能诊断及专项验证要求。

本规范适用于玩家角色、AI 角色，以及采用相同或兼容运动契约的网络角色、回放角色和其他可移动对象；适用于 2D、3D、第一人称、第三人称、横版、俯视角等表现形式。具体实现必须根据项目实际需求、Unity 版本、目标平台和既有架构选择，不要求所有角色采用相同运动后端、更新频率或功能集合。

本规范是人物控制与移动专业事项的主定义。通用规则、约束强度、适用范围、优先关系及例外遵循《规则优先级与冲突处理规范》；项目调查、实施授权、编译测试和交付遵循《AI 修改与交付规范》。本规范不授权修改项目文件、全局设置、输入框架、公共接口、资源或其他专项内容。

### 1.2 相关规范

**基础依赖**
- [架构设计与职责拆分规范](../Architecture/ArchitecturePrinciples.md)
- [核心职责与单例规范](../Architecture/CoreRoles.md)
- [数据类型与传递契约规范](../Architecture/DataContracts.md)

**条件协作**
- [业务处理职责与基础处理实现规范](../Architecture/ProcessingRoles.md)
- [状态提交与 Committer 规范](../Architecture/StateCommit.md)
- [EventSystem 与事件协作规范](../Architecture/EventSystem.md)
- [异步业务与状态一致性规范](../Runtime/StateConsistency.md)
- [Unity 异步与 UniTask 规范](../Runtime/Async.md)
- [对象池与实例复用规范](../Runtime/ObjectPooling.md)
- [资源管理规范](../Runtime/ResourceManagement.md)
- [Unity 性能与内存管理规范](../Runtime/Performance.md)
- [技术实现方案设计与评估规范](../Design/TechnicalDesign.md)
- [Unity Prefab 职责与封装规范](Prefab.md)
- [Unity 项目约束](ProjectConstraints.md)
- [校验与附加限制授权规范](../Governance/ValidationAuthorization.md)

以上关联不要求每次任务全量读取所有文件。按实际职责、技术机制、文件类型及影响范围确定必要阅读集合；适用规则以对应主定义为准。

### 1.3 规则性质与选型边界

本规范中的要求应区分：

1. **通用工程约束**：职责、状态所有权、数据语义、有效期、时间域、唯一运动提交权威和生命周期边界必须明确。
2. **Unity 默认方案**：在没有项目专用约定时，优先采用与 Unity 对应组件及模拟阶段相符的更新方式。
3. **可选能力或玩法策略**：跳跃缓冲、土狼时间、冲刺、急停、Root Motion、平台继承、预测回滚等按实际需求采用。
4. **项目决策**：2D/3D、输入框架、运动后端、时间步长、参数、优先级、碰撞规则、网络模型及具体类型组织由项目确定。

本规范给出默认方案，不要求所有角色使用 Rigidbody、FixedUpdate、同一套状态机或统一运动模型。用户明确要求、有效项目专用约定及已有稳定技术契约按规则优先级规范处理。偏离默认方案时，应说明原因、影响和必要的替代方案；涉及需确认的项目变更时，取得对应授权。

### 1.4 总体架构与数据流

人物控制默认区分以下职责。职责可以由多个类型承担，也可以在已有架构中合理组合；是否独立建立 C# 类型由实际职责和稳定契约决定，不为配齐名称机械创建组件。

- **Input Provider**：从项目现有输入、AI、网络或回放来源取得数据并标准化。
- **Input Receiver / Temporal Input Store**：验证输入归属并保存跨时间域有效数据。
- **Character Decision**：依据角色状态、行为规则及运动权限判断动作是否允许启动或继续。
- **Motion Producer**：按自身职责产生类型明确、具有有效期的运动贡献。
- **Motion Composer**：依据已确定的通道、物理量、坐标空间和组合规则构建当前模拟步的运动计划。
- **Character Motor**：组织运动提交、后端协调、离散重定位和运动状态读取，是当前模拟实例中唯一的游戏逻辑运动提交权威。
- **Backend Adapter**：将共享运动契约适配到具体运动后端，并如实返回后端支持能力、提交结果和实际状态。
- **Movement State Owner**：依据后端完成模拟后的真实反馈维护接地、空中等运动模式。
- **Presentation**：将输入意图、已接受动作和实际运动事实映射为动画、模型、音效及特效。
- **Camera**：依据明确的显示目标和相机更新契约完成跟随及镜头表现。

推荐数据流：

```text
Input Provider
    -> Input Receiver / Temporal Input Store
    -> Character Decision
    -> Motion Producers
    -> Motion Composer
    -> Character Motor
    -> Backend Adapter
    -> Movement Backend / Simulation
    -> MovementStateSnapshot
    -> Presentation / Camera
```

以上表示职责和因果关系，不要求每个项目建立同名类，也不是所有请求必须经过每个层级。离散重定位、后端交接、网络校正等使用各自明确契约，不混入普通连续运动计划。

### 1.5 运动权威与状态所有权

1. 同一模拟实例、同一模拟时间线、同一时刻只能有一个有效的游戏逻辑运动提交权威，负责组织角色主体的最终位置、旋转及运动提交。
2. 多个 Motion Producer 可以独立产生贡献，但不得相互直接覆盖角色主体的权威位置、主速度或旋转。
3. 运动后端负责实际模拟、碰撞处理及其能力范围内的状态反馈；Character Motor 不得把计划提交成功解释为物理运动已经成功。
4. 网络服务器和客户端预测副本可以分别拥有各自模拟实例的提交权威；客户端预测结果不得冒充服务器已确认事实。
5. 生命、装备、技能、Buff、业务动作和持久化状态由所属业务所有者维护。Character Motor 负责运动侧协调，不接管其他业务系统的状态所有权。
6. 表现层可以修改视觉骨骼、模型偏移及镜头，不得绕过运动权威修改权威主体位置或将显示姿态冒充实际运动结果。

## 02. 输入与角色决策

### 2.1 输入来源与接收边界

1. 人物控制模块不得自行轮询或启用项目输入设备 API。输入必须来自项目已有输入模块或经确认的输入适配边界，包括 Unity Input、Input System、Rewired、AI、网络和回放来源。
2. 沿用项目已有输入系统、映射、更新模式和消费接口。未确认现有输入来源及契约前，不得自行接入另一套输入框架、事件总线或命令体系。
3. 默认采用 **Push → Buffer → Pull**：来源主动提交，接收与存储层按明确时间域保存，行为或运动消费者在所属阶段读取。
4. Input Receiver 负责检查角色、来源、控制会话、控制范围和有效时点；Temporal Input Store 负责替换、读取、消费和失效。两者可以在现有实现中组合，不要求机械拆类。
5. 输入来源、存储和运动权限分开。输入层不裁决眩晕、技能、生命状态或是否允许移动。

### 2.2 控制关系与 Control Session

1. 控制权由明确的授权所有者决定，Control Binding 维护当前角色与输入来源之间的有效关系。
2. Control Session 用于区分一次控制关系，可关联角色实例、租用生命周期、来源及控制范围。具体标识字段按项目契约确定。
3. 控制关系切换时，旧会话先失效，清理其连续输入和未交付请求，再接受新来源数据；接收方不得应用旧会话迟到输入。
4. 来源暂时不可用与控制权撤销是不同事实。失焦、设备断开等情况下，按来源契约清除无效输入；控制关系是否保留由项目决定，恢复后重新采样。
5. Control Scope 默认可覆盖角色整体，也可按移动、瞄准、战斗等领域分域。多个来源覆盖同一范围时，必须明确继承、覆盖和冲突规则；不得隐式叠加互相竞争的输入权威。

### 2.3 连续输入与瞬时请求

1. **连续输入**表达当前仍然成立的意图，例如移动方向、瞄准方向、持续防御和蹲下。默认保存最新有效状态，重复读取不清除它。
2. **瞬时请求**表达一次独立操作，例如跳跃、攻击、闪避、冲刺、交互或技能请求。必须由明确的行为消费者交付、接受或拒绝，并按契约消费或失效。
3. 连续输入和瞬时请求不得使用同一种“读取后清零”语义。两次模拟步之间多次采样 `Left -> Left -> Right`，下一可用模拟步应读取最新有效 `Right`；若连续两个模拟步之间没有新输入且来源仍有效，两步都可以读取仍成立的方向。
4. 瞬时请求默认具有明确消费者。只需保留是否待处理时可用标记；只关心次数时可用计数；要求顺序和参数时可采用有界序列。队列容量、溢出、合并、重试和过期策略由实际需求确定，不得自行丢弃或合并。
5. 请求交付给行为消费者后，消费所有权转移。行为所有者决定接受、拒绝、中断或转交玩法缓冲；拒绝不自动退回输入层。
6. 不得未经确认增加跳跃缓冲、土狼时间、提前输入窗口或其他玩法容错机制。跨更新时间缓存与玩法层输入缓冲是不同机制。
7. 一次性请求的消费状态在网络预测或回滚中属于对应模拟历史；回滚恢复历史消费状态，不得用永久去重阻止合法重演。

### 2.4 输入空间、标准化与参考系

1. 原始设备数据、标准化控制意图和世界空间运动方向分别表达。
2. 空间解析必须明确参考系及采样时点，例如世界、角色局部、相机、支撑对象局部或指定自定义空间。运动器不自行读取相机或输入设备。
3. 相机相对移动应根据实际运动平面投影；投影方向退化时采用明确策略，不使用无效方向。
4. 本地输入可关联当时的参考系快照。网络预测、回滚和回放必须使用对应 Tick 的历史参考系，不得套用当前相机方向。
5. 区分位置、方向、位移、速度和旋转。键盘对角线归一，模拟摇杆可保留偏转幅度；死区、输入曲线和校准按项目及设备需求确定，设备适配只处理一次。
6. 输入值应具有明确单位、坐标空间、来源及有效期。共享只读快照不得泄漏可任意修改的权威存储。

### 2.5 行为决策与运动权限

1. 生命状态、运动模式、动作阶段和生效效果属于不同状态域。只有真正互斥且存在明确转换关系的状态域才采用状态机；不得将 Animator 状态等同于业务或物理状态。
2. 运动权限按能力分域判断，例如主动平面移动、跳跃启动、冲刺、主动转向、空中控制和主动垂直运动。不得以含义不清的全局 `CanMove` 替代所有能力。
3. 基础许可与有效限制默认按明确规则组合，限制交集可作为默认评估方式；特殊豁免必须来自明确业务规则。具体优先级和例外由项目决定。
4. 运动权限与运动数值修正分开。减速、加速、转向参数不等于能力许可。
5. Character Decision 组织判断；各能力所有者分别负责动作启动权限、持续权限及已接受动作的继续或中断。权限变化不自动中止全部已接受动作。
6. 击退、重力、平台、环境场和 Root Motion 等外部运动来源不应与主动移动权限混用。权限按对应模拟 Tick 和数据有效期判断。

## 03. 运动贡献与合成

### 3.1 Motion Producer

1. 主动移动、跳跃、冲刺、击退、冲量、移动平台、表面相对运动、环境场、Root Motion 等由其所属能力或系统产生贡献。
2. 每个生产者负责自身贡献的来源身份、生命周期、有效期、坐标空间、参数和失效条件。Composer 不替业务所有者管理贡献生命周期。
3. 生产者只提供运动贡献，不直接写入角色主体的最终运动状态。
4. 生产者可以是独立类型、现有能力中的方法或其他稳定协作边界；不强制为每一种贡献建立组件。

### 3.2 运动物理量与类型语义

运动数据必须保留原始物理量语义，不得用单一通用 `Vector3` 和枚举混合表达所有运动：

- 目标速度、速度变化、加速度；
- 力、冲量；
- 位移增量、目标姿态、旋转增量；
- 运动约束、运动模式或后端特定控制指令。

每项数据应按需要明确单位、坐标空间、参考点、模拟时间、来源身份和有效期。2D 与 3D 保持强类型空间语义；不为形式统一而强制共用 `Vector3` 或万能泛型接口。

### 3.3 运动通道与组合策略

1. 运动贡献按物理量及通道分类。平面主动运动、垂直运动、旋转、外部作用、支撑运动和表现来源不得在缺少契约时混合。
2. 基础组合能力包括叠加、覆盖、互斥和约束。每种策略必须声明作用范围及参与条件。
3. 组合前检查物理量、单位、坐标空间、时间域和通道兼容性；需要时先转换到同一模拟参考空间。
4. 不同来源的优先级由明确业务规则决定，不建立适用于所有项目的固定全局优先级表。
5. 持续作用力、一次性冲量、目标速度、位移增量和 Root Motion 增量具有各自生命周期；不得因进入同一计划而失去原始语义。
6. 速度上限、加速度限制等约束只作用于明确指定的贡献或通道，不自动限制所有外部运动。

### 3.4 主动运动目标与响应模型

1. 主动移动区分目标计算、响应模型和最终贡献输出。目标计算根据标准化意图及有效参数确定期望运动；响应模型计算加速、减速、制动、急停或反向响应；最终输出由生产者交给 Composer。
2. 不强制所有项目采用加速度、直接速度控制或物理受力模型。精确操控可评估目标速度和速度趋近；强调惯性或真实受力时可评估加速度、力或冲量。
3. 加速、减速、正常停止、急停和反向制动具有独立语义。正常停止与权限强制限制分开处理。
4. 计算层只接收显式输入和时间步，返回计算结果，不直接修改 Rigidbody、Transform 或权威业务状态。
5. 运动响应策略与具体运动后端保持独立。已接受的独立动作可以按其动作契约锁定参数或持续读取当前参数。

### 3.5 转向与朝向

1. 移动方向、瞄准方向、视角方向、目标方向和角色身体朝向可以独立。
2. 先解析朝向目标，再使用明确的转向响应策略。策略可按项目采用即时、限速、平滑或惯性方案。
3. 物理朝向、逻辑朝向和视觉朝向分别表达。改变 Rigidbody、Collider、挂点或物理坐标系的旋转由当前运动权威在所属时间域处理；仅改变模型或 Sprite 显示方向可由表现层处理。
4. 多种朝向需求通过明确规则解析，不允许多个组件直接竞争旋转写入。无有效朝向需求时采用项目明确策略，例如保持当前朝向。

### 3.6 属性、配置与修正

1. 设计配置、基础属性、属性修正、有效属性和当前运动计算参数分别表达。
2. 不将所有运动参数机械纳入通用属性系统。Buff、装备和其他效果通过明确修正契约影响其负责的有效属性。
3. 效果结束时移除自身修正，不通过恢复历史数值覆盖其他期间发生的修改。
4. 连续运动默认使用当前模拟 Tick 的有效参数；已启动动作按其参数生命周期契约决定锁定或更新。
5. 本规范不规定通用属性叠加公式，不强制建立 AttributeSystem 或 BuffSystem。

### 3.7 Motion Composer 与 MotionSubmissionPlan

1. Motion Composer 按当前模拟 Tick 收集仍然有效的贡献，检查兼容性和必要后端能力，并构建类型化提交计划。
2. `MotionSubmissionPlan` 表示每个角色、每个模拟 Tick 的最终只读提交快照，不是长期状态容器，也不是跨 Tick 命令队列。
3. 计划可按契约包含当前 Tick 控制指令、持续运动贡献、一次性运动指令及运动约束。具体字段和类型按项目需求确定。
4. 构建阶段可以使用可变工作数据；提交阶段必须形成稳定快照。底层集合、缓冲区和引用的所有权及复用时机必须明确。
5. 计划提交后不得因工作缓冲区复用而被修改。历史模拟数据由合法历史所有者保存，不由普通计划长期持有。
6. 传送、出生定位、复位等离散位置变化使用独立操作契约，不混入普通连续运动贡献或普通 MotionSubmissionPlan。

### 3.8 身份、时间与消费确认

1. 按实际追踪需求区分 `SourceId`、`ContributionId`、`CommandId` 和可选 `SampleId`；不要求所有数据同时携带全部标识。
2. 模拟身份优先使用 `SimulationDomainId + TickId`，`DeltaTime` 表示该步时间长度。浮点时间戳不承担唯一模拟身份职责。
3. 明确世界、角色局部、支撑局部及指定参考空间。Composer 在合成前将兼容贡献转换到统一模拟参考空间。
4. 一次性运动指令只有在后端实际接受并完成提交交接后才确认消费。拒绝或未接受不得清除仍有效的指令；下一步按原身份和有效期重建计划，不重复提交旧计划。
5. 已接受指令与实际模拟结果分开表达。提交成功不代表角色一定产生预期位移。
6. 指令消费状态属于对应模拟历史；回滚时按历史恢复。对象池租用、角色实例和运动生命周期必须隔离，禁止旧指令污染新生命周期。

## 04. 运动执行与后端

### 4.1 三个独立架构维度

必须区分：

1. **Movement Producer / Driver**：谁产生运动需求。
2. **Movement Backend**：谁实际执行运动、碰撞或导航位置更新。
3. **Simulation Authority / Time Domain**：谁拥有该模拟实例的权威，以及按照什么时间线推进。

Root Motion 通常是运动来源，不天然是最终运动后端。NavMeshAgent 可以负责路径，也可以在特定方案中拥有位置权威；两种模式必须明确。网络预测副本与服务器权威实例分别拥有自己的模拟上下文。

### 4.2 后端选型

1. 后端选型以实际物理交互、控制精度、碰撞需求、外部作用、网络及维护成本为依据。
2. Dynamic Rigidbody / Rigidbody2D 适用于需要真实动力学和物理交互的角色。
3. Kinematic Rigidbody / Rigidbody2D 适用于代码控制目标、同时需要相应物理系统交互的角色。
4. CharacterController 适用于其胶囊碰撞和显式移动契约能够满足的 3D 角色。
5. Custom Kinematic 仅在特殊运动、碰撞、确定性或模拟需求明确且项目能够承担检测和求解成本时采用，不作为默认替代。
6. 不同角色可以使用不同后端。同一角色可以在明确生命周期阶段切换，但必须完成唯一权威交接及状态传递。
7. 已有项目优先沿用稳定后端，不得仅因个人偏好替换 Rigidbody、CharacterController、导航或网络框架。

### 4.3 Backend Capability Contract

后端能力可按以下类别描述：

- 运动提交能力；
- 运动状态反馈能力；
- 与其他运动来源的集成能力；
- 特殊操作能力，例如重定位、暂停恢复和后端交接。

支持程度明确区分 Native、Adapted 和 Unsupported。适配能力必须说明与原生语义的差异、限制及误差。所有后端只需满足必要核心能力，其他能力按需扩展；不建立包含所有可选功能的巨型接口。

Composer 和 Adapter 在提交前检查本次计划所需能力。缺少必要能力时返回明确结果，不得静默忽略不支持的指令，也不得擅自改变为另一种行为。

### 4.4 核心后端协作契约

逻辑上需要表达：

1. 后端能力描述；
2. 当前 Tick 的运动计划提交；
3. 已完成模拟后的权威运动状态读取。

核心接口不必包含所有碰撞、支撑、速度和离散操作。特殊能力按需通过明确扩展契约提供。2D 与 3D 使用适合各自空间的强类型接口，共享非空间身份、时间、结果和生命周期语义。

### 4.5 Character Motor 与 Backend Adapter

1. Character Motor 组织当前运动提交、特殊重定位、后端交接及状态读取，是游戏逻辑侧唯一运动提交入口。
2. Backend Adapter 将共享提交契约转换为具体后端 API，报告实际能力和结果；不得隐藏语义不兼容或静默吞掉操作。
3. Dynamic Rigidbody 的正常碰撞由物理系统求解，Motor 不重复执行同一次碰撞响应。
4. CharacterController 和 Custom Kinematic 的位移、重力、碰撞与状态更新遵循其自身模拟流程；不能假定 Unity 会自动提供 Dynamic Rigidbody 的所有行为。
5. 后端可拥有多个内部物理对象，例如 Ragdoll 的多个 Rigidbody，但对 Character Motor 暴露一个逻辑后端及明确的角色级参考状态。
6. 使用 NavMeshAgent 时，必须明确 Agent 内部模拟位置与 Transform 的同步权威。`updatePosition` 控制两者是否同步；关闭时由其他运动后端或脚本驱动 Transform 的方案必须明确如何同步 Agent 的 `nextPosition`。离散重定位应使用适合导航契约的操作并检查结果，例如 `Warp` 的布尔返回值；不得仅修改 Transform 就认定导航位置已经成功更新。

### 4.6 提交结果与实际运动快照

- `MovementSubmissionResult` 表达计划或其中指令是否被后端接受、拒绝或发生其他提交结果。若允许部分接受，必须逐项表达，不得将整份计划简单标为全部成功。
- `MovementStateSnapshot` 表达已经完成模拟后的实际状态，例如权威位置、旋转、速度、接触、支撑及对应模拟域和 Tick。其内容按后端能力提供。
- 提交接受不代表模拟完成；模拟完成也不代表实现了原始期望目标。碰撞阻挡、外部作用和后端约束都可能使实际结果不同。
- 初始状态、旧快照、预测状态和视觉插值姿态不得冒充当前已完成模拟的权威快照。

### 4.7 时间域与 Unity 生命周期

1. `Update`、`FixedUpdate` 和 `LateUpdate` 不是一一对应关系。一个渲染帧内可能执行零次、一次或多次固定更新，不得假设每次 Update 后必定紧跟一次 FixedUpdate。
2. 状态应在其所属时间域更新：动态输入采样和普通表现通常使用项目既有动态更新阶段；Rigidbody / Rigidbody2D 物理状态在对应物理步处理；依赖最终显示姿态的普通相机通常在 LateUpdate 或项目相机框架指定阶段处理。
3. 逻辑名称不决定更新时间域。业务逻辑若修改物理状态，应遵循物理模拟阶段；若修改网络 Tick、显示状态或普通业务状态，则遵循对应时间域。
4. Rigidbody 运动所需的接地、墙体、斜坡和碰撞查询默认与对应物理运动处于同一物理时间域；表现层读取已缓存结果，不重复建立冲突判定。
5. 自行积分时使用所属时间域的实际步长。FixedUpdate 中 `Time.deltaTime` 对应固定时间步，但纯计算和自定义模拟优先由调度入口显式提供 DeltaTime。速度属性表达每秒速度，不再次乘步长；由速度计算位移或由加速度积分速度时才按实际步长计算。
6. 不得未经确认修改 `Time.fixedDeltaTime`、Physics / Physics2D Simulation Mode、Input System Update Mode、Animator Update Mode、目标帧率或其他全局设置。集中调度、自定义 PlayerLoop 和手动物理属于按需方案，不默认引入。
7. 同一步的输入读取、权限判断、贡献收集、合成、提交及结果采集必须有明确顺序。默认由角色级统一入口组织；若采用多个入口，必须具有可验证调度契约，不得依赖不同组件 FixedUpdate 的默认执行顺序。
8. 物理模拟完成后才能将该步结果作为已完成模拟状态。普通固定更新可以读取最近完成步的状态，不得提前将本步提交结果冒充本步最终物理结果。手动 `Physics.Simulate` 不自动调用 FixedUpdate，需显式组织计算、提交、模拟和采集。

### 4.8 Rigidbody / Rigidbody2D

1. Dynamic Rigidbody 的物理状态默认在对应物理模拟阶段组织，输入按项目输入模块的既有阶段采样并缓存。
2. 力、冲量、扭矩、速度及旋转写入必须位于与后端一致的模拟阶段，并明确各来源拥有的分量，避免覆盖重力、击退、平台或其他贡献。
3. 直接设置每秒速度不乘时间步；自行积分位移或加速度时使用所选模拟时间步。`AddForce` 等 API 按其 ForceMode 语义处理，不重复手动积分。
4. 不将 `Transform.position` 或 `Transform.rotation` 作为带 Rigidbody 角色的普通移动通道。出生、传送、复位等离散操作按后端专用契约处理。对 3D Rigidbody，连续运动通常使用符合其动力学/运动学契约的速度、力或 MovePosition/MoveRotation；离散瞬移应使用 Rigidbody.position / rotation 等后端适用接口，而不是将 MovePosition 当作瞬移。2D 后端使用对应 Rigidbody2D API，不机械照搬 3D 接口。
5. Kinematic Rigidbody 仍受物理模拟时间和 API 语义约束。依赖 Unity 物理时，通常在相应物理步提交最终目标；不得假设同一物理步多次目标提交会分别推进完整运动。 对 `Rigidbody2D.MovePosition` 尤其要注意：目标在下一次物理更新中应用，重复调用而未经过物理更新时最后一次调用会覆盖前次目标；其移动速度存在固定限制，长距离短时间移动可能无法到达目标，不应作为任意距离瞬移接口。
6. Kinematic 不自动接受 Dynamic Rigidbody 的重力、力和碰撞冲量；所需行为由当前运动器明确提供。
7. `Rigidbody` 与 `Rigidbody2D` 的 API、速度维度及角速度单位不同，必须按项目 Unity 版本使用正确接口，不混用 2D/3D 物理量语义。Unity 3D Rigidbody 的角速度为 Vector3，单位 rad/s；Rigidbody2D 的角速度为单个 float，单位 deg/s。

### 4.9 CharacterController 与 Custom Kinematic

1. Unity `CharacterController.Move` 接收本次调用位移，不自动施加重力。速度积分、跳跃、重力和垂直位移由运动逻辑明确维护。
2. CharacterController 可以在 `Update` 或项目既有角色 Tick 主动移动，但输入、计算、Move、碰撞结果和状态更新必须构成一致的模拟流程。
3. Custom Kinematic 可以使用 Cast、Sweep、Overlap、Penetration 等机制处理空间约束；必须承担项目实际需要的地面、墙体、斜坡、台阶、穿透、移动平台和高速检测。
4. 只有明确采用自定义运动学并由其拥有位置权威时，才允许通过自定义位置状态或 Transform 更新角色主体；不得将直接修改 Transform 当作绕过现有物理问题的临时方案。
5. 自定义固定 Tick 用于需要明确模拟时间线的网络、回滚或重演方案；渲染表现独立读取或插值。纯状态回放不因此强制建立自定义模拟 Tick。

## 05. 碰撞、空间运动与环境

### 5.1 碰撞职责分离

碰撞检测、碰撞响应、支撑评估和运动反馈具有不同语义。可以由一个后端或多个协作能力实现，不要求机械建立四个独立组件。

- Collision Detection：发现当前空间关系或预测运动路径上的潜在阻挡。
- Contact Resolution：处理实际运动约束、碰撞求解或位移修正。
- Support Evaluation：判断接触是否构成有效支撑。
- Collision Feedback：提供后端已经确认的接触、碰撞和相关状态。

查询结果、物理接触和支撑关系不得混为一谈。

### 5.2 空间查询

按实际目的选择 Raycast、SphereCast、CapsuleCast、其他 Cast/Sweep、Overlap 和 Penetration 查询。不同查询不能互相替代：Cast 主要检查沿路径的潜在碰撞，Overlap 检查指定姿态的空间重叠，Penetration/Distance 类能力用于分析碰撞体重叠、最小分离方向或距离。Cast 通常不替代初始姿态重叠检查。

2D 与 3D 必须使用各自物理系统的强类型查询 API、过滤参数和结果类型，例如 `Physics.*` / `Collider` / `RaycastHit` 与 `Physics2D.*` / `Collider2D` / `RaycastHit2D`。不得将 3D 查询 API 直接套用于 2D，也不得假定两套 API 的参数、过滤和结果语义完全一致。

查询必须明确形状、位置、方向、距离、LayerMask 或 ContactFilter、Trigger 规则、自身碰撞体过滤、返回完整性和查询所属时间点。低分配固定缓冲区查询时，必须识别容量不足及结果可能不完整的情况，不得静默遗漏应处理对象。

`Physics.ComputePenetration` 是 3D 物理 API，其参与碰撞体形状有明确限制：至少一个 Collider 必须为 Box、Sphere、Capsule 或凸 MeshCollider，另一个可以为其他类型。2D 物理应使用对应的 Collider2D / Physics2D 距离、重叠及接触能力表达，不得假设存在语义完全相同的 `Physics2D.ComputePenetration`。具体 API 和版本限制应在实现前核对；不得将单次查询结果宣称为已解决多个重叠体的完整修复方案。

### 5.3 接触、地面候选与支撑关系

1. **Contact** 表示后端或查询发现接触事实；**Ground Candidate** 表示满足潜在地面条件的接触；**Support Relationship** 表示已确认的有效支撑关系。
2. 墙面、天花板、不可行走斜坡或短暂接触不自动构成支撑。
3. Grounded / Airborne 等运动模式由 Movement State Owner 根据后端实际接触和支撑反馈维护，不根据输入、动画、期望位置或单一速度值伪造。
4. 支撑关系按需要维护支撑对象身份、局部锚点、参考空间及对应模拟 Tick。支撑对象移动和旋转必须在明确参考系中表达。
5. 移动平台的支撑运动传递、离台速度继承和表面相对运动是独立能力。Dynamic Rigidbody 优先利用实际物理交互，显式运动后端可根据平台姿态变化计算支撑位移；避免重复叠加已由物理传递的运动。
6. 离开平台后的速度继承按明确策略决定，可选择世界速度、支撑点速度的全部或指定分量，或不继承。不能继续保留旧支撑关系。
7. Transform Parenting 不作为通用默认平台方案。

### 5.4 地面、空中与运动模式交接

地面和空中共享基础运动架构，可采用不同响应策略。平面主动运动与垂直运动分别计算和交接，避免空中控制覆盖跳跃、重力或外部运动。

离地和落地时依据实际支撑事实转换运动模式，按策略保留或转移速度；不得无条件清零全部速度，也不得将所有实际速度错误归入主动移动。

### 5.5 墙体、斜坡与台阶

1. 墙体阻挡应约束穿透方向，并在后端语义允许时保留合理切向运动。不得因撞墙而无条件清除击退、重力或其他无关贡献。
2. 斜坡资格应根据接触法线、角色有效 Up 方向、坡度条件及支撑策略综合判断，不固定使用世界 Y 分量阈值。可使用法线与 Up 方向夹角表达坡度。
3. 上坡、下坡和不可行走斜坡分别处理。角色 Up 方向可因 2D、3D 或自定义重力而不同。
4. 台阶跨越属于独立能力。CharacterController 优先评估其 `stepOffset`、`slopeLimit` 等现有能力；Custom Kinematic 需要检查前方障碍、上方空间、向上和向前候选移动、下方支撑及最终落点。
5. 不为所有后端强制建立同一台阶求解器，不机械复制 Unity 已提供的能力。

### 5.6 穿透修正

区分初始姿态重叠、正常物理接触、数值误差、运动中产生的穿透和离散重定位导致的异常重叠。

- Dynamic Rigidbody：优先由物理求解器处理正常接触和约束。
- CharacterController：使用其碰撞约束及已配置的重叠恢复能力。Unity 2022.3 的 `enableOverlapRecovery` 用于将发生重叠的 CharacterController 从静态对象中推出，不应假设它能处理所有动态对象或替代通用落点验证。
- Custom Kinematic：由自定义控制器承担必要的穿透检测、修正及未解决结果表达。
- 出生、传送、复位：使用独立 Repositioning Contract，不与普通连续碰撞响应混淆。

自动推离、安全点搜索、迭代上限、最大修正距离和其他兜底行为必须有明确需求或取得授权；不得因“增强健壮性”擅自增加新的拦截或玩法限制。

### 5.7 高速运动与连续碰撞

高速运动存在离散模拟步之间漏检碰撞的风险。根据实际速度、碰撞体厚度、角运动和玩法风险，评估 Rigidbody CCD、Sweep/Cast 或自定义连续检测。

Rigidbody 的 Discrete、Sweep-based CCD 和 Speculative CCD 有不同成本和适用限制。不得为所有角色默认启用最高成本模式，也不得假设 Rigidbody CCD 会替 Custom Kinematic 处理全部路径碰撞。提高模拟频率、CCD、渲染插值和显式 Sweep 解决不同问题，不能互相替代。

### 5.8 环境场与表面运动

1. 支撑平台运动、表面相对运动、环境场作用、介质运动和环境约束是不同能力。
2. 传送带等表面运动不等同于 Support Relationship；角色可以受表面运动影响而不被视为由平台支撑。
3. 风力、水流、局部引力等通过明确作用范围、参考空间、有效期和贡献语义提供。
4. 多个环境场重叠时必须有明确组合规则，不建立无依据的全局固定优先级。
5. 局部重力不得通过修改场景级全局 `Physics.gravity` 实现单角色效果；应由明确的重力所有者和后端适配处理，并避免重复应用内置重力。
6. 环境区域提供有效关系，Motion Composer 合成，Character Motor 统一提交。

## 06. 动画、表现与相机

### 6.1 表现职责与状态映射

表现层将游戏事实转换为 Animator 参数、动作请求、模型或 Sprite 朝向、音效、特效和 UI。它可以读取：

- Input Intent：用于即时视觉预期、瞄准或方向反馈；
- Character Decision：用于展示已经接受的动作和动作阶段；
- MovementStateSnapshot：用于展示实际速度、接触、支撑、上升、下落和碰撞结果；
- Presentation State：用于动画混合、视觉权重和镜头表现。

表现层不得仅凭原始输入或 Animator State 裁决命中、落地、真正起跳、死亡、技能成功或其他业务事实。动作请求、动作接受、动作开始、完成和中断应按所属业务契约区分。

### 6.2 Simulation Pose、Render Pose 与 Visual Pose

逻辑上区分：

1. **Simulation Pose**：运动后端维护的权威模拟姿态。
2. **Render Pose**：物理插值、网络插值或其他显示处理得到的渲染参考姿态。
3. **Visual Pose**：Animator、骨骼、IK 和程序化表现修正后的模型姿态。

三者可以位于不同层级，也可以由现有结构实现；不要求机械创建三个 GameObject。视觉偏移和骨骼姿态可以偏离物理根节点，但不能冒充实际运动结果或写回权威主体。

### 6.3 Root Motion

1. Root Motion 是独立 Motion Producer，不是默认运动执行权威。
2. `OnAnimatorMove` 默认负责捕获和交付动画位移、旋转增量，不直接写入 Rigidbody 或权威 Transform。
3. 样本应按需要表达坐标空间、采样区间、时间域、动作来源及消费身份；每份增量只消费一次。
4. Root Motion 与主动移动、击退等贡献通过 Motion Composer 和 Character Motor 统一处理，按明确通道规则叠加、覆盖、互斥或约束。
5. 物理驱动 Rigidbody 且依赖物理同步 Root Motion 时，默认评估 Animate Physics；已有项目沿用有效 Animator 设置，不因本规范擅自修改项目配置。
6. 为使用本步最新 Root Motion，必须有明确的动画求值后、物理模拟前协调阶段。不能假设普通 FixedUpdate 回调天然位于 Animator 求值之后，也不能依赖多个组件的默认顺序。
7. Normal Animator 模式可以作为项目方案，但必须明确样本缓存、时间映射、重复消费、过期、延迟及与物理 Tick 的关系；不得将渲染帧增量直接当作一个 FixedUpdate 位移。
8. Root Motion 的接受和失效由对应 Gameplay Action Owner 决定，不根据 Animator State 名称推断。动作中断后默认停止接收该动作后续样本；已产生但未消费的样本按采样时间和契约判断，已提交样本不得重复执行。
9. 默认处理 Animator 整体运动增量。若需精确分离混合动画中不同来源的运动贡献，动画图和数据接口必须支持，不假设 `deltaPosition` 自动分离各状态贡献。
10. Animator 剔除、禁用、重绑定、对象池复用及后端交接时，应管理旧样本有效期。不得在交接后让普通 Animator 覆盖由 Ragdoll 控制的骨骼。

### 6.4 Animator 更新与动画事件

1. Animator 默认沿用项目已有 Update Mode。Normal、Animate Physics、Unscaled Time 适用场景不同，不要求所有 Animator 使用同一模式。
2. 需要与 Rigidbody 物理模拟同步的 Root Motion 可默认评估 Animate Physics；普通纯表现动画可以使用 Normal。Unscaled Time 仅用于确实需要忽略游戏时间缩放的表现。
3. `OnAnimatorMove`、`OnAnimatorIK` 及动画求值顺序必须按项目 Unity 版本核对。若使用 `OnAnimatorMove`，不能假设 `Animator.applyRootMotion` 的运行时切换仍按无回调模式工作；运行时修改该属性可能触发 Animator 重新初始化。
4. 动画事件可以提供动作时间信号，例如攻击进入挥砍阶段、脚步到达落脚帧、死亡动作到达 Ragdoll 交接点；不得直接裁决伤害、拾取、技能成功或运动权威。
5. 动画 Trigger、音效和一次性特效不得因每个 FixedUpdate 重复触发。表现事件应按状态变化或动作事件契约消费。

### 6.5 IK 与程序化表现

Foot IK、Aim IK、Hand IK、Procedural Lean 等属于表现修正能力。它们可以读取有效支撑、瞄准方向、武器或交互目标、实际速度和加速度，但只修改其负责的骨骼或视觉状态。

Foot IK 使脚部贴合地面，不代表角色已经 Grounded；Aim IK 改变上半身姿态，不代表角色物理朝向已改变；程序化倾斜不应写回权威运动速度。

### 6.6 物理插值与显示连续性

Rigidbody Interpolation、Extrapolation 和 None 根据实际抖动、延迟和碰撞行为评估，不机械统一启用。Interpolation 改善物理姿态在渲染帧之间的显示连续性，但会引入显示滞后；Extrapolation 可能在碰撞和外力变化时过冲。它们不提高物理模拟频率，也不能修复输入丢失、调用顺序或运动权威错误。

传送、复活和后端交接等空间不连续操作成功后，应按此前历史失效契约重置或重建插值历史，避免显示旧位置到新位置的错误连续运动。

### 6.7 相机跟随

1. Camera Target 与 Camera Controller 在职责上区分。Target 提供稳定的观察位置、朝向和偏移参考；Controller 负责跟随、阻尼、构图、限制及镜头效果。
2. 默认跟随稳定的显示参考点，不直接追逐所有骨骼或武器挂点。具体目标由玩法和相机设计决定。
3. 普通脚本相机默认在 `LateUpdate` 读取人物最终显示姿态；使用 Cinemachine 或项目自定义相机框架时，遵循其既有更新配置，不新增并行跟随逻辑。
4. 统一检查 Rigidbody 插值、网络插值、动画显示姿态及相机更新时序。不得同时对同一段位移进行多层无依据平滑。
5. Camera Shake、FOV、Offset、Recoil 和 Cinematic Blend 属于镜头表现，不直接修改角色运动状态或充当受击事实。

### 6.8 Animator 剔除与表现有效性

AnimatorCullingMode 按对象用途选择，并区分具体模式。Unity 2022.3 的 `CullUpdateTransforms` 在 Renderer 不可见时会禁用 Retarget、IK 和 Transform 写入，但状态机及 Root Motion 仍会求值并继续触发 `OnAnimatorMove`；`CullCompletely` 则会完全停止 Animator 更新。对 Root Motion 仍是有效运动来源的角色，不能使用会令所需 Root Motion 样本停止产生的剔除模式，除非另有明确模拟来源或停用契约。纯表现对象可按实际需求减少动画更新。不得将动画剔除造成的样本缺失误判为正常运动结果。

## 07. 运动生命周期与恢复

### 7.1 生命周期模型

至少区分以下生命周期：

- Character Instance：Unity 对象实例本身；
- Pool Lease：一次对象池租用；
- Movement Lifecycle：一轮有效运动运行周期；
- Control Session：一次有效控制关系；
- Scene Scope：场景及其局部依赖范围。

它们相互关联但不等同。死亡可以结束一轮运动能力而不结束租用；对象池归还结束 Lease 而不必销毁实例；跨场景对象可以保留实例和租用，但旧场景依赖仍然失效。

### 7.2 初始化与就绪

1. 初始化由明确所有者组织，区分实例级初始化和每次租用/运行周期初始化。
2. `Awake` 适合实例自身稳定准备；`OnEnable` 只表示 Unity 活动状态变化，不自动代表依赖、业务数据或运动后端已准备完成，也不自动授予运动权威。
3. 推荐顺序为：运行数据注入 → 依赖装配 → 后端准备 → 能力检查 → 建立 `InitialMovementState` → 授予唯一权威 → Movement Ready。
4. 未就绪时不得正常消费运动输入或提交运动。异步准备、失败和等待状态应有明确所有者及结果。
5. 初始接地必须有真实支撑依据，不根据出生点看似位于地面就伪造 Grounded。

### 7.3 后端交接

1. 新后端先准备并验证所需能力，再在明确模拟边界取得权威。
2. 交接状态优先取最后一个已完成模拟 Tick 的真实状态，包含需要传递的位置、旋转、线速度、角速度、参考系和时间域。
3. 交接时停止旧后端继续接收新提交，按契约处理已接受但未完成的指令；旧后端释放权威后，新后端才取得权威。
4. 新后端必须按自身语义重建内部状态、接触和支撑。新模拟完成后才产生新快照。
5. 交接前失败，若旧后端仍然有效则保留其权威；交接后失败，进入已定义的安全恢复路径。只有恢复方案明确、旧后端仍可重新准备且再次交接条件成立时，才允许恢复旧后端；不得假定可以无条件回滚，也不得形成双重权威。
6. `MotionTransferPolicy` 按需支持保留、重置、设置或继承指定运动分量。线速度、角速度及支撑相对运动分别声明，避免重复继承平台或冲量效果。

### 7.4 出生、传送、复位与异常恢复

1. 区分 Spawn、Teleport、Reset/Respawn 和 Recovery。首次出生使用 `InitialMovementState`；运行期间离散位置变化使用独立 `Character Repositioning Contract`，不进入普通 MotionSubmissionPlan。
2. Character Motor 统一协调重定位，Backend Adapter 使用当前后端相符的定位能力。执行时机遵循后端模拟时间域，不强制所有后端使用 FixedUpdate。
3. 速度处理复用 `MotionTransferPolicy`，线速度与角速度分别声明。普通 Teleport 由业务明确保留、清除、设置或继承的分量；复活默认清除旧运动；异常恢复只使用可信状态。保留速度不自动保留旧支撑、冲量或动画样本。
4. 普通传送默认依据实际碰撞形状、空间和过滤规则检查目标。无效目标默认拒绝；安全点搜索、自动替换目标、局部穿透修正等需要显式策略和授权。不得将通用设计确认解释为可以给已有项目擅自新增拦截。
5. 重定位成功后，使旧位置差分、失效 Root Motion、旧运动计划、插值历史及不再有效的接触和支撑关系失效或重建。传送距离不得计入普通速度。新接地必须有新事实。
6. `RepositionResult` 表达操作结果、实际应用姿态（后端可确认时）、调整情况及失败原因。后续有效模拟完成后再产生新的 `MovementStateSnapshot`。不得静默换目标、用旧快照冒充新状态或重复提交。

### 7.5 死亡与运动模拟生命周期

1. 死亡业务状态、动作执行状态、运动后端状态和运动权限状态分别维护。死亡不自动等于停止物理模拟或结束对象租用。
2. 死亡后默认禁止正常主动运动能力；重力、已有惯性、外部物理作用及已接受动作按各自契约判断是否继续。
3. 已接受死亡动作由 Gameplay Action Owner 决定继续或中断。Ragdoll 是否启用及何时交接由动作所有者决定；Character Motor 组织实际交接。
4. 支持立即 Ragdoll、死亡动作后 Ragdoll 和纯动画死亡。不是所有角色都必须使用 Ragdoll。
5. 动画事件只提供交接信号，不直接操作 Rigidbody 或授予运动权威。
6. Ragdoll 作为逻辑上的 Composite Movement Backend。准备完成后，在明确模拟边界交接；同一时刻不得由 Animator 与 Ragdoll 同时控制相同骨骼或主体运动。
7. 交接截止点之后，旧 Animator 不得覆盖 Ragdoll 控制的骨骼。Root Motion 样本按动作生命周期、采样时间和已消费状态处理，不能重复或误删有效尾样本。

### 7.6 Ragdoll 姿态与速度交接

1. 区分 `Root Simulation Pose`、`Animation Pose Snapshot` 和 `Ragdoll Initial State`。根模拟姿态、动画求值后的骨骼姿态及新物理刚体初始状态不是同一数据，必须具有明确时间映射。
2. 骨骼与 Rigidbody 使用明确映射。Humanoid 可使用对应人体骨骼映射；Generic Rig 使用项目装配的明确引用，不依赖全局扫描、反射或名称猜测。
3. 动画驱动阶段可采用 Kinematic Staging；姿态准备完成后，在模拟边界统一初始化各刚体并切换到动态模拟。连接 Joint 的刚体应遵守 Unity 对物理位置、旋转和 Transform 同步的限制。
4. 默认继承合理整体运动。对每个 Ragdoll 刚体质心，可根据角色参考点的线速度和角速度计算整体运动速度场：

   `v_i = v_r + ω_r × (p_i - p_r)`

   其中 `v_r` 必须是参考点 `p_r` 处的速度，`p_i` 为对应刚体世界质心。若使用 Rigidbody 的点速度，应按其实际参考点和角速度语义读取，不能将任意质心线速度误当作根节点原点速度。
5. 默认角速度继承整体角速度。骨骼相对动画速度是可选扩展，需要历史采样并扣除已包含的根运动，避免重复叠加。
6. 交接时已经反映在可信实际速度中的受击冲量不得再次施加。已接受但尚未完成模拟的指令按原所有权及时间域契约处理，不假装已经生效。
7. Composite Backend 应提供明确的角色级参考刚体或参考姿态，避免多个骨骼刚体同时被误认为角色根节点。

### 7.7 死亡期间输入与运动贡献失效

1. 死亡期间按所有权、有效期和运动通道分别处理，不统一清空所有物理状态。
2. 正常主动运动贡献默认停止产生；已有实际速度及外部物理作用独立处理。击退、持续力、重力、平台和环境贡献由其生产者及后端判断有效性。
3. Control Session 默认保留；清除旧运动连续输入及未消费普通运动请求。死亡期间普通运动输入不积累为复活后的待执行请求；菜单、观战和复活交互等输入范围按其自身契约处理。
4. 建立死亡前后的输入有效期边界，防止同一控制会话中的迟到输入污染复活状态。可复用已有生命周期身份或版本，不强制所有项目新增全局 GenerationId。
5. 区分运动指令 Produced、Planned、Accepted 和 Simulated。已接受不等于已完成物理求解；已模拟结果保留真实效果，不重复提交。
6. Root Motion、持续贡献、支撑关系、动作及事件由各自所有者失效；Character Motor 统一组织提交和后端交接。

### 7.8 复活与运动后端重建

1. Respawn 是独立运动生命周期恢复流程，不等同首次 Spawn，也不只是将业务 `isDead` 改为 false。
2. 复活业务所有者提供目标位置和业务恢复数据；运动系统不负责恢复生命值、装备、技能、Buff 等其他业务状态。
3. 复活沿用 Repositioning Contract。默认重置上一轮运动状态；检查点只恢复明确记录的数据。不能从 Ragdoll 当前姿态或旧平台关系自动继承。
4. 退出 Ragdoll 时处理全部骨骼刚体、速度、角速度、碰撞和未完成指令。不能只清理根节点 Rigidbody。
5. 骨骼恢复到明确参考姿态；Animator 按项目原有更新契约重新取得表现控制。`Animator.Rebind()` 不是通用 Ragdoll 姿态复位 API，也不是所有复活流程的必经步骤。
6. 正常碰撞体、运动后端、导航位置和支撑状态按具体后端契约恢复。旧接触和支撑失效，新的 Grounded 必须由实际结果确认。
7. 新后端取得权威并建立有效运动状态后，才允许重新授予正常运动权限。Control Session 默认保留，输入从中立状态重新开始；重新采集当前有效输入。
8. 复活位置无效、Ragdoll 退出失败、骨骼恢复失败、碰撞体无法恢复或后端初始化失败时，明确报告结果，不伪造 MovementReady，不擅自重试或寻找替代位置。

### 7.9 生命周期异常与状态一致性

1. 生命业务状态、动作执行状态、运动后端状态和运动权限状态独立维护。
2. 死亡和复活形成明确 Movement Lifecycle 边界。角色实例、租用身份、控制会话、后端身份及模拟时间身份分别表达；不要求所有数据重复携带全部 ID。
3. 后端交接前失败按旧权威仍有效处理；交接后失败进入既定恢复路径或安全无权威状态。
4. 重复死亡、重复复活及复活过程中再次死亡，按业务事实和转换有效性处理。防止同一个已确认转换重复执行，不等于擅自拒绝所有重复业务请求。
5. 异步回调、Root Motion、输入、运动计划及物理结果在实际应用前检查所属对象、租用/运动生命周期、后端身份、模拟时间域和数据有效期。
6. 事件回调不得绕过 System、Character Motor 和既有状态所有权边界。取消等待不等于外部业务效果自动撤销。
7. `MovementReady` 只表示运动层具备有效权威和状态反馈能力，不代表业务复活成功、接地或所有动作权限开放。

### 7.10 全局暂停、局部暂停与运动恢复

1. 区分全局游戏模拟暂停、控制输入暂停、局部运动权限限制、单角色完全冻结及应用挂起等不同语义。它们不是同一种状态，不得用一个全局暂停布尔值替代。
2. 全局时间由明确的项目级时间所有者管理。普通 Unity 全局暂停可采用项目既有 `Time.timeScale` 策略；恢复时必须恢复原有时间策略，不得无条件设置为 1，也不得将 `Time.fixedDeltaTime` 设置为 0。
3. 眩晕、定身等局部限制只影响对应运动能力；重力、击退、平台和其他外部作用按各自契约处理。需要完全冻结单个角色时，应明确其后端模拟、碰撞和恢复行为。
4. 暂停期间输入会话可以保留，但无效连续输入应按来源和暂停语义处理；普通待处理游戏请求默认失效，除非项目明确允许跨暂停。恢复时重新采样当前有效连续输入。菜单、观战和已接受动作按其所属生命周期处理。
5. 已提交的运动指令不得在恢复时重复提交。暂停期间不默认接收普通 Root Motion 样本，也不在恢复后补播暂停期间的运动增量。
6. 自定义模拟 Tick、手动物理、网络预测及回放必须定义各自暂停和恢复契约，不能假定 `Time.timeScale` 自动暂停所有自定义时钟或外部模拟。 `Time.fixedDeltaTime` 表示游戏时间中的固定步长，Unity 不会自动按 `Time.timeScale` 调整其数值；若项目选择随 TimeScale 调整固定步长以维持特定现实时间更新频率，必须由全局时间所有者统一管理并恢复原值，不由人物或单个运动后端各自修改。
7. 多个暂停原因并存时，应由合法时间所有者按明确状态维护恢复条件；解除一个原因不代表其他暂停原因同时解除。恢复前重新检查运动权威、控制权、权限、后端状态及当前有效输入。

### 7.11 暂时禁用与恢复

1. 区分单个 MonoBehaviour 禁用、GameObject 暂时禁用和对象池归还。`OnDisable` 是 Unity 生命周期回调，不代表业务取消、租用结束或完整重置。
2. 暂时禁用不结束 Character Instance、Pool Lease、Control Session 或 Movement Lifecycle，不自动清空全部业务和运动状态。
3. 禁用单个 Motor 脚本不意味着 Rigidbody、Collider 或其他组件自动停止。若需要冻结完整角色，必须明确处理运动后端、碰撞和外部作用。
4. 暂停期间不补算停用期间的普通模拟。输入、Root Motion、异步任务和运动贡献按各自时间域及有效期处理，不无限积累。
5. 重新激活时重新确认后端、碰撞、支撑和数据有效性。`OnEnable` 不自动授予运动权威；完成必要恢复后再进入 MovementReady。

### 7.12 对象池归还与重新租用

1. 对象池归还结束 Pool Lease，不必销毁 Character Instance。对象池通用职责、容量、资源所有权和池化实现由《对象池与实例复用规范》主定义；本节只定义人物运动专项要求。
2. 推荐归还顺序：归还请求 → 进入 Releasing 并撤销旧 Lease 的新提交资格 → 撤销本次控制关系 → 各 Producer 结束本次租用贡献 → 按任务所有权处理异步执行及已接受物理指令 → Motor 停止新提交并退出后端 → 清理输入、Root Motion、运动计划、接触和支撑历史 → 组件清理自身租用状态 → 按池契约停用 → 清理完成后进入 Available。
3. PoolManager 负责租用流程和可用性，不成为直接操纵所有人物内部状态的万能清理器。Input、Producer、Motor、Backend、事件订阅者和异步任务所有者清理各自状态。
4. 不要求等待所有异步任务全部结束才能归还。旧 Lease 先失效，任务所有者保证迟到结果不能污染新租用；任务仍持有资源时按资源所有权处理，不能提前释放。
5. 对象只有达到归还契约要求后才能进入 Available。不得在仍有有效旧租用状态时被新使用者取得。
6. 重新租用顺序：Acquire Instance → 建立新 Lease → 实例依赖检查 → 注入新运行数据 → 初始化运动后端和初始状态 → 建立新的 Control Session → 激活并注册必要关系 → 完成有效模拟/状态准备 → MovementReady。
7. 新租用建立新的 Lease、Movement Lifecycle 和适用的 Control Session；实例级固定依赖可保留。输入从中立状态开始，旧生命、击退、Root Motion、平台关系、异步结果和事件不得污染新租用。
8. `Awake` 负责实例级准备，租用初始化通过明确入口组织。`OnEnable` 不代表新租用已完成初始化。

### 7.13 场景切换与实例销毁

1. 场景切换不自动等于对象池归还、角色实例销毁或 Movement Lifecycle 结束。
2. 场景卸载时，旧场景 Collider、平台、NavMesh、相机、场景局部输入绑定、事件订阅、物理查询和其他场景依赖按其所有权及 Scene Scope 失效。
3. 跨场景存续角色可以保留实例和租用，但必须重新确认场景依赖、支撑、碰撞、导航、相机及模拟上下文。不能因 GameObject 未销毁就认定旧接触和支撑仍然有效。
4. 是否保持同一 Movement Lifecycle 取决于模拟时间线及权威是否连续；模拟域或权威改变时建立明确新上下文和数据映射，不仅凭对象存续判断。
5. 最终销毁结束 Character Instance。未池化对象可以直接按实例销毁契约清理；不要求先归还对象池再取出销毁。销毁清理应按实际资源所有权执行，不重复释放共享或外部拥有资源。
6. 迟到异步结果可以完成，但不代表仍可应用。实际消费者必须检查对象实例、业务身份、Lease、Movement Lifecycle、Backend Identity、SimulationDomain/Tick 和数据有效期。
7. 取消任务、任务实际停止和结果不再适用是不同事实。外部请求可能无法撤销；其结果不得写入已经结束或重新租用的角色状态。

## 08. 网络、预测与回放

### 8.1 权威、后端与时间线

1. 网络权威、运动来源和运动后端分别定义。网络同步不是新的运动后端；网络角色仍使用实际选定的 Rigidbody、CharacterController 或 Custom Kinematic 等后端。
2. 唯一运动提交权威按实际模拟实例及时间线确定。服务器权威实例和客户端预测副本可以各自拥有提交权威；客户端预测不得冒充服务器已确认的业务事实。
3. 网络方案按项目选择服务器权威、所有者权威、客户端预测、状态插值、确定性同步或回滚。客户端预测和状态插值是可组合的技术能力，不是彼此排斥的权威模型。
4. 不要求所有单机或普通本地项目建立网络 Tick、预测缓存、回滚或确定性模拟框架。

### 8.2 网络输入与 Tick 历史

1. 本地实时连续输入默认保存最新有效状态；瞬时请求按其消费契约保存。
2. 需要预测或回滚时，网络模拟输入按明确 Tick 建立历史记录，例如 `TickInputFrame`。不得用当前最新输入替代历史 Tick 输入。
3. 网络 Tick、物理 Tick、状态发送频率和渲染帧率可以不同，必须明确时间映射。
4. 输入确认范围由网络协议明确表达。收到输入不代表已经处理；收到快照也不自动证明所有更早输入均已处理。
5. 历史输入与当前实时 Control Session 隔离，历史数据不能覆盖当前控制权。

### 8.3 客户端预测与权威校正

1. 客户端预测按 Tick 采集和保存输入，执行预测模拟并保留必要状态。
2. 权威方验证输入并执行权威模拟，向客户端提供具有明确 Tick 身份的权威状态和输入确认信息。
3. 客户端按相同模拟 Tick 比较预测与权威状态。需要校正时，恢复到权威状态，并使用后续历史输入重新执行决策、贡献计算、合成和模拟。
4. 不得直接重放旧 `MotionSubmissionPlan`。恢复状态后，后续运动权限、支撑、速度、碰撞和动作可能变化，必须按当前历史状态重新计算。
5. 回滚范围覆盖影响该运动结果的必要模拟依赖，例如移动平台及动态障碍的历史状态；不要求无条件保存整个世界。

### 8.4 状态快照与模拟恢复数据

1. `MovementStateSnapshot` 用于表达已完成模拟后的运动事实。
2. `SimulationRestoreData` 是按需用于恢复和重模拟的完整状态数据，可能包含运动响应内部状态、模式、权限、持续贡献、一次性指令消费状态、动作状态、世界依赖和必要随机状态。
3. 不得假定普通运动快照足以支持完整回滚，也不得为普通项目强制保存所有恢复数据。
4. 恢复数据必须具有明确时间线、所有权、版本及有效期。

### 8.5 回滚中的指令与副作用

1. 回滚重演可以重新计算历史运动及模拟效果；一次性运动指令的消费状态随历史恢复。
2. 不可回滚的外部业务副作用，例如持久化提交、外部请求、奖励和权威伤害提交，不得因重模拟自动重复执行或撤销。
3. 外部副作用由其业务权威所有者管理，遵循幂等性、请求身份和状态一致性契约。
4. 不得使用永久全局 CommandId 去重阻止合法历史重模拟，也不得让重模拟重复提交不可逆业务效果。

### 8.6 插值、校正与空间不连续

区分 Rigidbody 插值、网络状态插值和预测误差平滑。它们解决不同延迟和显示问题，不得无依据重复叠加。

远端角色可在略早于当前网络时间的显示时间线上插值已收到状态。客户端预测校正可采用单独视觉平滑。传送、复活、后端切换等空间不连续操作应使不兼容的插值历史失效或重建，不能将离散位置变化显示成普通连续速度。

### 8.7 确定性与 Unity 物理限制

固定时间步长不等于确定性模拟。Unity 原生 PhysX 在不同平台、构建、对象插入顺序、场景状态和调用顺序下不保证任意场景严格确定性。Enhanced Determinism 等选项有适用前提和成本，不应据此宣称所有 Rigidbody 预测天然可确定。

Dynamic Rigidbody 可以参与预测和校正，但复杂物理交互的恢复成本应评估；Custom Kinematic 更容易设计受控状态和恢复契约，但仍需验证确定性。确实要求严格确定性时，评估专用确定性模拟方案，不将其作为普通 Unity 项目的默认基础。

手动 `Physics.Simulate` 不自动触发 `FixedUpdate`。使用手动物理或自定义 Tick 时，必须显式组织每步运动计算、提交、模拟和状态采集。

### 8.8 录像回放

按用途选择：

- **Input Replay**：记录输入及必要外部事件，需要可复现的模拟条件；
- **State Replay**：记录并播放状态快照，不要求完整重演物理；
- **Hybrid Replay**：结合输入、关键帧和校正数据。

需要重模拟的回放必须具备明确模拟时间线和必要恢复数据；纯状态回放只需满足自身时间映射和显示契约，不强制建立自定义模拟 Tick。回放时间线与实时玩家 Control Session 隔离，不修改当前有效业务状态。

## 09. 性能、诊断、验证与 Agent 执行

### 9.1 性能原则与调度

1. 区分运动模拟、AI 决策、动画表现和渲染更新频率。根据角色活动状态及实际需求组织更新，不机械统一所有角色频率。
2. 降低频率、错帧、时间切片、预算调度、距离裁剪或暂停不可见对象，必须有业务及技术依据，不得改变必要物理、输入、网络、AI 响应或玩法语义。
3. 普通角色优先使用 Unity 原生生命周期；大量对象存在明确集中调度需求时，才评估现有调度机制或 UpdateManager。集中调度必须明确阶段、时间步、注册注销、遍历期间变化、对象失效、重入、异常和必要执行顺序。
4. 无论普通生命周期、集中调度或批量计算，均遵循统一运动提交契约和唯一权威边界。不得为减少回调次数而跳过必要模拟步或复用过期运动计划。

### 9.2 纯计算、Jobs、Burst 与 ECS

1. 纯数值运动计算可以在稳定显式数据契约下采用普通 C# 或按需采用 Jobs/Burst 等实现。Unity 对象访问、物理 API 和权威状态提交不得未经线程安全及职责审查下沉到并行计算层。
2. Jobs、Burst、Native Collections、ECS/DOTS 不作为所有项目默认基础架构。引入前评估 Unity/包版本、平台、数据布局、任务依赖、内存所有权、完成等待和实际收益，经确认后实施。
3. Native 容器和工作数据必须明确分配器、所有权、有效范围、读写关系、JobHandle 依赖及 Dispose 时机。Job 使用数据期间不得提前覆盖、归还或释放。
4. 不得为了并行化擅自改变浮点精度、随机来源、结果顺序、确定性、网络同步或回放契约。

### 9.3 GC、缓冲区与查询性能

1. 高频运动路径尽量减少不必要托管分配，但不机械禁止 LINQ、Lambda、foreach、new 或所有临时对象；按实际类型、频率和测量证据判断。
2. Motion Composer、输入快照、Root Motion、碰撞查询和诊断数据可在所有权允许时复用缓冲区。工作数据复用不得覆盖仍被提交计划或其他消费者使用的数据。
3. NonAlloc 查询和固定容量缓冲区必须处理容量不足及结果不完整风险，不静默遗漏必要碰撞结果。
4. 对象池只用于具有真实重复创建/销毁或复用收益的对象，不机械池化所有 Motor、Calculator、Adapter 或小型计算数据。
5. 性能和内存通用规则遵循《Unity 性能与内存管理规范》《对象池与实例复用规范》和《资源管理规范》，本节不重复定义通用池、缓存和资源管理机制。

### 9.4 运动诊断与可观察性

运动系统应在需要时提供只读诊断信息，便于观察：

- 输入来源、控制会话、连续意图和待处理请求；
- 当前运动模式、权限及决策结果；
- 有效运动贡献及其来源、通道和生命周期；
- 当前计划、提交结果及后端能力；
- 实际速度、接触、支撑和碰撞结果；
- 实例、租用、运动生命周期和后端交接状态；
- SimulationDomainId、TickId、DeltaTime；
- 按需采集的更新次数、查询次数、计算耗时及分配信息。

诊断能力不成为第二条状态修改通道。默认不建立全局 MovementDebugger 或持续高成本监控；是否增加 ProfilerMarker、可视化工具、历史缓冲区及运行采集按实际需求和授权确定。高频诊断不得造成无界历史增长或不必要分配。

### 9.5 性能目标与测量

1. 不统一规定 FPS、角色数量、单角色耗时或内存上限。性能目标根据项目、平台、场景和负载确定。
2. 分别评估单角色、群体角色和整机预算，关注 CPU、Physics、GC、Memory、Animation、Query Count、Active Character Count、长帧及帧时间波动。
3. 区分静态性能风险、理论收益和实测瓶颈。未有实际数据时不得声称已经测得 FPS、GC Alloc、内存回收量或优化比例。
4. 性能测量尽可能保持设备、平台、构建、画质、场景、负载和采样条件一致。Editor、Development Build、Profiler 开销与发布环境可能不同。
5. Profiler、Memory Profiler 等主动性能采集权限遵循 Performance.md；普通编译和功能测试不自动授权主动性能基准或快照采集。

### 9.6 静态审查

人物移动修改应按实际范围检查：

1. 输入来源、接收、连续状态和瞬时请求消费；
2. 角色决策、权限和动作生命周期；
3. Motion Producer、物理量语义、通道和有效期；
4. Composer 组合、计划稳定性和能力检查；
5. Motor 唯一提交权威及 Backend Adapter 语义；
6. 时间域、Update/FixedUpdate、Animator、网络 Tick 和执行顺序；
7. 碰撞检测、响应、支撑和真实状态反馈；
8. 生命周期、异步结果、事件及对象池隔离；
9. 表现层、相机和物理状态写入边界；
10. 高频分配、查询、缓存、资源所有权及性能风险。

静态审查不能证明实际碰撞、手感、动画、相机或性能已经通过运行验证。

### 9.7 编译与功能验证

1. 使用真实 Unity 工程、当前 Unity 版本和程序集环境编译。不得用独立 C# 编译器替代 Unity 工程编译来证明项目通过。
2. 自动化测试优先用于纯计算、权限解析、贡献合成、输入消费、有效期及稳定数据契约。
3. EditMode 测试用于不依赖完整运行场景的逻辑；PlayMode/Integration 测试按需用于 Rigidbody、CharacterController、后端交接及多组件协作。
4. 人工验证用于手感、转向、动画、IK、相机、Ragdoll 姿态和目标设备行为等不能仅由静态代码充分证明的事项。
5. 测试场景库至少覆盖以下领域，实际任务只运行相关范围：
   - 基础移动、停止、反向、加减速、跳跃和空中控制；
   - 墙体、斜坡、台阶、穿透、高速移动及移动平台；
   - 多运动贡献、击退、重力和环境作用；
   - Root Motion、动画混合、IK、插值及相机；
   - 出生、传送、复位、死亡、Ragdoll、复活；
   - 禁用、对象池归还、重新租用、场景切换和销毁；
   - 低帧率、长帧、暂停、时间缩放、迟到输入及后端失败；
   - 若项目实际采用网络预测/回滚，则覆盖历史输入、权威校正、重模拟和副作用隔离。
6. 涉及运动权威、后端交接或生命周期的修改，必须验证相关状态转换，不能只测试正常移动。
7. 异常测试应验证系统如实报告失败和保持状态一致，不要求所有异常自动重试、自动换点或自动回滚。

### 9.8 Agent 执行人物控制任务的要求

1. 修改前识别现有输入来源、运动后端、唯一运动权威、连续输入与瞬时请求语义、Update/物理 Tick/LateUpdate/OnAnimatorMove/网络 Tick 的分工，以及 Animator、Root Motion、相机和回放要求。
2. 明确选择并说明实际运动路径：Dynamic Rigidbody、Kinematic Rigidbody、CharacterController、Custom Kinematic 或项目自定义模拟 Tick。不得未调查就生成最终移动实现。
3. 沿用项目已有输入、运动、事件、资源、对象池和相机框架。不得未经确认引入新的状态机、命令队列、事件总线、依赖注入框架、输入框架、完整人物控制框架或相机框架。
4. 在已确认实施范围内自主完成正常实现、编译、诊断、相关运行及功能回归，不逐个方法重复请示。超出授权、改变业务行为、公共接口、全局设置或新增校验限制时，按对应规范取得确认。
5. CLI / MCP 优先；任务确需 Unity GUI 交互，或非 GUI 工具无法完成、无法可靠观察或无法充分验证时，可在确认输入与会话隔离、且不干扰用户正常使用电脑的条件下使用 Computer Use。不得向用户当前桌面注入鼠标或键盘输入、抢占窗口焦点或控制用户正在操作的窗口；无法确认隔离性时停止受影响 GUI 操作。允许使用真实工程工具编译、读取诊断、运行 PlayMode 和执行相关功能测试。
6. 测试产生的临时文件、临时资源和临时对象在完成后按所有权清理，不影响用户已有工作或项目资产。
7. 交付时说明采用的运动路径、运动权威、输入字段语义、请求消费规则、生命周期、实际修改文件、必要绑定配置、编译结果、静态审查、实际测试、用户手动验证事项和剩余风险。
8. 明确区分“已完成”“已验证”“待用户验证”和“未完成”。编译通过不等于业务功能通过；静态推断不等于性能实测；不得虚构测试或性能结果。
9. 本规范不授权修改正式规范仓库、Unity 项目、全局设置或部署副本。具体修改及 Git 操作遵循对应授权流程。

## 附录 A：核心数据语义速查

| 数据 | 主要语义 | 关键边界 |
|---|---|---|
| Raw Input | 来源原始输入 | 来源适配所有者 |
| Standardized Intent | 标准化意图 | 参考系及采样时点明确 |
| Movement Permission | 能力许可 | 由角色决策及能力所有者维护 |
| Active Movement Target | 主动运动目标 | 不等于实际速度 |
| Typed Motion Contribution | 类型化运动贡献 | 来源、通道、单位、空间和有效期明确 |
| MotionSubmissionPlan | 当前 Tick 只读提交快照 | 不作为长期状态或命令队列 |
| MovementSubmissionResult | 后端接受/拒绝结果 | 不等于模拟结果 |
| MovementStateSnapshot | 已完成模拟后的实际状态 | 标识模拟域和完成 Tick |
| SimulationRestoreData | 可选模拟恢复数据 | 用于需要重模拟的方案 |
| Render Pose | 显示参考姿态 | 不等于权威模拟姿态 |
| Visual Pose | 动画和骨骼最终表现 | 不得冒充实际运动结果 |
| RepositionResult | 离散重定位结果 | 与后续模拟快照分离 |

## 附录 B：贯穿案例——按住 D 顶墙后松开

1. 输入模块在既有动态采样阶段取得 D 键，标准化并关联 Control Session 与参考系。
2. Input Store 保存最新连续意图。两次物理步之间多次采样左、左、右，下一步只读右；连续两步之间没有新输入且来源仍有效时，两步都能读取仍成立的方向。
3. Character Decision 根据生命、动作和运动能力解析权限。
4. 主动移动生产者计算目标和响应贡献；重力、击退、平台等独立来源提供各自类型化贡献。
5. Motion Composer 按通道、单位、空间和有效期构建本 Tick 计划。
6. Character Motor 通过当前 Backend Adapter 统一提交。不能依赖多个组件 FixedUpdate 默认顺序。
7. 物理后端执行碰撞求解。角色顶墙时，主动目标仍可向右，但实际位移可以为零；碰撞约束不应无条件清除其他有效运动贡献。
8. 模拟完成后读取 MovementStateSnapshot。Grounded 由有效支撑事实确认，不能仅凭动画或输入判断。
9. 表现层按实际速度、动作和有效意图更新动画；普通相机按既有 LateUpdate/Cinemachine 契约跟随显示姿态。
10. 松开 D 后，输入模块提交零方向覆盖连续意图。下一有效运动步停止主动驱动或按项目响应策略制动；重力、击退等仍按各自契约生效。

## 附录 C：规则边界与实施说明

1. 本规范定义通用职责、数据语义和默认技术方案，不定义所有项目的具体移速、加速度、跳跃高度、死区、斜坡阈值、碰撞层、固定时间步长、网络频率或性能预算。
2. 新增目标拦截、自动修正、安全点搜索、重试、请求拒绝、队列上限、自动降频或其他可观察限制，必须有明确需求、既有契约或用户确认。
3. 具体 Unity API、Animator、Rigidbody、CharacterController、物理查询、NavMesh 和网络包行为必须核对项目实际 Unity 与包版本。本文不声称示意流程已在某个项目中实机验证。
4. 通用状态提交、事件、异步、资源、对象池、性能和授权规则以关联专项主定义为准。若发现真实冲突，按 RulePriority.md 处理，不在本文件复制第二套优先级。
5. 示例类型名用于表达职责，不强制所有项目按名称创建文件或组件。保留已有稳定实现，避免为形式统一而重构。


## 附录 D：Unity 2022.3 技术核对参考

以下链接用于核对本文涉及的 Unity 2022.3 API 行为。实际实施时仍须结合项目安装的 Unity 补丁版本、Package 版本及目标平台再次确认；本附录不表示本文示例已经在具体工程中实机验证。

- [Rigidbody](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody.html) 与 [Rigidbody.position](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody-position.html)、[Rigidbody.rotation](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody-rotation.html)、[Rigidbody.MovePosition](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody.MovePosition.html)：刚体权威姿态、连续运动和离散定位。
- [Rigidbody.detectCollisions](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody-detectCollisions.html) 与 [Rigidbody.GetPointVelocity](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody.GetPointVelocity.html)：碰撞检测开关及指定世界点速度。
- [Rigidbody2D](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody2D.html) 与 [Rigidbody2D.MovePosition](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Rigidbody2D.MovePosition.html)：2D 物理接口、角速度语义及 Kinematic 移动目标的时间行为。
- [CharacterController](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/CharacterController.html)、[CharacterController.Move](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/CharacterController.Move.html) 与 [enableOverlapRecovery](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/CharacterController-enableOverlapRecovery.html)：移动、接触反馈及静态对象重叠恢复限制。
- [Physics.CapsuleCast](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Physics.CapsuleCast.html)、[Physics.ComputePenetration](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Physics.ComputePenetration.html) 与 [Physics.OverlapCapsuleNonAlloc](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Physics.OverlapCapsuleNonAlloc.html)：3D 空间查询及穿透分析。
- [Physics2D.CapsuleCast](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Physics2D.CapsuleCast.html)、[Physics2D.Distance](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Physics2D.Distance.html) 与 [Collider2D.Distance](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Collider2D.Distance.html)：2D 查询、距离及分离信息。
- [AnimatorUpdateMode.AnimatePhysics](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/AnimatorUpdateMode.AnimatePhysics.html)、[MonoBehaviour.OnAnimatorMove](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/MonoBehaviour.OnAnimatorMove.html)、[Animator.applyRootMotion](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Animator-applyRootMotion.html)：动画更新、Root Motion 回调及属性行为。
- [AnimatorCullingMode.CullUpdateTransforms](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/AnimatorCullingMode.CullUpdateTransforms.html) 与 [AnimatorCullingMode.CullCompletely](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/AnimatorCullingMode.CullCompletely.html)：不可见时不同剔除模式的动画求值行为。
- [Time.deltaTime](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Time-deltaTime.html)、[Time.fixedDeltaTime](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Time-fixedDeltaTime.html) 与 [TimeFrameManagement](https://docs.unity3d.com/2022.3/Documentation/Manual/TimeFrameManagement.html)：固定步长、时间缩放和帧时间语义。
- [Physics.Simulate](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Physics.Simulate.html)、[Physics.SyncTransforms](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Physics.SyncTransforms.html) 与 [Physics.autoSyncTransforms](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Physics-autoSyncTransforms.html)：手动物理、Transform 同步及查询时序。
- [NavMeshAgent.Warp](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/AI.NavMeshAgent.Warp.html)：导航代理离散重定位及成功结果。
- [连续碰撞检测 CCD](https://docs.unity3d.com/2022.3/Documentation/Manual/ContinuousCollisionDetection.html)：Sweep-based 与 Speculative CCD 的用途及限制。