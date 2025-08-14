## 鹰角在美术与 UI 的工程优势（代码层面）

基于 Lua 与配置的工程实践，总结其在美术表现与 UI 工程上的优势点。

### 1) 强分层与职责清晰

- `UIManager` 只处理面板生命周期与系统策略（层级、输入、相机、清屏、资源），视觉逻辑放在各 Panel `Ctrl/Model/View`。
- `PhaseManager` 管“场景/流程”，与 UI 面板通过配置耦合，避免在业务处到处“手撕 UI”。
- 红点系统独立：`RedDotManager` 把提示逻辑从业务拆出来，以消息驱动，便于横向一致性与可视化调试。

### 2) 面板层级与输入策略工程化

- 多层级独立栈（`Types.EPanelOrderTypes`），自动重算与置顶，避免美术/UI 互相踩层级。
- 清屏/恢复支持：批量隐藏显示，解决过场、活动面板切换时的“视觉干净度”。
- 输入分组与光标策略：
  - 键鼠/手柄模式差异化（Controller/PC/Default 预制体路径自动选择）。
  - 光标模式自动切换（AutoShow/Hide），配合虚拟鼠标；多点触控策略可在顶层面板统一生效。

### 3) 资源管理友好（对大规模 UI）

- 面板资源 LRU 与预加载，减少首次打开卡顿，避免内存长期占用；
- Root 分组（`UI/Panels/RootConfig`）统一承载节点，便于组织复杂层级与公共遮罩；
- 面板打开时自动填充一组标准组件（`LuaPanel`、`GraphicRaycaster`、`InputBindingGroupMonoTarget`），统一可交互性与特性开关。

### 4) 数据驱动演出与口型易整合

- Phase 过渡时可预加载面板；
- 演出/对白/口型统一在数据层组合（`Json/GameplayConfig` + `LipSync/<lang>`），Lua 侧以时间轴/回放驱动；
- UI 相机 FOV 与主相机遮挡按面板配置自动处理，减少演出时的工程摩擦。

### 5) 调试与运营友好

- UI 切换事件埋点（`EventLogManagerInst:GameEvent_UISwitch`）；
- 面板 Debug Dump（`UIManager:GetCurPanelDebugInfo`）回溯当前层级与栈；
- 红点依赖树由配置生长，可逐步开关、定位卡住的节点。

### 6) 可规模化协作

- 400+ 面板、200+ 组件仍能保持一致体验，靠的是统一模板、统一生命周期、统一消息；
- 美术、UI、程序协作边界清晰：Asset（Prefab/Timeline）→ 配置（PanelConfig/PhaseConfig）→ 脚本（Ctrl/Model）。

### 结论

工程层面的“秩序”是美术/UI 输出稳定质量的关键：
- 明确分层、面向配置、强消息驱动；
- 自动化的层级/输入/资源治理；
- 可视数据与脚本胶水的清晰边界。


