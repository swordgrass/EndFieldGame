## UI 具体功能模块分析

从配置、常量到管理器与面板执行流程，系统性梳理 UI 层。

### 配置与常量

- `UI/Panels/PanelConfig.lua`
  - 记录所有面板的基础配置与分类（名称、文件夹、层级 orderType、是否清屏、是否常驻、是否隐藏主相机等）。
  - `UIManager:InitPanelIds()`/`InitPanelConfigs()` 使用该表生成 `PanelId` 与 `m_panelConfigs`。
- `UI/Panels/RootConfig.lua`
  - 根节点划分：将面板绑定到对应 `Root`（如 Hud、Window、Popup 等），用于统一承载与层级隔离。
  - `UIManager:_InitRoots()` 根据该表加载 `Root` 预制体并构建 `panelName -> root` 映射。
- `Const/UIConst.lua`
  - 资源路径规范：`UI_PANEL_PREFAB_PATH`、`UI_PC_PANEL_PREFAB_PATH`、`UI_CONTROLLER_PANEL_PREFAB_PATH`、`UI_ROOT_PREFAB_PATH`。
  - 层级相关：`PANEL_ORDER_TO_PANEL_LEVEL`、`Types.EPanelOrderTypes`；
  - 交互与表现：光标模式、拖拽源/接受信息、FOV、时间常量、颜色、各系统图标路径等。

### 管理器：UIManager

- 入口：`UIManager = require_ex("Common/Core/UIManager")()`。
- 职责：
  - 面板 ID/配置注册；
  - 面板打开/关闭/显示/隐藏与动画回调；
  - 层级管理（按 `EPanelOrderTypes` 维护独立栈，支持动态重算与置顶）；
  - 输入分组、光标模式（含虚拟鼠标自动显示/隐藏）、多点触控策略；
  - 主/ UI 相机联动（全屏面板隐藏主相机、UI 相机 FOV 同步）；
  - 资源加载与 LRU、预加载与句柄释放；
  - 清屏/恢复（批量隐藏/显示一组面板）。
- 打开流程（简述）：
  1) 取 `cfg = m_panelConfigs[panelId]`；
  2) 选择并加载对应平台预制体（Controller/PC/Default）；
  3) 绑定 `LuaReference`，装配 `ctrl/model/view`；
  4) 注册消息、设置排序、播放动画、触发埋点与条件事件。

### 消息与红点

- `Common/Core/MessageManager.lua`：统一事件总线，支持分组注册、发送时挂起队列，发送完成后批处理，末尾触发 `RedDotManager:OnMessage`。
- `UI/RedDot/RedDotManager.lua` 与 `UI/RedDot/RedDotConfig.lua`：
  - 配置树（父子依赖）、`needArg`/`readLike` 语义、渗透等级；
  - 依据消息触发红点更新；
  - `GetRedDotState(name, arg)` 递归聚合子节点结果。

### 阶段（Phase）与 UI 的关系

- `Phase/PhaseConfig.lua` 定义各 Phase 关联的 `panels`、`fov`、`unlockSystemType`、`checkCanOpen` 等；
- `Common/Core/PhaseManager.lua` 在 Push/Pop 过渡中：
  - 可预加载目标 Phase 的 `panels`；
  - 进入/返回顶部时调整 UI 相机 FOV、特效 LOD、并通过 UIManager 执行必要的 UI 切换；
  - 通过消息广播 Phase 打开/关闭事件，便于 UI 响应。

### 面板结构范式

- 路径规范：`UI/Panels/<PanelName>/<PanelName>Ctrl.lua`、`...Model.lua`、预制体 `...Panel.prefab`；
- 典型职责：
  - Model：数据模型与服务访问；
  - Ctrl：生命周期与交互响应、消息订阅；
  - View：由 `LuaReference` 绑定的节点集合（通过 `WrapUIWidget`、`CSBindLuaRef` 提供便捷封装）。

### 平台差异与设备支持

- 预制体按平台分流（Controller/PC/Default）；
- 输入/光标策略跟随顶层面板配置自动切换；
- 虚拟鼠标与多点触控的统一门面，减少面板内判断分支。

### 小结

UI 层以“配置 + 常量 + 管理器 + 生命周期范式”保证规模化与一致性：
- 配置即入口（PanelConfig/RootConfig/PhaseConfig）；
- 管理器承载通用策略（层级/输入/相机/资源/清屏）；
- 面板内聚焦业务与交互，红点、引导等横切逻辑通过消息解耦。


