# AGENTS

- 库名 `blackengine-locale` 1.0.0，单入口 `src/Locale.wang`；不拆多文件（Wang 不跨文件导出类型）。
- 公开 API 全部 PascalCase，类字段 snake_case，内部 helper 可 snake_case。
- 最新 Wang 规范：实例操作写成**类方法**（`l.Load(...)`、`l.Format(...)`、`l.Coverage(...)`）；构造用 `LocaleNew` / `ArgsNew`；List 新方法（`IsEmpty` / `Last` / `IndexOf` / `AddRange`）优先。
- **字符 vs 字节**：`Len()` / `Substr` 是字符下标；`AsBytes()` 才是字节。混用会 `not a char boundary` 崩溃。
- `val`、`let`、`fn` 是保留字，不可作标识符/字段名。
- `Map.Keys()` 返回定长数组 `[string]`，当 List 用必须手工转。
- 字符串里裸 `{` 会被当插值；含花括号的文案用 `r##"..."##`。
- 规则：无文件 IO、无墙钟、无随机、无全局可变状态。表从哪来、何时 reload 都是调用方的事。
- 缺词必须返回 `!key` 并计数，**永远不许返回空串**（白屏最难查）。
- 复数挑选顺序硬约束：先在**当前语言**找 `.zero/.one/.other`，再走回退链 —— 否则英文界面会拿到中文复数文案。
- 改动后必跑：`wang check src\Locale.wang`、`wang test tests -j 1`（必须 13/13）、`wang run examples\Demo.wang`。