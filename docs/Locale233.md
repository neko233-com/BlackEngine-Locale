# Locale233 参考

`blackengine-locale233` 1.0.0 · 单入口 `src/Locale233.wang` · 纯 Wang，无外部依赖。

三件事：**回退链**（缺词自动往上找）、**占位符 + 复数**（译文不需要碰代码）、**覆盖率报告**（哪条还没翻译，CI 里直接断言）。

---

## 1. 表格式

`key=value`，一行一条，`#` 开头是注释，行首尾空白忽略：

```
# 中文
menu.start=开始游戏
hud.gold=金币：{n}
item.one=一件物品
item.other={n} 件物品
hint.newline=第一行\n第二行
```

- 只按**第一个** `=` 切分，值里可以有 `=`。
- 转义只有三个：`\\`、`\n`、`\r`。非法转义（`\q`、结尾孤立 `\`）整行报错，不猜。
- 空值合法（`menu.load=` 表示故意留空），和"未翻译"是两回事。

## 2. 注册与回退

```wang
let l = lo.LocaleNew("zh");        // 默认语言同时完成注册
lo.LocaleAdd(l, "en", "zh");       // en 缺词时找 zh
lo.LocaleAdd(l, "en-US", "en");    // en-US -> en -> zh
```

规则：

- 回退语言**必须先注册**，否则 `LocaleAdd` 返回 `false` 并在 `LocaleError` 里说明。
- 不能自指（`LocaleAdd(l, "zh", "zh")` 拒绝）。
- 回退链最长 16 跳，防环。
- `LocaleLookup` 返回 `Hit`：`text`、`code`（实际命中语言）、`fallback`（是否走了回退）。想做"英文界面显示中文"的告警，用 `fallback` 字段。

## 3. 查询与格式化

```wang
lo.LocaleGet(l, "en", "menu.start");                 // 纯查词，命中 !key 说明缺
lo.LocaleLookup(l, "en", "menu.start");              // 带 code / fallback 详情

let a = lo.ArgsNew();
lo.ArgsSetInt(a, "n", 1200);
lo.LocaleFormat(l, "en", "hud.gold", a);             // "Gold: 1200"
```

- 未提供的占位符**原样保留**（`金币：{n}`），屏幕上一眼能看出漏传，不会静默变空字符串。
- `FormatText(text, args)` 可以对任意文本用同一套变量，适合拼了前缀的动态文案。
- 缺词时返回 `!key` 并把 `LocaleMissingCount` +1。**返回 `!key` 而不是空串**是故意的：白屏比报错难查一万倍。

## 4. 复数

键名约定 `key.zero` / `key.one` / `key.other`：

```wang
lo.LocalePlural(l, "zh", "item", 0, a);   // 没有物品
lo.LocalePlural(l, "zh", "item", 1, a);   // 一件物品
lo.LocalePlural(l, "en", "item", 5, a);   // 5 items
```

挑选顺序（**先在当前语言里找**，这点很关键）：

1. `n == 0` 且本语言有 `.zero` → 用它
2. `n == 1` 且本语言有 `.one` → 用它
3. 本语言有 `.other` → 用它
4. 都没有 → 退回不带后缀的 `key`，再没有就是 `!key`

为什么强调"先在本语言里找"：如果直接沿回退链找 `item.zero`，英文缺 `.zero` 时会拿到中文的"没有物品"，英文界面突然冒中文。现在的顺序保证 en 拿 `0 items`。

`LocalePlural` 会自动把 `n` 写进参数表，占位符 `{n}` 直接可用。

## 5. 覆盖率

```wang
let cov = lo.LocaleCoverage(l, "en");
lo.CoverageText(cov);     // "en: 6/6 (100%), own 4"
lo.LocaleMissingKeys(l, "en");   // 回退后仍然缺的键
```

- `total` = 默认语言的键总数（衡量基准）
- `own` = 本语言自己的条目数
- `resolved` = 回退后可解析的条目数

`LocaleMissingKeys` 用独立探针，**不污染**运行期 `missing` 计数。CI 里断言 `LocaleMissingKeys(..).Len() == 0` 就能卡住漏翻。

## 6. 导出

`LocaleEncode(l, code)` 按键的字节序输出 `key=value\n`，同内容必得同字节 —— 可以直接 diff、进 git、比对翻译平台回传。

## 7. 测试与限制

```powershell
$wang = "..\BlackEngine\build\toolchain\wang.exe"
& $wang check src\Locale233.wang
& $wang test tests -j 1          # 10 passed
& $wang run examples\Demo.wang
```

明确不做：

- 不做文件 IO 与热重载：表文本怎么来、什么时候 reload 是调用方的事。
- 不做 ICU 完整复数规则（`few` / `many` / 俄语、阿拉伯语的多档规则）。当前只支持 zero/one/other；真要 `few`/`many`，用 `LocaleSet(l, code, "item.few", ...)` 自己按数字挑键再 `LocaleGet`，库不挡你。
- 不做性别/格变化：同上，键里编码语义（`item.one.male`）比在库里塞规则更可控。
- 不做富文本：样式交给渲染层。