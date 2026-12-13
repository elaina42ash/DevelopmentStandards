---
id: architecture.ui-architecture
title: UI 表现层架构规范
category: Architecture
scope: General
---

# UI 表现层架构规范

## 规范定位与适用范围

定义跨项目、跨引擎可复用的 UI 表现层角色、经典 MVVM 职责、依赖边界及场景协调原则。

本规范是 UI 表现层通用职责的主定义。Unity 的 MonoBehaviour、uGUI、BindingScope、UIManager、Prefab、UniTask 及场景生命周期具体实现，遵循 [Unity UI 经典 MVVM 架构与数据绑定规范](../Unity/UIMVVM.md)。Manager、System、Controller 等通用职责及单例作用域遵循[核心职责与单例规范](CoreRoles.md)。

本规范不规定具体业务页面、视觉样式、控件状态或交互行为。UI 状态、交互方式及界面结构变更授权遵循[UI 与交互变更授权规范](../Governance/UIChangeAuthorization.md)。

## 相关规范

### 基础依赖

- [核心职责与单例规范](CoreRoles.md)
- [数据类型与传递契约规范](DataContracts.md)

### 条件协作

- [UI 与交互变更授权规范](../Governance/UIChangeAuthorization.md)
- [Unity UI 经典 MVVM 架构与数据绑定规范](../Unity/UIMVVM.md)：仅 Unity 项目采用 uGUI 经典 MVVM 及其具体绑定实现时适用。
- [Unity UI 对象组织与交付规范](../Unity/UIObjects.md)：仅 Unity 项目涉及 UI GameObject 命名及层级时适用。
- [Unity Prefab 职责与封装规范](../Unity/Prefab.md)：仅 Unity 项目涉及 Prefab 封装及引用时适用。

## 01. 经典 MVVM 角色与职责

采用经典 MVVM 时，View、ViewModel、Model 分别承担完整职责，不通过 Presenter 或混合 Controller/Presenter 重新分配职责。

| 角色 | 职责 |
|---|---|
| Model | 现有业务模型、业务数据及其既有行为；不因页面展示需求复制成新的权威业务状态 |
| ViewModel | 页面展示状态、输入状态、展示数据组织、Command、按需业务事件订阅及所属 System 调用 |
| View | 页面显示、输入采集及通过绑定/命令契约向 ViewModel 提供交互 |
| Controller | 独立于 MVVM 的场景级协调角色，保留场景页面流程、导航及原有协调职责 |

### 1.1 View

View 负责展示 ViewModel 提供的状态，采集用户输入，并通过明确的属性绑定、双向绑定或 Command 契约将交互交给 ViewModel。

View 不自行获取全局权威业务状态，不执行完整业务用例，不实现领域规则，不作为业务状态提交入口。

### 1.2 ViewModel

ViewModel 组织页面所需的展示状态、输入状态、命令和展示数据。需要业务数据时，通过所属 System 的公开查询能力获取；需要执行业务时，通过所属 System 提交请求并根据实际结果更新展示状态。

ViewModel 可以按需订阅已经成立的业务事实事件，并负责自身订阅关系及页面激活生命周期。ViewModel 不直接依赖 Unity 控件、GameObject、View、UIManager 或具体 Controller。

### 1.3 Model 与权威业务状态

Model 沿用项目已有业务对象、RuntimeData、Snapshot 等数据契约。不得仅为配齐 MVVM 名称而为每个页面新增独立 Model。

ViewModel 不得通过直接修改 Model 或 RuntimeData 绕过所属 System 的业务入口、状态所有权及提交契约。Model 中的业务事实仍由其既有权威所有者管理。

## 02. View 与 ViewModel 的通信

1. View 与 ViewModel 之间通过明确的数据绑定、输入绑定及 Command 契约协作。
2. View 不需要将每个用户交互先上报给 Controller，再由 Controller 转交 ViewModel。
3. ViewModel 的属性变化由可观察属性通知机制表达；View 根据绑定关系更新显示。
4. 用户输入通过明确的 TwoWay 绑定或输入适配器更新 ViewModel 输入状态。
5. 用户操作通过 Command 契约交给 ViewModel；View 不调用完整业务用例。
6. 绑定框架的具体接口、生命周期、控件适配及线程约束按目标引擎的实现规范定义。

## 03. Controller 的独立职责

Controller 是场景级协调角色，不属于 MVVM 的 View 或 ViewModel 内部层级。

Controller 保留所属场景中的页面流程、导航、历史记录及其他原有场景级协调职责。采用 MVVM 不要求删除 Controller、改名为 Presenter，或将其职责并入 ViewModel。

Controller 不是 View 与 ViewModel 通信的必经中转层，不负责页面内部属性绑定、输入状态同步或 Command 执行。即使某个场景 Controller 的实际协调逻辑较少，也可以保留为薄的场景入口，不为了增加工作量而将其职责转移给 ViewModel。

Unity 项目中的 Controller 场景级组件单例及具体生命周期遵循[核心职责与单例规范](CoreRoles.md)；其他引擎按其场景、页面及对象生命周期映射，不强制采用 Unity 单例形式。

## 04. Presenter 与经典 MVVM 的边界

经典 MVVM 不建立 Presenter 作为 View 与 ViewModel 之间的中间层，不将 Controller 兼任 Presenter，也不将 Controller 改名为 Presenter。

Presenter-based 架构属于不同的表现层组织方案，不应与本规范定义的经典 MVVM 混合使用。若项目存在已经批准且仍然有效的其他表现层架构契约，应明确其独立适用范围，不得将其作为经典 MVVM 的隐式中间层。

## 05. 展示数据与业务状态边界

1. `DisplayData` 表示为界面展示准备的数据形态，可以由 ViewModel 或符合职责的数据映射能力组织。它是可选的数据形态，不是 View 与 ViewModel 之间必须存在的中间层。
2. 页面可以直接使用 ViewModel 的可观察属性与集合，不要求为每个 ViewModel 再创建一份 DisplayData。
3. DisplayData 的字段和结构服务于页面显示，不因包含业务数值而成为权威业务状态。
4. Snapshot 表达获取时点的只读业务状态快照；DisplayData 表达面向具体表现需求的数据结构，可以包含格式化、组合或派生后的展示字段。两者语义不同。
5. DisplayData 不得成为另一份独立裁决同一业务事实的权威状态；相关状态所有权约束遵循[状态提交与 Committer 规范](StateCommit.md)。

## 06. 依赖方向与生命周期

1. View 依赖其绑定契约和 ViewModel，不直接依赖业务 System 作为完整用例入口。
2. ViewModel 可以直接依赖所属 System 的公开业务能力，不经过 Controller。
3. ViewModel 不依赖 UIManager 或具体 Controller。需要请求场景导航或 UI 流程时，通过明确的、作用域受限的抽象能力协作；具体机制由引擎专项规范定义。
4. Controller 可以协调场景流程及 UI 实例管理能力，但不得重新实现领域规则、绕过 System 修改权威业务状态或接管 ViewModel 的绑定职责。
5. UI 实例管理者、场景 Controller、View、ViewModel 和 Model 的实例数量及生命周期应分别确定；一个角色的单例约束不自动传递给其他角色。
6. View 的显示生命周期、ViewModel 的激活生命周期及 System 业务操作的执行生命周期可以不同，不得仅因页面隐藏或销毁就自动取消已经由 System 接管的业务操作。
7. 分层方案必须明确职责承接、依赖关系、数据所有权及生命周期，避免同一业务操作由多个角色重复提交或处理结果。

## 07. 架构演进原则

1. 采用分层 UI 架构应基于数据绑定、展示状态、交互状态、异步流程、生命周期或稳定复用边界，不按类数量机械拆分。
2. 不要求每个页面都新增独立 Model、DisplayData 或其他配套类型。
3. 不因页面简单就把 View、ViewModel 与 Controller 混成一个角色；也不为形式完整而创建没有独立职责的空类。
4. 不得通过 Presenter、Controller 或其他中间层绕过已确认的 View 与 ViewModel 职责。
5. 已有项目的稳定表现层契约应受到保护；改变职责、依赖方向、公开接口或生命周期前，应说明实际影响并取得确认。
6. Unity 的经典 MVVM 具体实现及完整接口索引遵循 [Unity UI 经典 MVVM 架构与数据绑定规范](../Unity/UIMVVM.md)。