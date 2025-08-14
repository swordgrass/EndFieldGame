## HL（HyperLua）类型系统解析

目标：解释本项目 Lua 中出现的“类型/类/方法签名”的来源与工作方式，并给出工程实践建议。

### 背景

- `LuaScripts/Common/ThirdParty/HL/HL.lua` 引入 HyperLua 并在 Lua 侧暴露 DSL：
  - 类：`HL.Class(name, base)`、`HL.Commit(type)`、`HL.Forward(name)`；
  - 字段：`HL.Field(type << default)`、`HL.StaticField`、`HL.Const`；
  - 方法：`HL.Constructor()`、`HL.Method()`、`HL.Virtual()`、`HL.Override()`、`HL.Final()`、`HL.StaticMethod()`；
  - 类型标注：`HL.Boolean/Number/Int/String/Table/Userdata/Function/Thread/Any` 与 `HL.Opt(...)`、`varlist`；
  - 运行时开关：`HyperLuaInit.lua` 设置 `g_OverrideDefaultTypeCheckFlag` 等标志控制类型检查强度。

### 语法与注册流程（简化）

1) `local T = HL.Class('TypeName')` 创建类型占位；
2) 字段/方法使用“代理对象 + 位移运算符 <<”记录声明：
   - `T.foo = HL.Field(HL.Number) << 0` 注册数值字段，默认值 0；
   - `T.Bar = HL.Method(HL.Number).Return(HL.Boolean) << function(self, n) ... end` 注册实例方法；
3) `HL.Commit(T)` 提交类型，内部调用 HyperLua 的 `CommitObjectType` 生效；
4) 若热重载，`HL.SetReloading(true)` 后可 `ReloadObjectType` 并热替换方法体。

关键点：方法在注册时被包装（`CreateMethodWrapper`），在调用前后执行参数/返回值类型检查；Override/Virtual 会校验签名一致性。

### 与“纯 Lua OOP”的差异

- HL 提供类元信息、字段/方法元数据、继承/覆盖校验与运行时类型检查；
- 支持外部类型系统接入（`HL.ExternalTypeSystem`）与 C# 实例检查（xLua/CS 用户数据）；
- 代价：
  - 运行时包装有开销（可通过类型检查级别降为 None/Log）；
  - 代码看似“统一风格/十分工整”，原因是统一 DSL 与模板，而非纯手写。

### 工程实践建议

- 在开发期保持类型检查为 Log/Error，联机/发行切到 None；
- 严格用 `HL.Field/Method` 声明，避免“偷偷加表字段”；
- 基类定义尽量稳定，覆写方法要通过 `Virtual/Override` 保证签名正确；
- 与 C# 交互时，优先在 C# 侧做参数校验，Lua 侧只做装配与编排；
- 结合生成器产出骨架（类名/字段/消息表），工程师补充方法体与业务逻辑。


