---
id: unity.ui-mvvm
title: Unity UI 经典 MVVM 架构与数据绑定规范
category: Unity
scope: Unity
---

# Unity UI 经典 MVVM 架构与数据绑定规范

## 规范定位与适用范围

定义 Unity uGUI 项目采用经典 Model–View–ViewModel（MVVM）时的架构职责、数据绑定、命令、集合、UI 实例、场景上下文、导航协作及生命周期实现。

本规范是 Unity 经典 MVVM 具体实现的唯一主定义。跨项目、跨引擎的 UI 表现层职责遵循[UI 表现层架构规范](../Architecture/UIArchitecture.md)；Manager、System、Controller、Initializer、Factory 的通用职责及依赖方向遵循[核心职责与单例规范](../Architecture/CoreRoles.md)。

本规范只定义架构与技术契约，不规定具体游戏业务、页面内容、视觉样式、交互行为或业务校验条件。新增、删除或改变 UI 状态、交互方式及界面结构，仍须遵循[UI 与交互变更授权规范](../Governance/UIChangeAuthorization.md)。

## 相关规范

### 基础依赖

- [UI 表现层架构规范](../Architecture/UIArchitecture.md)：跨引擎 UI 角色及经典 MVVM 的通用职责。
- [核心职责与单例规范](../Architecture/CoreRoles.md)：Manager、System、Controller、Initializer、Factory 及依赖方向。
- [数据类型与传递契约规范](../Architecture/DataContracts.md)：Args、Snapshot、DisplayData、只读性及数据所有权。

### 条件协作

- [EventSystem 与事件协作规范](../Architecture/EventSystem.md)：ViewModel 业务事件订阅、分发线程及订阅生命周期。
- [Unity 异步与 UniTask 规范](../Runtime/Async.md)：UniTask、主线程、取消及异常观察。
- [异步业务与状态一致性规范](../Runtime/StateConsistency.md)：业务执行、调用方等待、过期结果及取消边界。
- [日志与异常处理规范](../Runtime/Logging.md)：绑定诊断、异常传播及清理责任。
- [资源管理规范](../Runtime/ResourceManagement.md)：Prefab 资源取得、借用、所有权及释放。
- [对象池与实例复用规范](../Runtime/ObjectPooling.md)：ItemView 租用、归还及实例生命周期。
- [Unity 性能与内存管理规范](../Runtime/Performance.md)：列表增量更新、虚拟化及性能边界。
- [Unity Prefab 职责与封装规范](Prefab.md)：Prefab 装配、实例化及 Unity 生命周期回调。
- [Unity UI 对象组织与交付规范](UIObjects.md)：UI GameObject 命名、层级、表现与交互组件组织。
- [类的访问权限与公开接口规范](../Code/AccessControl.md)：类型可见性、公开接口及稳定调用契约。
- [UI 与交互变更授权规范](../Governance/UIChangeAuthorization.md)：UI 状态及交互变更授权。

## 01. 架构原则与总体分层

1. Unity UI 默认采用完整经典 MVVM：View、ViewModel、Model 各自保留完整职责；Controller 保留独立的场景级协调职责，不承担 View 或 ViewModel 的职责。
2. 不将 Controller 改名为 Presenter，不建立 Controller/Presenter 混合角色，不在经典 MVVM 页面中增加 Presenter 作为 View 与 ViewModel 的中间层。
3. Controller 不是 View 与 ViewModel 通信的必经中转层。View 通过 BindingScope 与 ViewModel 建立绑定；ViewModel 按需直接调用业务 System。
4. UIManager 是项目级 UI 实例、层级及生命周期管理者，不负责 Panel 导航。场景 Controller 负责 Panel 导航、历史栈及场景 UI 流程协调。
5. ViewModel 不依赖 UIManager 或具体 Controller；需要请求 Panel 导航或 Modal/Banner 时，只能按需依赖本规范定义的场景级抽象请求接口。
6. System 不依赖或调用 Manager；业务权威状态和业务用例仍由所属 System 按既有规则管理。
7. 不强制每个页面新增独立 Model、DisplayData 或其他配套类型。已有业务模型、RuntimeData、Snapshot 和 System 查询契约能够满足需求时优先复用。
8. 不建立全局 BindingManager、CommandManager、ValidationManager、ConverterRegistry、ListViewPool、MainThreadDispatcher、UIFlowManager、ModalController、BannerController、DI 容器或 Service Locator。
9. 不采用反射或 Attribute 自动发现绑定、Factory、UI 定义及控件。注册、绑定和装配均使用显式、可检查的契约。

## 02. 角色职责与依赖边界

| 角色 | 主要职责 | 不承担的职责 |
|---|---|---|
| Model / 业务对象 | 现有业务模型、业务数据及其既有行为 | 不为每个页面复制一份权威状态 |
| ViewModel | 页面展示状态、输入状态、Command、展示数据组织、按需事件订阅及 System 调用 | 不引用 Unity 控件、GameObject、View、Controller 或 UIManager |
| View | Unity UI 显示、输入采集、交互绑定及 BindingScope 持有 | 不执行完整业务用例、不实现领域规则、不维护权威业务状态 |
| Controller | 所属场景的 Panel 导航、历史栈及场景 UI 流程协调 | 不接管 View/ViewModel 内部通信，不成为 Presenter |
| UIManager | 项目级 UI 定义查找、实例注册、创建、打开、关闭、销毁及资源取得关系协调 | 不决定 Panel 导航目标或维护 PanelHistory |
| ViewModelFactory | 按 Args 与创建期依赖创建 ViewModel | 不创建 View、不管理 ViewModel 运行生命周期、不执行导航 |
| BindingScope | 管理单个 View 的绑定关系及订阅生命周期 | 不销毁 ViewModel，不管理业务 EventSystem 订阅 |
| AssetSystem | 按资源契约加载、共享、取得及释放 Prefab 等资源 | 不决定 UI 业务流程及实例显示时机 |
| SceneInitializer | 场景 UIContext 装配、场景卸载协调 | 不接管 UI 实例内部清理实现 |

依赖方向参考：

```text
View
  → BindingScope
      → ViewModel
          → 业务 System
          → EventSystem（按需）
          → IPanelNavigationRequests（按需）
          → IUIOverlayRequests（按需）

SceneInitializer
  → Scene Controller
  → UIManager
  → UIContext

Scene Controller
  → NavigationQueue
  → PanelHistory
  → UIManager

UIManager
  → UIRegistry
  → ViewModelFactoryRegistry
  → UIInstanceRegistry
  → AssetSystem
```

禁止 ViewModel → UIManager、ViewModel → Controller、System → Manager、UIManager → Controller 的反向依赖。

## 03. UI 标识、定义与注册

### 3.1 基础标识

- `UIId`：稳定标识一个 UI 定义。
- `UIType`：区分 `Panel`、`Modal`、`Banner`。
- `UILayer`：指定 UI 所属层级。
- `InstancePolicy`：`SingleInstance` 或 `MultipleInstances`。
- `UIContextHandle`：定位一个已注册的 UI 运行上下文。
- `UIInstanceHandle`：定位一个具体运行时 UI 实例。

`UIInstanceHandle` 至少包含 ContextHandle、UIId 和 InstanceId。Handle 只用于定位实例，不代表调用方拥有实例销毁权。

### 3.2 UIRegistryConfig 与 UIDefinition

`UIRegistryConfig` 使用 ScriptableObject 保存静态配置，至少包含 UIId、UIType、PrefabReference、UILayer 和 InstancePolicy。

`UIDefinition` 将静态配置与 View、ViewModel、Args 及可选 Modal TResult 的运行时类型契约关联。静态资产配置与运行时泛型类型关联由显式注册完成。

### 3.3 两个 Registry

- `UIRegistry`：管理全局 UI 定义。
- `ViewModelFactoryRegistry`：管理全局 ViewModelFactory。
- `UIInstanceRegistry`：管理实际 UI 实例，并按 UIContext 隔离。

UIInitializer 显式注册 Factory，再注册 UI Definition，完成交叉类型校验后统一提交。任一 Registry 初始化或校验失败，不得留下部分可用的注册状态。

同一个 ViewModel 类型对应一个 Factory 和一种 Args 契约。异构泛型 Factory 可以通过内部非泛型适配入口 `IViewModelFactoryEntry` 统一存储，不使用反射自动发现。

### 3.4 实例策略

- Panel 默认使用 SingleInstance。
- Modal 与 Banner 默认使用 MultipleInstances。
- SingleInstance 唯一性 Key 为 `(UIContextHandle, UIId)`。
- 不同 UIContext 可以拥有相同 UIId 的独立实例。
- MultipleInstances 每次请求创建独立实例。
- SingleInstance 同 Context 的并发 Open 合并为同一创建过程；不同 Context 不合并。

### 3.5 UI Layer 与 Canvas

- 默认使用一个主 Canvas，并在其下建立多个 RectTransform LayerRoot。
- 不为每个 UI 实例单独创建 Canvas。
- 场景通过显式引用提供 LayerRoot，不使用场景扫描或自动查找。
- 同一 Layer 内通过兄弟节点顺序排序；新创建实例默认放到对应 Layer 的最上层。
- UILayer 只决定层级归属，不自动决定遮罩、阻断底层交互或禁用其他 UI。

## 04. UIInitializer 与 SceneInitializer

### 4.1 UIInitializer

UIInitializer 属于项目级 Bootstrap，在 UIManager 生命周期内初始化一次。

职责：

1. 显式取得 UIRegistryConfig。
2. 显式创建并注册 ViewModelFactory。
3. 显式注册 UI Definition。
4. 检查 UIId、UIType、View、ViewModel、Args、TResult 与 Factory 契约。
5. 两个 Registry 全部验证通过后统一提交。
6. 初始化完成前 UIManager 不接受正常 UI 创建请求。

不建立独立 FactoryInitializer，不使用场景扫描或反射注册。

### 4.2 SceneInitializer

SceneInitializer 属于场景装配入口：

1. 显式取得 Canvas 与 LayerRoot 引用。
2. 创建当前场景 UIContext。
3. 创建当前 Context 对应的 SceneUIRequestGateway。
4. 将 Gateway 与 Context 关联。
5. 调用 UIManager.RegisterContext，取得 UIContextHandle。
6. 场景卸载时按第 26 节协调 Controller、Gateway 与 UIManager。

PersistentUIContext 独立注册，不隐式借用普通场景的 Gateway 或 LayerRoot。

## 05. UIContext 与场景隔离

1. UIContext 是普通 C# 对象，由 SceneInitializer 显式创建，UIManager 管理其注册关系。
2. UIContext 至少持有当前 Context 的 UIContextHandle、Canvas/LayerRoot 引用及可选 SceneUIRequestGateway。
3. UIContext 不依赖具体 Scene Controller 类型；Gateway 只暴露明确的请求接口。
4. UIContext 状态为 Registered、Unregistering、Unregistered。
5. Registered 才接受新的 UI 请求；Unregistering 开始后拒绝新请求；Unregistered 后 Handle 永久失效。
6. 多个场景 Context 可以并存；一个 Context 的注销不得销毁其他 Context 的 UI 实例。
7. PersistentUIContext 是独立 Context，不默认转发到任一场景 Controller。
8. 每次 UIManager Open 请求都必须显式指定 UIContextHandle；不使用隐式“当前场景 Context”或全局默认 Context。

## 06. ViewModelFactory 与创建期依赖

### 6.1 Factory 契约

```csharp
public interface IViewModelFactory<TViewModel, TArgs>
{
    TViewModel Create(
        TArgs args,
        ViewModelCreationContext context
    );
}
```

`Create` 接口接收纯数据 Args 与创建期依赖上下文。Factory 本身通过构造函数注入稳定的项目级依赖，不保存某个场景的 Controller、UIContext 或请求 Gateway。

FactoryRegistry 每种 ViewModel 类型注册一个 Factory。每次 Create 都创建新的 ViewModel，不缓存创建结果。

### 6.2 ViewModelCreationContext

```csharp
public readonly struct ViewModelCreationContext
{
    private readonly IUIOverlayRequests _overlayRequests;
    private readonly IPanelNavigationRequests _panelNavigationRequests;

    internal ViewModelCreationContext(
        IUIOverlayRequests overlayRequests,
        IPanelNavigationRequests panelNavigationRequests)
    {
        _overlayRequests = overlayRequests;
        _panelNavigationRequests = panelNavigationRequests;
    }

    public bool TryGetOverlayRequests(
        out IUIOverlayRequests requests)
    {
        requests = _overlayRequests;
        return requests != null;
    }

    public bool TryGetPanelNavigationRequests(
        out IPanelNavigationRequests requests)
    {
        requests = _panelNavigationRequests;
        return requests != null;
    }
}
```

该上下文只提供明确列出的可选创建期能力，不提供 `Resolve<T>()`、服务字典或通用 Service Locator。

- `IUIOverlayRequests`：当前 Context 的 Modal/Banner 请求能力。
- `IPanelNavigationRequests`：当前 Context 的 Panel 导航请求能力。

ViewModel 只获取自身确实需要的接口。不得接收整个 UIContext、UIManager 或具体 Controller。

### 6.3 Args

Args 是创建某个 UI 实例时的只读纯数据输入：

- 不携带 System、Manager、View、Controller、UIContext 或请求 Gateway。
- 不保存持续变化的业务权威状态。
- 无参数使用 `EmptyArgs`。
- SingleInstance 已存在时重复 Open 不重新应用 Args。
- MultipleInstances 每个实例拥有独立 Args。
- 已存在实例需要更新内容时，调用 ViewModel 明确的更新入口。

## 07. View、ViewModel 与 Model

### 7.1 View

View 是 Unity MonoBehaviour，负责：

- 持有 Inspector 显式绑定的控件引用。
- 显示 ViewModel 提供的展示状态。
- 创建并持有自身 BindingScope。
- 通过 OneWay/TwoWay/Command 等绑定接收数据及上报用户输入。
- 提供 Bind、SuspendBindings、ResumeBindings、Unbind 生命周期入口。

View 不查询全局权威业务状态，不直接调用完整业务用例，不负责 ViewModel 的最终销毁。

### 7.2 ViewModel

ViewModel 是普通 C# 对象，负责：

- 页面展示状态及用户输入状态。
- 可观察属性、集合与 Command。
- 将业务查询结果组织成适合页面展示的属性或集合。
- 按需订阅 EventSystem，并拥有自身订阅关系。
- 直接调用业务 System，处理请求结果。
- 按需使用当前 UIContext 的导航或 Overlay 抽象请求接口。

ViewModel 不引用 Unity 控件、GameObject、View、UIManager 或 Controller。

### 7.3 Model 与权威业务状态

Model 沿用项目已有业务对象、RuntimeData、Snapshot 等契约。不得为了配齐 MVVM 名称而为每个页面新增一份 Model。

ViewModel 通过所属 System 获取权威业务状态、提交业务请求。不得通过直接修改 Model 或 RuntimeData 绕过 System 的业务入口和状态提交契约。

### 7.4 ObservableObject

需要属性通知的 ViewModel 可以继承 ObservableObject。属性值实际发生变化时才触发 `PropertyChanged`；值未变化时不重复通知。

ObservableObject 不承担 Unity 控件访问、线程切换、业务事件管理或资源管理。

## 08. ViewModel 生命周期

ViewModel 按需实现：

```csharp
public interface IViewModelLifecycle
{
    UniTask ActivateAsync(CancellationToken cancellationToken);
    void Deactivate();
}
```

`IDisposable` 仅在 ViewModel 确实拥有需要最终释放的资源时实现，不强制空实现。

生命周期约定：

| 阶段 | 行为 |
|---|---|
| Create | Factory 创建新 ViewModel |
| ActivateAsync | 建立业务事件订阅、读取最新状态、执行必要初始化 |
| Deactivate | 同步标记当前激活周期失效、解除页面订阅、请求取消页面专属任务 |
| Dispose | 确保 Deactivate，释放 ViewModel 自身最终资源并永久失效 |

每次 Activate 对应独立有效周期。重复 Activate 不重复建立订阅；Deactivate/Dispose 必须幂等。Dispose 后不允许再次 Activate。

Activate 的状态同步顺序：

1. 建立本激活周期所需的业务事件订阅。
2. 向所属 System 查询当前权威状态。
3. 如果查询期间收到会影响本次展示状态的事件，标记需要刷新；必要时重新查询或按已确认的数据契约合并状态。
4. 确保旧查询结果不会覆盖较新的业务状态。

不得依赖事件历史重放补齐当前状态，也不得丢弃已经成立的业务事件。

页面专属查询、预览及输入验证任务由 ViewModel 拥有，使用当前激活周期的 CancellationToken；Deactivate 同步使激活周期失效并请求取消。已由 System 接管的业务操作遵循 System 的业务执行契约，不把 ViewModel 的激活令牌自动作为业务取消令牌。Deactivate 不等待所有页面任务结束；任务所有者仍须观察取消、异常并完成必要清理。ViewModel 自身的 CancellationTokenSource 不得在仍被任务使用时提前 Dispose，由实际任务所有者在任务完成必要清理后释放。

## 09. View 与 BindingScope 契约

```csharp
public interface IView<TViewModel>
{
    void Bind(TViewModel viewModel);
    void SuspendBindings();
    void ResumeBindings();
    void Unbind();
}
```

- 每个 View 独立创建并持有一个 BindingScope。
- BindingScope 是普通 C# 对象，实现 IDisposable。
- View 不强制实现 IDisposable。
- UIManager 显式协调 View 与 ViewModel 生命周期。
- Unity 的 Awake、OnEnable、OnDisable、OnDestroy 只作为自身组件初始化或安全保障，不替代显式生命周期调用。

BindingScope 状态：

- Active：绑定有效。
- Suspended：暂时停止订阅及更新，保留绑定定义。
- Disposed：永久释放，不允许恢复。

## 10. BindingScope 与绑定对象

BindingScope 管理单个 View 的属性绑定、控件事件、命令状态、集合通知和验证通知。

内部绑定对象统一实现：

```csharp
internal interface IBinding : IDisposable
{
    void Suspend();
    void Resume();
}
```

BindingScope 不管理 ViewModel 的 EventSystem 业务订阅，不销毁 ViewModel，不负责 Unity GameObject 创建或销毁。Suspend、Resume 与 Dispose 必须具备明确的重复调用语义；Dispose 幂等，Disposed 后不允许再次恢复。

生命周期：

| 操作 | 处理 |
|---|---|
| Bind | 创建绑定对象、建立订阅、执行首次同步 |
| Suspend | 解除自身订阅并暂停目标更新 |
| Resume | 重新订阅，并以 ViewModel 当前值重新同步 |
| Dispose | 解除所有自身订阅、释放绑定对象及持有引用 |

Resume 不得用控件残留值覆盖 ViewModel；双向绑定恢复时也以 ViewModel 当前状态为权威初始值。

## 11. 属性绑定声明与方向

第一阶段支持：

- OneWay：默认模式，ViewModel → View。
- TwoWay：ViewModel ↔ View。
- OneTime：可由 OneWay 首次同步满足，不单独建立运行模式。
- OneWayToSource：第一阶段不作为独立模式。

绑定由 View 显式声明，使用泛型、Getter、Setter 与 `nameof`，不使用反射或自动扫描。

示例：

```csharp
scope.BindOneWay(
    source: viewModel,
    propertyName: nameof(viewModel.Title),
    getter: vm => vm.Title,
    targetSetter: value => titleText.text = value
);
```

TwoWay 通过 IValueAdapter：

```csharp
scope.BindTwoWay(
    source: viewModel,
    propertyName: nameof(viewModel.PlayerName),
    getter: vm => vm.PlayerName,
    setter: (vm, value) => vm.PlayerName = value,
    target: new TMPInputFieldAdapter(nameInput)
);
```

TwoWay 更新优先使用 Unity 控件的无通知赋值 API，例如 `SetTextWithoutNotify`、`SetIsOnWithoutNotify`，避免通知循环。必要时可在局部绑定中抑制回调，不建立全局循环抑制系统。

## 12. Unity UI ValueAdapter

```csharp
public interface IValueAdapter<TValue>
{
    TValue GetValue();
    void SetValueWithoutNotify(TValue value);
    IDisposable SubscribeValueChanged(Action<TValue> callback);
}
```

职责仅限：

1. 读取控件值。
2. 无反向通知地设置控件值。
3. 订阅用户输入变化，并提供解除订阅的能力。

Adapter 是普通 C# 对象，不继承 MonoBehaviour，不持有业务状态，不创建或销毁 Unity 控件，不依赖 ViewModel、Controller、Manager 或 System。

第一阶段按实际控件需要实现，例如 TMP_InputField、Toggle、Slider、TMP_Dropdown。OneWay 显示绑定可直接使用类型安全 Setter，不强制为所有显示控件建立 Adapter。

## 13. Converter 数据转换

单向转换：

```csharp
public interface IValueConverter<TSource, TTarget>
{
    bool TryConvert(TSource source, out TTarget target);
}
```

双向转换：

```csharp
public interface ITwoWayValueConverter<TSource, TTarget>
    : IValueConverter<TSource, TTarget>
{
    bool TryConvertBack(TTarget target, out TSource source);
}
```

Converter 只负责纯数据转换：

- 不持有业务状态。
- 不访问 Unity 控件。
- 不调用 System。
- 不修改 ViewModel。
- 不订阅事件。
- 不产生业务副作用。

`TryConvert` / `TryConvertBack` 返回 false 属于预期转换失败，不调用目标 Setter、不自动使用默认值、不覆盖旧值，也不自动产生 Validation 错误。

格式、文化区域和空值处理按具体 Converter 契约明确提供，不隐式依赖不确定的全局状态。不建立 ConverterRegistry。

## 14. Validation 数据验证

按需使用 .NET 原生 `INotifyDataErrorInfo`，不重复建立自定义验证接口。

- ViewModel 管理表现层输入错误。
- `HasErrors` 表示整体错误状态。
- `ErrorsChanged` 通知错误变化。
- `GetErrors(propertyName)` 读取对应错误；空或 null 属性名按原生接口语义获取实体级错误。
- 一个属性可以有多条错误。
- 错误集合由 ViewModel 管理，不向外暴露可变集合。
- 错误实际变化时触发 ErrorsChanged；HasErrors 变化时同步触发 PropertyChanged(nameof(HasErrors))。

BindingScope 提供独立 `BindValidation`，读取初始错误、订阅 ErrorsChanged，并通过 View 提供的 Setter 更新错误表现。

输入格式与页面表现校验由 ViewModel 管理；权威业务校验仍由 System/Model 按既有业务职责执行。Command 是否因 HasErrors 禁用由 ViewModel 显式纳入 CanExecute，不自动耦合。

## 15. Binding Diagnostics

绑定诊断由 BindingScope 与具体 Binding 对象承担识别责任，复用现有 LogSystem 统一记录，不建立 BindingDiagnosticsManager/System。

区分：

| 情况 | 处理 |
|---|---|
| 正常属性、集合、命令通知 | 不记录错误 |
| Converter 返回 false | 预期转换失败，不记录程序错误 |
| Validation 存在错误 | 正常验证结果，不记录为框架异常 |
| CanExecute 返回 false | 正常命令状态 |
| 必需绑定引用缺失、声明不符合契约 | 配置错误，明确报告 |
| Setter、Adapter、Converter 意外抛出异常 | 按绑定粒度捕获并诊断 |
| Suspend/Resume/Dispose 清理异常 | 记录实际失败，继续清理其他独立绑定 |

诊断上下文按需包含 View 类型、ViewModel 类型、绑定类型、源属性、目标组件和执行阶段（InitialSync、SourceChanged、TargetChanged、Suspend、Resume、Dispose），保留原始异常信息。不得记录密码、实际用户输入等敏感业务数据。

绑定执行异常按绑定粒度隔离。某个独立 Binding 失败时，不自动销毁整个 View 或 BindingScope；若集合操作映射异常导致后续索引状态不确定，不得盲目继续应用增量索引，应通过明确的 Reset/Resume 同步边界重新对齐。一个异常由实际责任边界记录，避免重复日志。

局部绑定异常不得自动销毁整个 View 或禁用整个 BindingScope；不能安全继续或实际状态未知时，应按真实失败契约报告，不静默恢复或重试。

## 16. Command 与 Unity Button 绑定

使用原生 `ICommand`，异步扩展为：

```csharp
public interface IAsyncCommand : ICommand, INotifyPropertyChanged
{
    bool IsRunning { get; }
    bool CanBeCanceled { get; }
    bool IsCancellationRequested { get; }
    void Cancel();
}
```

实现：

- `RelayCommand`、`RelayCommand<T>`。
- `AsyncRelayCommand`、`AsyncRelayCommand<T>`。

命令目标适配：

```csharp
public interface ICommandTargetAdapter
{
    IDisposable SubscribeExecute(Action callback);
    void SetCanExecute(bool canExecute);
}
```

第一阶段实现 ButtonCommandAdapter，负责 Button 点击事件订阅和 `interactable` 同步。

BindingScope 提供：

```csharp
void BindCommand(
    ICommandTargetAdapter target,
    ICommand command,
    Func<object> parameterProvider = null
);
```

参数提供器在执行时读取最新参数；一次点击中的 CanExecute 与 Execute 使用同一份参数。无参数时传 null。

命令绑定规则：

1. 初次绑定时订阅点击事件及 CanExecuteChanged，并同步当前 CanExecute。
2. CanExecute 必须无副作用且允许重复调用。
3. ViewModel 的 CanExecute 条件变化时，应按命令契约触发 CanExecuteChanged。
4. 点击时重新获取参数并重新检查 CanExecute。
5. 命令绑定期间由 CommandBinding 负责同步 Button.interactable。该绑定有效期间，不应由其他脚本并行写入同一 interactable 属性；其他独立禁用条件应纳入 ViewModel 的 CanExecute 条件。
6. 同一交互目标不允许多个命令绑定重复响应同一操作。
7. CanExecute 或参数提供器意外抛出异常时，不执行命令并记录绑定诊断；保留最后一次有效的 Button.interactable 状态，不自动改写其他 UI 状态。
8. 不使用全局 CommandManager。
9. 不调用 RemoveAllListeners，只解除自身添加的监听，保留 Inspector 持久化 UnityEvent。
10. Suspend/Dispose 解除自身监听；Resume 重新订阅并同步状态。
11. BindingScope Dispose 不销毁 ICommand，也不自动取消正在执行的命令。

## 17. AsyncRelayCommand 与异步任务生命周期

AsyncRelayCommand 使用 UniTask，默认禁止同一命令并发执行，不排队。命令自身负责当前执行状态、协作式取消、异常观察及本次执行 CTS 的清理。

- CommandBinding 不等待 UniTask，不创建 async void。
- View 隐藏或 BindingScope Suspend/Dispose 不自动调用 Cancel。
- ViewModel Deactivate 不无条件取消全部 AsyncRelayCommand。
- 页面专属查询、预览及验证任务由 ViewModel 管理，在 Deactivate 时请求取消。
- 已由 System 接管的购买、保存、领取等业务操作不因页面关闭或 ViewModel Dispose 自动取消。
- 业务取消只按 System 明确的取消契约执行。

ViewModel Dispose 不等待所有 AsyncRelayCommand 完成。仍在执行的命令必须继续观察完成、取消及异常；完成后的续体不得再修改已失效 ViewModel 状态、访问已销毁 View/BindingScope 或向已注销 Context 发起请求。

命令自己的 CTS 在对应执行最终结束后清理；ViewModel 激活周期 CTS 在其拥有的任务完成必要清理后释放。不得提前释放仍被任务使用的令牌源。AsyncRelayCommand 默认不额外实现 IDisposable，不建立全局任务管理器或统一 IAsyncDisposable 体系。AsyncRelayCommand 负责观察执行异常，并按明确契约交给 ViewModel 提供的异常处理回调或所属执行边界记录；正常业务失败使用 Result 表达，不用异常代替业务结果。

如果命令执行委托在 ViewModel Dispose 后仍有异步续体，续体只能完成已开始操作的观察、命令内部状态收尾和资源清理；不得继续访问已 Dispose 的 ViewModel 状态或 UI。命令必须持续观察最终异常，不因 ViewModel 销毁而遗留无人观察的 UniTask。

## 18. CollectionBinding 与集合适配

ViewModel 内部使用 `ObservableCollection<T>`，对外使用 `ReadOnlyObservableCollection<T>`。集合结构变化使用 `INotifyCollectionChanged`，集合元素自身属性变化使用 `INotifyPropertyChanged`。

集合适配契约：

```csharp
public interface ICollectionViewAdapter<TItem>
{
    void Attach(IReadOnlyList<TItem> source);
    void Insert(int index, TItem item);
    void Remove(int index, TItem oldItem);
    void Replace(int index, TItem oldItem, TItem newItem);
    void Move(int oldIndex, int newIndex, TItem item);
    void Reset();
    void Suspend();
    void Resume();
    void Detach();
}
```

CollectionBinding 负责订阅集合变化并转换为列表操作；ListView 负责实际 ItemView、身份映射、布局、对象池及虚拟化。

| 集合 Action | 处理 |
|---|---|
| Add | Insert；仅在需要显示时创建或租用 ItemView |
| Remove | 解除对应 ItemView 绑定后回收或销毁 |
| Replace | 根据身份决定保留 View 并重新绑定，或替换实例 |
| Move | 保留 ItemView 与 BindingScope，只调整位置 |
| Reset | 按完整集合与身份重新对齐，不机械地全部销毁重建 |

CollectionBinding 不直接操作 GameObject；ViewModel 不知道 ListView；ListView 不直接订阅 ViewModel 集合。CollectionBinding 不逐项订阅 ItemViewModel.PropertyChanged；每个 ItemView 自身的 BindingScope 负责当前租用项的属性绑定。

`Attach` 建立集合关联并完成初始同步；`Resume` 重新订阅并以当前完整集合重新同步；`Detach` 解除集合订阅并释放关联引用。`Suspend` 期间不应用集合通知。

## 19. 列表项身份、排序与交互语义

Index 只表示当前位置，不是身份。

- ItemViewModel 默认按对象引用识别。
- ItemDisplayData 优先使用已有稳定标识，不强制所有数据新增 ItemId。
- Reset 时按身份匹配；身份不明确或重复导致无法可靠区分时，不通过 Index 猜测复用关系。
- Replace 若逻辑身份相同但实际 ViewModel 对象已更换，可以保留 ItemView GameObject，但必须 Dispose 旧 BindingScope 并为新 ViewModel 建立新绑定。
- 可按实际契约提供 `IEqualityComparer<TItem>`。
- 列表顺序以 ViewModel 集合顺序为准，Adapter 不自行排序。
- Move 保留逻辑选中身份。
- Remove 不自动选择下一项。
- Reset 尽可能保留仍然存在的选中项。
- 不自动滚动到底部或重置滚动位置。
- 不改变现有 UI 布局、交互及滚动契约。

## 20. ItemView 对象池化与虚拟化

对象池化与虚拟化是独立手段：

| 列表情况 | 默认策略 |
|---|---|
| 小型、低频变化列表 | 直接创建和销毁 |
| 高频新增/删除列表 | 按实际收益考虑对象池 |
| 大型滚动列表 | 按实际规模考虑虚拟化 |
| 大型且高频滚动列表 | 可以组合虚拟化与实例复用 |

不设置统一数量阈值；依据数据规模、创建频率、ItemView 复杂度、内存占用和实际性能证据选择；虚拟化只创建可视区域及其缓冲区域所需的 ItemView，不设置固定数量阈值。

ItemView 回收前：

1. 解除旧绑定。
2. Dispose 旧 BindingScope。
3. 清除旧 ViewModel 引用及本次租用的临时状态、事件订阅和回调。
4. 按对象池契约归还实例。

重新租用时：

1. 获取 ItemView 实例。
2. 建立新的 BindingScope。
3. 绑定当前 ItemViewModel。
4. 同步最新状态。
5. 放入当前列表位置。

不复用旧 BindingScope，不因 ItemView 回池而销毁 ItemViewModel。优先复用项目已有 PoolManager/对象池，不建立全局 ListViewPool，不强制所有列表池化或虚拟化。

## 21. ItemViewModel 所有权与生命周期

- 父级 ViewModel 拥有其集合中的 ItemViewModel。
- ListView 管理 ItemView GameObject。
- CollectionBinding 管理集合通知。
- ItemView 拥有自身 BindingScope。
- ItemView 回收不改变 ItemViewModel 生命周期。
- 默认不允许多个父级 ViewModel 共享同一个 ItemViewModel；多个列表可以共享底层业务数据，但分别创建自己的 ItemViewModel。

集合变化时由父级 ViewModel 协调子 VM：

| 操作 | 子 VM 生命周期 |
|---|---|
| Add | 父级 Active 时，先完成必要激活准备，再加入集合；父级 Deactivated 时暂不激活 |
| Remove | Deactivate → 从集合移除 → Dispose |
| Replace | 准备新 VM；父级 Active 时先激活新 VM；再 Deactivate 旧 VM、替换集合项、Dispose 旧 VM |
| Move | 不改变 VM 生命周期 |
| Reset | 按身份协调保留、新增及移除的 VM；保留项不重复激活或销毁 |

父级 Activate/Deactivate/Dispose 分别协调当前拥有的子 VM。异步激活准备由父级明确的操作入口组织，不把异步等待隐藏在 ObservableCollection 通知回调中。

## 22. Scene Controller、导航请求与 PanelHistory

### 22.1 Controller 职责

Scene Controller 是所属场景的协调者，负责：

- 当前 Panel Handle。
- PanelHistory。
- FIFO NavigationQueue。
- Panel 导航请求。
- 当前场景 Modal/Banner 展示流程协调。
- 场景关闭准备。

Controller 不管理 UI 实例内部资源，不接管 ViewModel 业务命令，不作为 View 与 ViewModel 通信中间层。Unity 中 Controller 遵循场景级组件单例约定；同一场景可以存在多个职责不同的 Controller 类型，同类型 Controller 在同一场景实例内保持唯一。

### 22.2 Panel 导航请求接口

```csharp
public interface IPanelNavigationRequests
{
    UniTask<UIOperationResult> NavigateToAsync<TArgs>(
        UIId uiId,
        TArgs args,
        CancellationToken cancellationToken = default
    );

    UniTask<UIOperationResult> BackAsync(
        CancellationToken cancellationToken = default
    );
}
```

ViewModel 按需使用该接口，不直接依赖 Scene Controller 或 UIManager。`ClearHistoryAsync` 属于 Controller 场景管理能力，不暴露给普通 ViewModel。

### 22.3 PanelHistory

PanelHistory 使用 `Stack<UIInstanceHandle>`：

- NavigateTo 成功后将原当前 Panel Handle 压入历史。
- 同一 Handle 可以重复出现，表示真实访问记录。
- 当前页面重复导航不增加历史。
- Back 读取栈顶但不提前 Pop。
- 历史为空返回 NoHistory。
- ClearHistoryAsync 与 NavigateTo、Back 共用 FIFO NavigationQueue；只清历史记录，不关闭或销毁实例。
- Panel Destroy 必须由 Controller 协调；当前 Panel 先完成合法导航状态调整，再交由 UIManager 销毁。

### 22.4 NavigationQueue

每个 Scene Controller 独立持有 FIFO NavigationQueue。NavigateTo、Back、ClearHistoryAsync 共用队列；同一 Controller 同时只执行一个导航操作，不同 Controller 互不阻塞。不设置默认队列容量，不自动去重、合并或丢弃请求。

队列状态：

- Running：接受并执行请求。
- ShuttingDown：拒绝新请求，取消未执行项，协调当前操作到安全边界。
- Faulted：导航实际状态无法确认或回滚失败，暂停后续导航。

普通可预期失败保留导航状态并继续后续请求；意外异常或状态未知进入 Faulted，不自动恢复、重试或猜测历史状态。

取消语义：

- 尚未入队或已排队但尚未开始的请求，可以按请求契约取消。
- 已开始执行的导航默认不因调用方停止等待而中断，必须推进到安全边界。
- 调用方取消等待只影响自身等待，不自动撤销已开始的导航。
- 场景关闭时，Controller 拒绝新请求、取消未执行项，并协调当前操作到安全边界。

### 22.5 导航事务

NavigateTo：

1. 检查目标 Handle、Context 和当前状态；目标等于当前页面时无操作。
2. 打开或恢复目标页面。
3. 目标打开成功后关闭原当前页面。
4. 两步成功后提交 PanelHistory.Push(原页面) 和 CurrentPanelHandle = 目标页面。
5. 目标打开失败，保持原状态。
6. 原页面关闭失败，将目标页面恢复到本次操作前状态：原本隐藏的恢复 Hidden，本次新建的清理销毁。
7. 回滚失败或实际状态未知，NavigationQueue 进入 Faulted。

Back：

1. Peek 历史栈顶，不提前 Pop。
2. 恢复目标历史页面。
3. 关闭当前页面。
4. 两步成功后 Pop 历史栈并更新 CurrentPanelHandle。
5. 失败时恢复目标页面到操作前状态；回滚失败或状态未知进入 Faulted。

不建立 ForwardHistory，不自动合并、去重或丢弃导航请求。

## 23. Modal、Banner 与场景请求 Gateway

### 23.1 统一场景请求 Gateway

每个 UIContext 对应一个 `SceneUIRequestGateway`。它是普通 C# 对象，实现两个独立接口：

- `IUIOverlayRequests`
- `IPanelNavigationRequests`

Gateway 将请求转交所属 Scene Controller，不向 ViewModel 暴露具体 Controller、UIManager 或 UIContext。

```csharp
public interface IUIOverlayRequests
{
    UniTask<UIOperationResult<ModalSession<TResult>>>
        RequestModalAsync<TArgs, TResult>(
            UIId uiId,
            TArgs args,
            CancellationToken cancellationToken = default
        );

    UniTask<UIOperationResult> RequestBannerAsync<TArgs>(
        UIId uiId,
        TArgs args,
        CancellationToken cancellationToken = default
    );
}
```

Gateway 在 Context 注销或 Controller 开始关闭时失效，清除对 Controller 的委托引用。失效后请求返回明确的 ContextUnregistered 等失败结果，不转发到其他 Context。

### 23.2 ModalSession

Modal 使用 MultipleInstances，不进入 PanelHistory。每个 Modal 有独立 View、ViewModel、BindingScope 和 ModalSession。

`ModalSession<TResult>` 包含具体 Handle、单次等待的 `Completion`，并提供可取消的调用方等待入口：

```csharp
public UniTask<ModalSessionResult<TResult>> Completion { get; }

public UniTask<ModalSessionResult<TResult>> WaitAsync(
    CancellationToken cancellationToken
);
```

`Completion` 表示 Session 的真实终态；`WaitAsync` 的 CancellationToken 只取消当前调用方的等待。默认一个 Session 只有一个独立等待者；需要多个独立等待者时，必须采用明确支持多次等待的完成源实现。

Session 状态：

- Pending：等待用户结果或会话中断。
- Completed：已接受正常 TResult。
- Interrupted：因外部销毁、Context 注销等原因中断。

UIManager 是 Session 终态唯一裁决者。所有终态转换在 Unity 主线程执行；第一个被 UIManager 接受的终态转换获胜，后续提交不得改变终态。

- 用户确认、用户取消均是正常 TResult。
- 外部 Destroy、Context 注销属于 Interrupted。
- 调用方取消 WaitAsync 只取消自身等待，不改变 Session、不关闭 Modal。
- RequestModalAsync 的 CancellationToken 只作用于打开请求阶段；Session 返回后不再控制 Session 生命周期。
- Completion 默认按单个调用方等待设计；不默认支持多个独立消费者重复等待同一 UniTask。
- 正常结果被接受后默认启动 Modal Destroy；结果完成与 GameObject 销毁是两个独立生命周期。销毁失败不改变已完成的正常结果。
- Modal 可以同时存在多个实例，后打开实例默认位于同一 Layer 更上层；层级顺序不自动代表阻断底层交互。
- Close 只隐藏，不代表用户取消。
- 不自动增加遮罩、输入阻断、自动超时或全局 Modal 队列。

ModalViewModel 按需实现 `IModalResultSource<TResult>`，通过局部 C# event 提交结果；UIManager 负责适配和路由。

```csharp
public interface IModalResultSource<TResult>
{
    event Action<TResult> ResultSubmitted;
}
```

结果提交事件只表达 Modal 已提交的本次用户结果；UIManager 负责保证 Session 只完成一次。

### 23.3 Banner

Banner 使用 MultipleInstances，不进入 PanelHistory，不建立通用 TResult/ModalSession 机制。展示结束时机由实际表现流程所有者决定；Close 隐藏，Destroy 最终销毁；一次性展示流程结束后默认销毁。多个 Banner 可以同时存在。不默认引入全局通知队列、自动合并或自动超时。

## 24. UIManager 实例 API 与状态机

UIManager 是项目级 MonoBehaviour 单例，负责 UI 定义查找、实例注册、实例创建、打开、关闭、销毁、层级及资源取得关系协调。

核心操作：

- `OpenAsync(...)`
- `CloseAsync(UIInstanceHandle)`
- `DestroyAsync(UIInstanceHandle)`
- 按已有 Handle 重新打开隐藏实例
- `UnregisterContextAsync(...)`

UIManager 不负责 PanelHistory、NavigationQueue 或导航目标决策。所有 Open 请求都显式指定 UIContextHandle；Open 成功后才向调用方返回有效 UIInstanceHandle。支持按已有 Handle 重新打开隐藏实例。

### 24.1 UIInstanceState

正常状态：

- Loading
- Opening
- Open
- Closing
- Hidden
- Destroying

异常状态：

- Faulted：实际实例状态或清理结果无法确认。

Destroyed 不作为长期状态；销毁完成后从 UIInstanceRegistry 移除记录并使 Handle 失效。

### 24.2 状态转换

| 当前状态 | 操作/结果 | 下一状态 |
|---|---|---|
| 不存在 | Open | Loading |
| Loading | 创建准备完成 | Opening |
| Opening | 打开成功 | Open |
| Open | Close | Closing |
| Closing | 关闭成功 | Hidden |
| Hidden | Open | Opening |
| Open/Hidden | Destroy | Destroying |
| Loading/Opening | Destroy | 协调创建中止并清理 |
| Destroying | 销毁及资源清理完成 | 移除 Registry 记录 |
| 任意有效状态 | 无法确认实际状态 | Faulted |

Faulted 禁止正常 Open/Close，不自动恢复或重试；只允许按实际所有权执行明确的最终清理，不重复已经完成或结果未知的释放操作。

### 24.3 单实例操作仲裁

- 每个 UI 实例独立仲裁生命周期操作。
- 同一实例不允许多个生命周期过渡同时修改状态。
- 重复 Close 合并。
- 重复 Destroy 共享同一销毁过程。
- Closing 收到 Open：等待关闭到达安全边界后重新打开。
- Destroy 优先于尚未执行的普通生命周期请求。
- Destroying 不可恢复。
- 不同实例互不阻塞。
- 不建立全局 UI 操作队列。

同 Context SingleInstance 并发 Open 合并为同一创建过程；单个等待者取消只取消自身等待，全部等待者取消后才取消尚未完成的实例创建。MultipleInstances 的取消只影响对应实例创建。底层共享 Prefab 资源加载及取消由 AssetSystem 按资源所有权契约处理。已打开 UI 不因原 Open token 取消而自动关闭。SingleInstance 已存在时重复 Open 不重新应用 Args；需要更新现有实例时由 ViewModel 明确提供更新操作；MultipleInstances 每个实例使用独立 Args。

### 24.4 UIManager 对外操作契约

主要公开操作：

```csharp
UniTask<UIOperationResult<UIInstanceHandle>> OpenAsync<TArgs>(
    UIContextHandle contextHandle,
    UIId uiId,
    TArgs args,
    CancellationToken cancellationToken = default
);

UniTask<UIOperationResult<UIInstanceHandle>> OpenAsync(
    UIInstanceHandle handle,
    CancellationToken cancellationToken = default
);

UniTask<UIOperationResult> CloseAsync(UIInstanceHandle handle);
UniTask<UIOperationResult> DestroyAsync(UIInstanceHandle handle);
```

`OpenAsync` 必须显式指定 ContextHandle；按已有 Handle 重新打开用于恢复对应隐藏实例。预期失败通过 UIOperationResult / UIOperationResult<T> 与 UIOperationFailure 表达。重复操作若已经满足目标状态，可以按实际契约返回成功。正常取消遵循 UniTask/CancellationToken 契约；意外异常按实际责任边界处理，不转换成虚假成功。

## 25. UI 创建、关闭、恢复与销毁顺序

### 25.1 首次创建

采用已确认的激活 Prefab 方案：

1. UIManager 检查 UIId 与 Context。
2. 通过 AssetSystem 取得 Prefab 资源关系。
3. ViewModelFactory.Create(args, creationContext) 创建 ViewModel。
4. ViewModel.ActivateAsync 完成必要激活。
5. Instantiate 正常激活的 Prefab。
6. Unity 正常执行 Awake、OnEnable。
7. 在同一 Unity 主线程调用链中同步执行 View.Bind。
8. 初次绑定同步完成后进入 Open。

Instantiate 与 Bind 之间不得插入 await 或跨帧等待，保证首次正常渲染前完成绑定。

Awake 只负责 View 自身基础初始化；OnEnable 只负责本地组件启用行为，不执行绑定、ViewModel 激活或业务订阅；Start 不作为依赖注入或初始化入口。

### 25.2 Close

1. 状态进入 Closing。
2. BindingScope.Suspend。
3. ViewModel.Deactivate。
4. 隐藏 GameObject。
5. 状态进入 Hidden。

Close 保留 View、ViewModel、BindingScope 及 Prefab 资源取得关系；不销毁实例，不释放 Prefab 资源。

### 25.3 Reopen

1. 状态进入 Opening。
2. ViewModel.ActivateAsync。
3. GameObject.SetActive(true)，Unity 执行 OnEnable。
4. 同步执行 BindingScope.Resume。
5. 以 ViewModel 当前状态重新同步。
6. 状态进入 Open。

恢复阶段不插入跨帧等待。

### 25.4 Destroy

1. 确保 ViewModel 已 Deactivate。
2. View.Unbind，最终 Dispose BindingScope。
3. ViewModel.Dispose。
4. Destroy View GameObject。
5. 确认 Unity 对象实际完成销毁。
6. 释放该 UI 实例对应的 Prefab 资源取得关系。
7. 从 UIInstanceRegistry 移除记录，使 Handle 失效。

OnDisable/OnDestroy 只作安全保障，不替代 UIManager 显式协调。

### 25.5 创建、恢复与销毁失败清理

| 失败阶段 | 清理要求 |
|---|---|
| Prefab 资源取得失败 | 清理加载操作及创建记录 |
| Factory.Create 失败 | 释放本次已取得的 Prefab 资源关系 |
| ActivateAsync 失败或取消 | 清理已建立的订阅和页面专属任务，按实际创建所有权 Dispose ViewModel |
| Instantiate 失败 | Deactivate/Dispose 已创建 ViewModel，释放资源取得关系 |
| Bind 失败 | 清理部分绑定、Deactivate/Dispose ViewModel、销毁已创建实例，确认实例销毁后释放资源 |
| Resume 失败 | 按实际状态恢复 Hidden，无法确认时进入 Faulted |
| Close 失败 | 状态可确认时返回原稳定状态或明确失败；状态未知时进入 Faulted |
| Destroy 清理失败 | 保留未完成的清理责任及必要引用，进入 Faulted，不重复释放结果未知的资源 |
清理必须按实际所有权执行。已完成的步骤不得重复执行；独立清理步骤应尽可能继续。清理失败不能报告为完整成功。

## 26. UIContext 注销与场景卸载

场景卸载由 SceneInitializer 协调，不让 UIManager 反向调用 Controller。

顺序：

1. SceneInitializer 调用 Scene Controller.BeginShutdown。
2. Controller 立即拒绝新导航请求、取消 NavigationQueue 中尚未执行的项目，并使所属 SceneUIRequestGateway 失效、清除 Controller 委托引用。
3. Controller 等待正在执行的导航到达安全边界。
4. SceneInitializer 调用 UIManager.UnregisterContextAsync。
5. UIManager 将 Context 标记为 Unregistering，拒绝新 UI 请求。
6. 取消未完成创建，协调正在执行的 UI 生命周期操作到安全边界。
7. Deactivate 所属 ViewModel，使激活周期失效并解除页面订阅。
8. 中断所有仍处于 Pending 的 ModalSession。
9. Dispose BindingScope 与 ViewModel。
10. 销毁所属 UI GameObject。
11. 释放各实例资源取得关系。
12. 移除 Context 注册记录，使 UIContextHandle 失效，标记 Unregistered。

ModalSession 中断通知在 ViewModel Deactivate 之后、实例最终销毁之前完成。注销不等待已经由 System 接管的业务操作结束。

正常场景卸载必须显式 await `UIManager.UnregisterContextAsync()` 完成后再结束场景卸载流程。Unity 的 OnDestroy 仅作同步安全兜底，不承担完整异步注销和资源释放流程。

## 27. 资源所有权与释放

| 对象/资源 | 所有者或管理者 | 释放责任 |
|---|---|---|
| UIRegistry / UIDefinition | UIInitializer / UIRegistry | 按项目级 Registry 生命周期清理 |
| ViewModelFactory | ViewModelFactoryRegistry | Registry 生命周期 |
| ViewModel | UIManager 协调创建后的运行生命周期 | Deactivate / Dispose |
| BindingScope | View | View.Unbind / Dispose |
| UI GameObject 实例 | UIManager | UIManager Destroy |
| Prefab 原始资源 | AssetSystem | AssetSystem 按实际后端契约释放 |
| 单个 UI 实例资源取得关系 | UIManager 记录并协调 | 实例销毁后交 AssetSystem 释放 |
| ItemView | ListView / 实际对象池所有者 | 归还或最终销毁 |
| ItemViewModel | 父级 ViewModel | 父级生命周期协调 |

每个 UI 实例具有独立逻辑资源取得关系；底层共享资源及真实句柄由 AssetSystem 管理。UIManager 不重复实现资源缓存或引用计数。

Close 不释放资源。Destroy 必须在 GameObject 实际销毁后，再按 AssetSystem 当前后端契约释放对应资源关系。不得机械假定所有后端使用同一个 Release API。

如果对象池保留 ItemView 实例，其资源取得关系必须由实际池所有者维持到实例最终销毁，不得因父页面关闭或销毁而提前释放仍在使用的 Prefab 资源。

## 28. Unity 主线程与线程安全

绑定体系采用主线程亲和性，不将整个框架设计为多线程安全系统。

必须在 Unity 主线程执行：

- View、BindingScope 及所有 UI Adapter 的访问。
- Unity UI 控件读取和写入。
- 与 UI 绑定的 PropertyChanged、CollectionChanged、ErrorsChanged、CanExecuteChanged 通知。
- UIManager 实例及生命周期操作。
- Controller 导航及 UIContext 生命周期操作。

UniTask、Task、协程和事件回调不自动保证后续代码处于 Unity 主线程。ViewModel 在后台工作完成后，必须显式切回主线程再修改绑定状态，例如使用 `UniTask.SwitchToMainThread()`。

EventSystem 不默认承担线程切换或 PlayerLoop 调度。后台线程发布事件时，监听者必须按实际分发线程处理；涉及 UI 的 ViewModel 更新必须显式切回主线程。

不在绑定框架中引入锁、全局 UI 更新队列、MainThreadDispatcher 或自动通知调度。开发期可以在 BindingScope 和 Adapter 关键入口进行轻量主线程断言。

## 29. 异常、失败与诊断边界

- 可预期 UI 操作失败使用 UIOperationResult / UIOperationResult<T> 与明确 UIOperationFailure 表达。
- 意外异常按实际责任边界捕获、传播和记录，不吞异常、不伪装为普通失败。
- 绑定异常按第 15 节 Binding Diagnostics 的绑定粒度局部隔离；正常转换失败、Validation 错误、CanExecute=false 不作为程序异常。
- 导航普通失败保留状态并继续队列；回滚失败或实际状态未知使 NavigationQueue 进入 Faulted。
- UI 实例状态或资源释放结果无法确认时进入 UIInstanceState.Faulted。
- Context 注销清理失败时保留尚未完成的清理责任及必要引用，不报告虚假成功。
- 独立清理步骤应尽可能继续；不得重复释放或提前释放其他合法使用者仍需的资源。
- 不自动重试、不自动恢复、不猜测业务或 UI 状态。

## 30. 禁止建立的平行机制

除非存在新的明确需求并经确认，不建立：

- Presenter 或 Controller/Presenter 混合角色。
- ModalController、BannerController。
- 全局 BindingManager、CommandManager、ValidationManager、ConverterRegistry。
- 全局 ListViewPool、CollectionManager。
- 默认 UI Prefab 对象池、隐藏 UI 自动超时、LRU 或自动淘汰机制。
- MainThreadDispatcher、全局 UI 更新队列。
- 全局 SessionManager、任务管理器、UIFlowManager。
- DI 容器、Service Locator、反射式自动绑定或自动注册。
- UI 专属资源缓存或重复资源引用计数系统。

## 31. 核心类型与接口索引

| 类型/接口 | 职责 |
|---|---|
| UIManager | 项目级 UI 实例及生命周期管理 |
| UIId / UIType / UILayer / InstancePolicy | UI 标识、类型、层级及实例策略 |
| UIRegistryConfig / UIDefinition / UIRegistry | 静态 UI 定义及运行时注册 |
| UIInstanceRegistry | 按 UIContext 隔离的实例注册 |
| UIInstanceHandle / UIInstanceState | UI 实例身份及状态 |
| UIOperationResult / UIOperationResult<T> / UIOperationFailure | UI 操作结果与预期失败 |
| ViewModelFactoryRegistry | 全局 Factory 注册 |
| IViewModelFactory<TViewModel,TArgs> / IViewModelFactoryEntry | 泛型 Factory 与内部异构适配 |
| ViewModelCreationContext | 创建期可选依赖 |
| UIInitializer | 项目级 UI 注册与初始化 |
| UIContext / PersistentUIContext / UIContextHandle | 场景级及持久化 UI 运行上下文 |
| SceneInitializer | 场景装配及卸载协调 |
| Scene Controller | Panel 导航及场景 UI 流程 |
| PanelHistory / NavigationQueue | 导航历史及 FIFO 队列 |
| SceneUIRequestGateway | Context-scoped 导航与 Overlay 请求 |
| IPanelNavigationRequests | Panel 导航请求 |
| IUIOverlayRequests | Modal/Banner 请求 |
| ModalSession<TResult> | Modal 结果会话 |
| ModalSessionResult<TResult> | Modal 终态结果 |
| IModalResultSource<TResult> | Modal 结果提交 |
| IView<TViewModel> | View 绑定生命周期契约 |
| IViewModelLifecycle | 可选 ViewModel 激活/停用契约 |
| ObservableObject / INotifyPropertyChanged | 可观察属性通知 |
| INotifyCollectionChanged | 集合结构变化通知 |
| INotifyDataErrorInfo | 验证错误通知 |
| BindingScope / IBinding | 绑定关系及订阅生命周期 |
| PropertyBinding / TwoWayBinding / CommandBinding / CollectionBinding / ValidationBinding | 内部绑定实现 |
| IValueAdapter<T> | TwoWay 控件适配 |
| ICommandTargetAdapter | 命令目标控件适配 |
| ICollectionViewAdapter<T> | 集合与列表适配 |
| IValueConverter<TSource,TTarget> / ITwoWayValueConverter<TSource,TTarget> | 单向与双向转换 |
| ICommand / IAsyncCommand | 同步与异步命令契约 |
| RelayCommand / RelayCommand<T> / AsyncRelayCommand / AsyncRelayCommand<T> | 同步与异步命令实现 |
| ObservableCollection<T> / ReadOnlyObservableCollection<T> | 可观察集合及只读暴露 |
| ListView / ItemView | 列表及实际 UI 实例 |
| ItemViewModel / ItemDisplayData | 列表项展示状态及纯展示数据 |

本索引用于定位职责，不要求所有项目机械创建每一种类型；是否拆分具体内部类仍按职责、复用及稳定契约确定。