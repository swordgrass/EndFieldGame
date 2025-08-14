## Lua 功能模块分析

结合 `LuaScripts/` 目录与关键脚本，梳理客户端 Lua 层的模块边界与职责。

### 启动与桥接

- `Init.lua`：
  - 绑定 CS 命名空间（如 `CS.Beyond.*`、`UnityEngine`、`DG.Tweening` 等）。
  - 全局初始化：`Logger`、`LuaUpdate`、`TimerManager`、`CoroutineManager`、`MessageManager`、`UIManager`、`PhaseManager`、`RedDotManager`、`UIWidgetManager`。
  - 配置与常量：`LuaCfg.Tables`、`Const/*`、`Types`、`JsonConst`、`Language`、各类 `Utils`。
  - 第三方：`rapidjson`、`pb`、`protoc`、`lume`、`inspect`。
  - 完成后发出 `MessageConst.ON_LUA_INIT_FINISHED`。
- `InitFile/InitXlua.lua`：xLua 环境初始化与 `CS` 动态导入、hotfix 支持、metatable 构建等。

### 基础设施（Common/Core, Common/Utils, Const）

- Common/Core：
  - `Logger`、`LuaUpdate`、`TimerManager`、`CoroutineManager`、`MessageManager`（消息总线）、`UIManager`、`PhaseManager`、`UIWorldFreezeManager`、`UIWidgetManager` 等。
  - 面向 UI 与 Phase 的通用能力：输入组管理、面板层级、清屏/恢复、相机与光标策略、过渡动画回调。
- Common/Utils：
  - `UIUtils`、`FormatUtils`、`MapUtils`、`DungeonUtils`、`FactoryUtils`、`AttributeUtils` 等按领域的工具集。
- Const：
  - `UIConst`、`PhaseConst`、`MessageConst`、`LevelConst`、`FacConst` 等常量与路径定义、消息枚举。

### 系统层（LuaSystem/*）

- 管理器：`LuaSystem/LuaSystemManager.lua`
  - 初始化并注册各系统：
    - `FacLuaSystem`（工厂玩法域）
    - `AudioEventLuaSystem`（音频事件）
    - `HudFadeLuaSystem`（HUD 渐隐/过渡）
    - `CommonIntTriggerSystem`（通用交互触发）
    - `MainHudToastSystem`（吐司提示）
    - `GachaSystem`（抽卡域）
    - `LevelWorldUISystem`（关卡世界 UI）
    - `LoginCheckSystem`（登录检查）
    - `CommonTaskTrackSystem`（任务跟踪）
  - 生命周期：`OnInit`/`OnRelease`/`Clear` 由 `LuaSystemBase` 统一约束，内置计时器/协程/消息注册清理。

### 阶段/流程层（Phase/*）

- `PhaseManager`：
  - 基于 `PhaseConfig.lua` 的配置表驱动，生成 `phaseIds` 与配置缓存。
  - 阶段栈（`Stack`）+ 队列（`Queue`）管理：`OpenPhase`、`GoToPhase`、`PopPhase`、`ExitPhaseFast(To)`。
  - 过渡：`_DoPushTransition`/`_DoPopTransition`，支持 Fast 模式、面板预加载、FOV 切换、特效 LOD 开关。
  - 缓存：阶段 GameObject 资源异步预加载与缓存（`TryCacheGOByName`）。
- `Phase/*/Phase<Name>.lua`：各域具体实现（如 `Level`、`Map`、`Dialog`、`Inventory`、`Gacha*`、`Wiki` 等）。
- `Phase/Core/*`：基类与状态行为（`PhaseBase`、`PhaseItemBase`、`PhaseStateBehaviour`）。

### UI 层（UI/*）

- `UIManager`：
  - 面板 ID/配置注册来自 `UI/Panels/PanelConfig` 与 `UI/Panels/RootConfig`。
  - 打开流程：加载资源（按 Controller/PC/Default 选择路径）、绑定 `LuaReference`、装配 `Ctrl/Model/View`、注册消息、播放动画并触发事件。
  - 层级系统：按 `Types.EPanelOrderTypes` 维护独立栈，支持动态重算与置顶；“清屏/恢复”批量隐藏显示。
  - 输入与可视策略：
    - 键鼠/手柄输入组开关与阻塞；
    - 多点触控模式、光标显示模式（含虚拟鼠标 AutoShow）；
    - Fullscreen 面板控制主相机、UI 相机 FOV。
  - 资源管理：面板资源 LRU、异步预加载、关闭后句柄释放。
- `UI/RedDot/RedDotManager`：
  - 红点树配置（父子依赖、穿透等级、是否需要参数）；
  - 根据消息驱动红点更新，实例化/去实例化红点，递归触发父节点；
  - 获取红点状态时支持自定义 `Check` 与多级合并策略。
- `UI/Widgets/*` 与 `UI/Panels/*`：大量通用组件与面板控制器，遵循 `Model-View-Ctrl` 组织。

### 消息与事件（MessageManager）

- 统一消息总线：`Register/Unregister/Send`，区分组 Key，避免泄漏；
- 发送期间的重复注册/发送采用挂起队列，发送后一次性处理，保证一致性；
- 与红点系统联动，在 `Send` 末尾调用 `RedDotManager:OnMessage`。

### 数据与协议

- `LuaCfg.Tables` 访问 `TableCfg/` 配置；`Common/Tools/json` 读写 JSON；
- `pb`/`protoc` 初始化，结合 `Proto/Endfield.proto`；
- `MessageConst`/`CSMessageID.json`/`SCMessageID.json` 形成消息号路由与分发策略（具体 C# 层发送）。

### 性能与内存

- 面板资源 LRU、预加载与句柄释放；
- `LuaObjectMemoryLeakChecker` 可选启用，统一清理计时器/协程/消息；
- 阶段切换时关闭不必要的效果 LOD，回到默认时恢复。

### 模块关系（文本示意）

- 引导：`Init.lua` → 注册基础设施（Message/UI/Phase/Timer/Coroutine/RedDot）→ 加载 Const/Utils → 启动 System 与 Phase。
- System 与 Phase 并行存在：
  - Phase 驱动“场景/流程”，UI 面板由 Phase 配置预加载并显示；
  - System 响应底层事件（交互/音频/任务/抽卡等），通过消息与 UI/Phase 协作。
- 消息总线贯穿：C# → Message → Lua Phase/UI/System；RedDot 监听消息并反推 UI 标记。


