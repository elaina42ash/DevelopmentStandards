---
id: unity.odin-inspector
title: Odin Inspector 配置与组织规范
category: Unity
scope: Unity
---

# Odin Inspector 配置与组织规范

## 规范定位与适用范围

定义 Unity Inspector 中基于 Odin Inspector 的分组组织、字段说明、配置表达、编辑期校验、条件显示、编辑控制、布局及集合和复杂对象展示约定。

本规范是 Odin Inspector 配置与组织事项的规则主定义文档，不是 Odin Inspector 全部 Attribute、API 或高级扩展功能的使用手册。规则适用范围、约束性质、优先关系及例外统一遵循[规则优先级与冲突处理规范](../Governance/RulePriority.md)；项目修改、读取、实施及交付遵循[AI 修改与交付规范](../Governance/AgentWorkflow.md)。

本规范约束新建和经确认修改的 Inspector 配置。不得因本规范更新而自动批量修改已有字段、序列化数据、Prefab、场景或 ScriptableObject。

## 相关规范

### 基础依赖

- [Unity 项目约束](ProjectConstraints.md)：Unity 序列化、引用装配、配置保护及工程修改边界。

### 条件协作

- [Unity Prefab 职责与封装规范](Prefab.md)：Prefab 内部固定引用、对象职责和序列化资产保护。
- [代码注释规范](../Code/Comments.md)：源码注释与 Inspector 字段说明的职责及一致性。
- [类的访问权限与公开接口规范](../Code/AccessControl.md)：字段访问权限、Unity 序列化与 Inspector 可见性的边界。
- [Unity 日志与异常处理规范](../Runtime/Logging.md)：运行时错误、警告和诊断责任。

## 01. Inspector 分组与职责组织

1. **按实际职责组织字段。** Inspector 分组应表达脚本承担的业务或技术职责，以及配置人员实际理解和操作配置的方式；不得仅按照字段类型、Attribute 类型或访问修饰符机械分类。
2. **两级分组作为推荐默认结构。** 存在多个明确配置区域时，优先使用 **FoldoutGroup** 表达顶层职责区域，使用 **BoxGroup** 表达其内部具体引用、配置或交互区域。该结构是默认推荐，不是所有类型必须套用的固定模板。
3. **简单类型可以不分组。** 字段数量较少、职责单一且直接排列即可清楚理解时，可以不创建 Group。不得为了满足形式要求而创建空分组、无意义分组或多余嵌套。
4. **分组层级必须显式建立。** Odin 分组路径中的斜杠表示父子层级。任何使用“父级/子级”的 Group ID，都必须在同一个声明类型中显式建立对应父级，禁止只声明子路径。
5. **多层分组必须逐级声明。** 确实需要超过两级时，必须逐级声明每个父级 Group，并优先沿用当前类型中已经存在的分组结构；不得直接跳级创建“父级/子级/孙级”。普通字段不得无依据创建三层以上嵌套。
6. **分组常量逐级组合。** 分组常量必须从父级常量逐层组合，禁止分别硬编码容易失配的完整路径。例如：

   ~~~csharp
   // 任务星星的 Inspector 顶层职责分组标识。
   private const string INSPECTOR_GROUP_TASK_STAR =
       "任务星星";

   // 任务星星交互子分组标识，由顶层分组路径组成。
   private const string INSPECTOR_GROUP_TASK_STAR_INTERACTION =
       INSPECTOR_GROUP_TASK_STAR + "/交互";
   ~~~

7. **同一字段的父级 Attribute 先于子级 Attribute。** 字段需要进入子分组时，必须先声明父级 Attribute，再声明子级 Attribute。例如：

   ~~~csharp
   // 任务星星的点击交互按钮。
   [SerializeField]
   [FoldoutGroup(INSPECTOR_GROUP_TASK_STAR)]
   [BoxGroup(INSPECTOR_GROUP_TASK_STAR_INTERACTION)]
   [LabelText("任务星星按钮")]
   [Tooltip("绑定当前星星用于接收点击的按钮。")]
   private Button taskButton;
   ~~~

8. **禁止缺少父级声明的路径。** 以下写法没有显式建立顶层父级，不符合分组层级要求：

   ~~~csharp
   [FoldoutGroup("任务星星/UI引用")]
   [BoxGroup("任务星星/UI引用/交互")]
   private Button taskButton;
   ~~~

9. **沿用已有稳定分组结构。** 修改或新增 Odin Inspector Attribute 时，应检查当前声明类型和所属模块已经形成的分组风格。不得通过删除全部 Inspector 分组来规避 Odin 错误，也不得为局部调整无必要地重排其他字段。
10. **分组不改变字段契约。** 不得为了调整 Inspector 分组而改变字段名称、字段类型、序列化名称、现有引用或数据结构。

## 02. 字段名称、说明与配置表达

1. **Inspector 暴露字段必须提供中文 LabelText 和完整 Tooltip。** LabelText 简洁表达配置项名称；Tooltip 说明字段的实际用途，以及配置人员理解和正确配置所需的信息。
2. **Tooltip 按字段语义提供信息。** 根据实际需要说明：
   - 数值字段的用途、单位及数值含义；
   - 对象引用需要绑定的对象、组件及其用途；
   - 布尔开关控制的行为及启用效果；
   - 枚举选项的实际语义；
   - 集合的内容、元素用途及组织方式；
   - 资源引用需要的资源类型及其表现或功能用途。
3. **说明应足以支持配置，不追求冗长。** 不要求所有 Tooltip 使用统一长度或固定句式。字段简单时可以简短说明；存在绑定条件、单位、资源要求或容易误解的行为时，应补充必要信息。
4. **源码注释与 Inspector 说明分别保留。** 暴露在 Inspector 的字段仍须具有中文源码注释。源码注释说明字段的技术及业务用途、依赖归属和实际使用契约；LabelText 说明编辑器中的字段名称；Tooltip 说明配置用途和必要操作信息。三者语义一致，但不得机械复制同一段长文。
5. **不得借字段说明新增规则。** LabelText、Tooltip、Required 及其他提示只能表达已确认的配置契约，不得自行添加未经确认的范围、默认值、层级、资源地址、业务限制或拒绝条件。
6. **访问权限与序列化形式遵循主定义。** Inspector 可见性、Unity 序列化和 C# 访问权限是不同概念。不得仅为 Inspector 展示而将普通字段改为 public；字段访问及序列化形式遵循[类的访问权限与公开接口规范](../Code/AccessControl.md)。

字段说明示例：

~~~csharp
// 角色基础移动速度，供移动能力计算实际位移。
[SerializeField]
[LabelText("基础移动速度")]
[Tooltip("角色每秒的基础移动距离，单位为米/秒。")]
private float moveSpeed;
~~~

## 03. 编辑期校验与提示

### 3.1 引用状态与 Required

1. **先判断引用的真实状态。** 引用应根据实际依赖契约区分为必需、可选、条件性、尚未就绪和未知五类。判断依据及处理方式遵循[Unity 项目约束](ProjectConstraints.md)，不得仅根据字段类型、名称或当前空值推断其必需性。
2. **真正必需的手动引用使用 Required。** 对于必须由用户在 Inspector、Prefab 或场景中手动绑定，且缺失后对应功能无法正常执行的引用字段，必须添加 Odin Required，并提供能够明确说明所需引用和用途的中文错误信息。
3. **可选和运行时提供的引用不得机械 Required。** 可选引用、运行时注入引用、动态创建对象、允许为空的配置以及具有明确业务含义的空值，不得无条件添加 Required。
4. **条件性引用应匹配启用条件。** 只有在特定功能或配置启用时才需要的引用，应使编辑期提示与该条件一致。功能未启用时，不得将合法缺失误报为无条件错误；功能启用时，也不得让缺失的必要配置变得不可发现。
5. **Required 的 Attribute 顺序明确。** Required 应写在对应的 Odin 分组 Attribute 之后，并与中文 LabelText、完整 Tooltip 同时使用；错误信息必须指出应绑定的对象及用途。
6. **Required 只负责编辑期提示。** Required 不能代替运行时显式空值检查、Debug.LogError 或统一日志入口的等价 Error 级别诊断，以及只跳过直接依赖该引用的局部操作。
7. **区分 Required 与 RequireComponent。** Odin Required 校验序列化字段是否已经绑定；Unity RequireComponent 声明同一 GameObject 必须具备的组件。两者职责不同，不能相互替代。
8. **集合非空要求需要额外校验。** Required 不能完整校验集合是否至少包含一个元素。若业务契约要求集合具有元素，应采用符合项目现有 Odin 风格的额外校验，不得误认为引用本身非空就代表集合内容有效。

必需引用字段示例：

~~~csharp
// 接收当前任务星星点击操作所需的按钮引用。
[SerializeField]
[FoldoutGroup(INSPECTOR_GROUP_TASK_STAR)]
[BoxGroup(INSPECTOR_GROUP_TASK_STAR_INTERACTION)]
[Required("必须绑定用于接收任务星星点击的按钮。")]
[LabelText("任务星星按钮")]
[Tooltip("绑定当前任务星星用于接收玩家点击操作的按钮组件。")]
private Button taskButton;
~~~

### 3.2 字段校验与条件提示

1. **Inspector 校验区分错误、警告和普通提示。** 缺失后功能无法执行的真正必需引用使用 Required 默认错误提示；配置仍可运行但可能产生异常表现、效果退化或使用风险时，才使用警告；不影响正确性的操作说明使用普通提示。
2. **真正必需的引用不得降级为 Warning。** 不得使用 Required 与 InfoMessageType.Warning 的组合降低必需引用缺失的严重程度，应保持 Required 的默认错误提示。
3. **单字段问题优先使用 ValidateInput。** 单个字段自身的数值、范围、格式或内容存在可疑状态时，优先使用 ValidateInput 和适当的 InfoMessageType.Warning。
4. **跨字段条件优先使用 InfoBox。** 涉及多个字段组合、功能开关或上下文条件时，使用带显式条件方法的 InfoBox。配置风险使用 InfoMessageType.Warning；纯说明性内容可以使用普通提示等级。
5. **警告必须按实际条件显示。** 不得为正常配置长期展示无意义的固定警告，也不得为了形式给所有序列化字段机械添加警告。
6. **警告内容必须具体。** 中文警告信息应说明当前问题、可能影响和建议处理方式，不得只写“配置错误”“请检查”等宽泛内容。
7. **校验方法必须无副作用。** Odin 校验方法必须是无副作用的纯判断，不得在校验过程中修改字段、自动绑定引用、创建对象、扫描场景、记录日志或执行运行时业务。
8. **编辑期提示不替代运行时检查。** Odin 错误、警告和普通提示只用于编辑期配置反馈，不能代替运行时参数检查、明确结果返回及符合[Unity 日志与异常处理规范](../Runtime/Logging.md)的日志等级诊断。

单字段警告示例：

~~~csharp
// 界面淡入时长，单位为秒。
[SerializeField]
[ValidateInput(
    nameof(IsFadeDurationReasonable),
    "淡入时长为 0，界面会立即出现；如非预期，请设置大于 0 的时长。",
    InfoMessageType.Warning)]
[LabelText("淡入时长")]
[Tooltip("控制界面完成淡入所需的秒数。")]
private float fadeDuration;

/// <summary>判断淡入时长是否满足当前示例的 Inspector 警告条件要求。</summary>
/// <param name="value">待检查的淡入时长，单位为秒。</param>
/// <returns>时长大于零时返回 true；否则返回 false，由 Odin 显示警告，不阻断运行。</returns>
private bool IsFadeDurationReasonable(float value)
{
    // 1. 零时长仍可运行，但需要在 Inspector 中提示可能的表现差异。
    return value > 0f;
}
~~~

跨字段条件警告示例：

~~~csharp
// 启用点击音效时使用的音频资源。
[SerializeField]
[InfoBox(
    "已启用点击音效，但未配置音效资源；点击操作仍可执行，但不会播放声音。",
    InfoMessageType.Warning,
    nameof(ShouldShowClickAudioWarning))]
[LabelText("点击音效")]
[Tooltip("启用点击音效时播放的音频资源。")]
private AudioClip clickAudioClip;

/// <summary>判断当前点击音效配置是否需要显示 Inspector 警告。</summary>
/// <returns>点击音效已启用且音频资源缺失时返回 true；否则返回 false。</returns>
private bool ShouldShowClickAudioWarning()
{
    // 1. 仅在启用点击音效且资源缺失时显示警告。
    return enableClickAudio && clickAudioClip == null;
}
~~~

## 04. 条件显示、编辑控制与只读展示

1. **ShowIf / HideIf 只控制 Inspector 显示。** ShowIf 用于满足条件时显示字段；HideIf 用于满足条件时隐藏字段。隐藏字段不代表清除其序列化数据、取消运行时依赖或改变业务状态。
2. **EnableIf / DisableIf 只控制 Inspector 编辑状态。** EnableIf 用于满足条件时允许编辑；DisableIf 用于满足条件时禁止编辑。它们不构成运行时权限控制、业务功能启停或 C# 访问限制。
3. **ReadOnly 只控制 Inspector 展示。** ReadOnly 用于在 Inspector 中只读展示字段。它不替代 private、readonly、只读属性或其他 C# 访问权限和状态保护契约，也不意味着运行时数据不可更新。
4. **条件判断必须简单明确。** ShowIf、HideIf、EnableIf、DisableIf 及相关条件方法应表达清楚的配置条件。条件方法不得在求值时修改字段、创建对象、执行查找、记录日志或触发运行时业务。
5. **隐藏不得掩盖必需配置。** 当某项引用只在特定功能启用时必需，必须保证功能启用后缺失依赖仍能被配置人员发现并得到相应校验；不得因隐藏条件使必需配置永久不可见或绕过检查。
6. **不机械添加条件 Attribute。** 只有条件显示、编辑控制或只读展示确实能改善配置理解和操作安全时才使用，不要求所有字段都添加条件控制。

示例：

~~~csharp
// 是否启用角色攻击音效。
[SerializeField]
[LabelText("启用攻击音效")]
[Tooltip("控制角色攻击时是否播放配置的攻击音效。")]
private bool enableAttackAudio;

// 角色攻击时播放的音频资源。
[SerializeField]
[ShowIf(nameof(enableAttackAudio))]
[LabelText("攻击音效")]
[Tooltip("启用攻击音效后，角色攻击时播放的音频资源。")]
private AudioClip attackAudio;

// 角色唯一标识，由对象初始化流程提供。
[SerializeField]
[ReadOnly]
[LabelText("角色唯一标识")]
[Tooltip("显示当前角色实例的唯一标识，不在 Inspector 中手动编辑。")]
private string characterId;
~~~

## 05. 字段排列与布局

1. **按配置流程和使用频率排列。** 字段应按照配置人员实际理解和操作的顺序组织，而不是按照字段类型或 Attribute 类型机械排列。
2. **核心配置优先。** 必需引用、核心参数及首次配置所需内容优先展示；可选配置、低频选项和高级配置放在后面。
3. **默认遵循代码声明顺序。** Inspector 默认按照代码声明顺序组织字段。只有声明顺序无法表达明确的 Inspector 展示需求，且当前类型已有稳定排序方式时，才考虑使用 PropertyOrder；不得滥用排序 Attribute。
4. **优先采用清晰的纵向布局。** 默认使用简单、纵向、职责清晰的布局，不为视觉整齐牺牲字段之间的语义关系。
5. **HorizontalGroup 用于关联字段。** 只有多个字段在含义、操作流程和空间上确实适合横向排列时，才使用 HorizontalGroup。不得为了压缩高度而将无关字段挤在同一行。
6. **TabGroup 用于明确的大型配置区域。** 当配置区域较多、职责边界明确且切换标签能明显改善导航时，可以使用 TabGroup。不得将少量字段拆成多个 Tab，也不得让必需配置因默认未选中的 Tab 而难以发现。
7. **布局复杂度应与配置规模匹配。** 不强制使用复杂布局，不为追求展示效果增加多余嵌套、装饰或无意义空白区域。

## 06. 集合与复杂对象展示

1. **普通集合优先使用简单列表。** List 和 Array 默认使用清晰的列表展示，适合技能、武器、状态效果及其他重复配置项。只有存在明确编辑需求时，才增加列表专用显示 Attribute 或设置。
2. **Dictionary 必须符合真实键值语义。** 只有业务数据本身具有明确键值查询关系时才使用 Dictionary，不应仅为了 Inspector 展示方便将列表改为字典。
3. **Dictionary 展示不等于序列化保证。** Odin 能够在 Inspector 中绘制某种集合，不代表 Unity 原生序列化一定能够持久化该集合。Dictionary 的序列化、保存和重载行为必须遵循项目当前采用的 Unity/Odin 序列化契约，不得根据 Inspector 显示结果推断数据一定会被正确保存。
4. **TableList 用于适合表格对照的数据。** 当集合元素属于相同类型、字段相对简单且需要横向对照或批量查看时，可以使用 TableList。嵌套复杂对象、字段较多或需要大量独立编辑操作的数据，不应为了紧凑而强行表格化。
5. **InlineProperty 用于嵌套配置展示。** 对适合内嵌显示的序列化配置对象，可以使用 InlineProperty，使其字段在所属配置区域中直接展示。应保持嵌套职责清晰，避免多层全部展开造成 Inspector 冗长。
6. **InlineEditor 用于 Unity 对象内嵌编辑。** 对确实需要在当前 Inspector 中直接编辑的 Unity 对象或 ScriptableObject，可以使用 InlineEditor。使用前应明确该引用指向独立资产、共享资产还是实例对象。
7. **保护共享 ScriptableObject。** InlineEditor 修改共享 ScriptableObject 资产会影响引用该资产的其他对象或配置。不得将共享资产误当作当前 Prefab 或组件的私有数据；修改前应确认资产所有权、共享范围和影响。
8. **展示方式不得反向改变数据结构。** 不得为了使用 TableList、InlineProperty、InlineEditor 或其他展示 Attribute 而擅自改变字段类型、集合结构、序列化方案、数据所有权或资产引用关系。
9. **避免无意义的全面展开。** 复杂对象应根据实际编辑需求选择内嵌、折叠或独立编辑方式，不为了减少点击而使 Inspector 过度拥挤，也不为了缩短面板而隐藏配置人员必须理解的关键信息。
10. **集合内容校验独立于展示方式。** 集合是否允许为空、是否必须包含元素及元素内容是否合法，遵循真实业务和配置契约；不得将列表展示、Required 或 TableList 当作集合业务校验的替代。

## 07. Agent 检查与交付要求

1. **新增或修改 Odin Attribute 后进行静态检查。** 交付前应检查实际新增和修改的字段及相关声明，不要求无关历史文件批量整改。
2. 分组检查至少确认：
   - 所有包含斜杠的 Group ID 都具有显式父级声明；
   - 父级 Attribute 写在子级 Attribute 之前；
   - 分组常量按照父级逐层组合；
   - 没有拼写不同但语义相同的重复分组；
   - 没有为了分组而改变字段序列化名称或现有引用。
3. 字段说明检查至少确认：
   - Inspector 暴露字段具有中文 LabelText 和完整 Tooltip；
   - 源码注释与 Inspector 说明分别保留且语义一致；
   - Tooltip 说明真实用途、单位及必要配置条件；
   - 没有通过提示文本新增未经确认的业务限制。
4. 引用与校验检查至少确认：
   - 必需、可选、条件性、尚未就绪和未知引用得到正确区分；
   - Required 只用于真正必需的手动绑定引用；
   - 条件性引用的校验与功能启用条件一致；
   - ValidateInput、InfoBox 的严重程度与真实影响匹配；
   - 校验和条件方法无副作用；
   - 编辑期提示没有替代运行时检查和日志诊断。
5. 显示与布局检查至少确认：
   - ShowIf / HideIf 没有被用来清除或替代运行时数据；
   - EnableIf / DisableIf / ReadOnly 没有被误认为代码访问控制或运行时功能限制；
   - 必需配置没有因条件隐藏而不可发现；
   - 字段顺序、横向布局和 Tab 分组确实改善配置阅读与操作。
6. 集合和复杂对象检查至少确认：
   - 集合类型与业务键值语义一致；
   - Dictionary 的显示与实际序列化能力已按项目契约区分；
   - TableList、InlineProperty 和 InlineEditor 符合数据结构及编辑需求；
   - 共享 ScriptableObject 的资产影响和所有权没有被忽略；
   - 没有为了 Inspector 展示而改变数据结构或现有序列化引用。
7. **保护已有序列化成果。** 修改字段或 Attribute 时，必须检查字段名称、字段类型、序列化契约、Prefab、场景、ScriptableObject、UnityEvent 持久绑定及其他实际引用。不得为调整 Inspector 而无必要地重命名字段、重建对象或自动绑定引用。具体遵循[Unity 项目约束](ProjectConstraints.md)及[Unity Prefab 职责与封装规范](Prefab.md)。
8. **静态检查与实际 Inspector 验证区分。** 文本和代码层面的分组、Attribute、引用声明及条件方法可以进行静态审查；需要确认实际绘制、交互或序列化行为时，应在真实 Unity 工程环境中验证，并如实说明实际验证范围。不得仅凭代码存在某个 Attribute 就声称 Inspector 实际显示或序列化结果已经验证。
9. **不扩大工具和功能范围。** 本规范不要求为每次 Inspector 修改创建自定义 Editor、EditorWindow、Odin Drawer、Validator 或其他编辑器工具，也不授权安装额外插件、修改序列化框架或批量整改已有资产。
10. **交付说明聚焦实际变更。** 说明新增或修改的 Inspector 分组、字段说明、校验、条件显示、布局或复杂对象展示；列出尚未完成的引用绑定和需要人工确认的事项；区分静态检查与真实 Unity Inspector 验证。通用修改授权和交付流程遵循[AI 修改与交付规范](../Governance/AgentWorkflow.md)。

## 08. 适用边界与高级功能排除

1. 本规范只定义 Inspector 的组织、字段配置表达、编辑期校验、显示与编辑控制、布局及集合和复杂对象展示约定。
2. Odin Inspector 的全部 Attribute API、复杂自定义 Drawer、PropertyProcessor、EditorWindow、自定义 Inspector 开发、Odin Validator 框架扩展及序列化框架设计，不属于本规范的完整覆盖范围。
3. 某项高级功能只有在项目形成明确、可复用且具有维护价值的通用约定时，才考虑纳入本规范；单个业务对象的特殊编辑需求不自动升级为通用规则。
4. Odin Inspector 的展示和编辑能力不得改变项目已有业务架构、状态所有权、Unity 序列化、资源所有权、运行时行为或修改授权边界。相关事项由对应专项规范主定义，本规范只说明 Inspector 层面的使用方式。
