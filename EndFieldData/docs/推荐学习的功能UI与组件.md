## 值得学习的功能 UI / 组件清单（附推荐理由）

结合管理器与配置，挑选代表性 UI/组件，适合初中级工程师阅读与复用。

### 面板/系统级

- Phase 体系（`LuaScripts/Phase/*`）
  - 推荐：`PhaseLevel.lua`、`PhaseMap.lua`、`PhaseDialog.lua`、`PhaseInventory.lua`
  - 理由：涵盖关卡/地图/对话/背包核心流程，展示 Phase 与 UI 面板协作、过渡、预加载与 FOV 管理。

- UIManager（`Common/Core/UIManager.lua`）
  - 推荐 API：Open/Close/Show/Hide、ClearScreen/RecoverScreen、SetTopOrder、PreloadPanelAsset
  - 理由：理解大规模 UI 的层级、输入、资源与动画治理，制作可复用的 UI 规范。

- RedDot 体系（`UI/RedDot/*`）
  - 推荐：`RedDotManager.lua`、`RedDotConfig.lua`
  - 理由：配置化红点树 + 消息驱动，适合迁移到任何中大型项目。

### 组件级

- Tabs/PageController（`UI/Widgets/Tabs.lua`、`PageController.lua`）
  - 理由：通用分页/标签切换控件，广泛适配列表型与详情型页面。

- Level Map 控件（`LevelMapLoader.lua`、`LevelMapController.lua`、`MapMarkDetailCommon.lua`）
  - 理由：复杂地图加载与标记交互的组织方式，抽象合理，易于扩展。

- FacTechTree 系列（`FacTechTreeNode.lua` 等）
  - 理由：树形数据的分层渲染与状态计算（解锁/条件/红点），范式易迁移。

- Item/Equip 栈（`Item.lua`、`EquipCell.lua`、`ItemDescNode.lua`）
  - 理由：物品显示、选择、拖拽与提示的组合套路，几乎所有项目可用。

- Toast 与 Tips（`Toast.lua`、`StaminaTips.lua`）
  - 理由：统一的反馈系统，易于接入埋点与节流控制。

### 阅读路径建议

1) 先读 `UIConst.lua`，熟悉路径与层级/输入策略常量；
2) 看 `UIManager.lua` 的 Open/Close 与层级逻辑；
3) 跑一遍 `PhaseConfig.lua` → `PhaseManager.lua` 的过渡流程；
4) 列表类、地图类、工厂类控件各选 1-2 个深入；
5) 红点系统最后看，结合项目内业务调试效果最佳。


