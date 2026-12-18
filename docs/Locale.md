# Locale 参考

`blackengine-locale` 1.0.0 · 单入口 `src/Locale.wang` · 纯 Wang，无外部依赖 · 最新 Wang 规范（类方法 + `readonly` 字段 + List 新方法 + `@Test`）。

## 快速上手

```wang
import "../BlackEngine-Locale/src/Locale.wang" as lo;

let l = lo.LocaleNew("zh");           // 构造即注册默认语言
l.Add("en", "zh");                    // 回退目标必须先注册
l.Load("zh", ZH);
l.Load("en", EN);

let hit = l.Lookup("en", "menu.start");   // 沿回退链查
let a = lo.ArgsNew();
a.SetInt("n", 1200);
l.Format("en", "hud.gold", a);
l.Plural("en", "item", 5, a);
```

规则：无文件 IO、无墙钟、无随机、无全局可变状态；表从哪来、何时 reload 都是调用方的事。

## 约定

- 缺词返回 `!key` 并让 `MissingCount()` 增加；**永不返回空串**，避免白屏难查。
- 覆盖率 / 缺键探针不污染 `MissingCount()`。
- `Keys` / `Encode` 按键字节序输出，同内容必得同字节。
- `Version()` 返回 `"1.0.0"`。

## `Locale`

| 方法 | 说明 |
| --- | --- |
| `Add(code, fallback)` | 注册语言；空码、重复、自指、回退未注册返回 false 并写 `Error()` |
| `Has(code)` / `Count()` / `CodeAt(i)` | 查询语言 / 数量 / 第 i 个注册语言（越界 `""`） |
| `DefaultCode()` / `FallbackOf(code)` | 默认语言 / 回退目标（未知 `""`） |
| `Error()` | 最近一次错误 |
| `Set(code, key, text)` / `Unset(code, key)` | 表写入 / 删除；空键、未知语言返回 false |
| `HasKey(code, key)` / `KeyCount(code)` | 本语言是否含键 / 键数（不含回退） |
| `Keys(code)` | 本语言键列表（字节序） |
| `Lookup(code, key) -> Hit` | 沿回退链查；`Hit { ok, text, code, fallback }`；最多 16 跳防环；未命中计 `MissingCount()` |
| `Get(code, key)` | `Lookup(code, key).text` |
| `Load(code, text) -> Loaded` | 解析表文本；坏行立即停并返回 `Loaded { ok, error, count }`，错误带行号 |
| `Encode(code)` | 确定性导出（键排序，`\n` 结尾）；未知语言 `""` |
| `Format(code, key, a)` | 查词并替换 `{key}` 占位符；未提供的占位符原样保留 |
| `Plural(code, key, n, a)` | 复数挑选：先本语言 `.zero`（n=0）/`.one`（n=1）/`.other`，无 `.other` 时回退整链并再兜底 `.other`；自动 `a.SetInt("n", n)` 后格式化 |
| `Coverage(code) -> Coverage` | 以默认语言键全集统计 `total / own / resolved` |
| `MissingKeys(code)` | 以默认语言键全集为准，沿回退链无法解析的键（字节序） |
| `MissingCount()` / `ResetMissing()` | 缺词计数 / 清零 |

## `Args`

| 方法 | 说明 |
| --- | --- |
| `Set(key, text)` / `SetInt(key, n)` | 设参数 |
| `Get(key)` / `Has(key)` / `Count()` / `Clear()` | 查询 / 清空 |

`ArgsNew()` 构造。`FormatText(text, a)` 是纯函数版占位符替换。`PluralSuffix(n)` 返回 `.zero` / `.one` / `.other`。

## 表格式与转义

- `key=value`，`#` 开头整行注释，空行忽略；只按第一个 `=` 切分；key 两端 trim。
- 转义仅三种：`\\` → `\`，`\n` → 换行，`\r` → 回车；其他 `\x` 或结尾孤立 `\` 判为 `bad escape`。
- `Escape(v)` 只转这三个字符；`Unescape(v) -> Unesc { ok, text }`。
- `Coverage { code, total, own, resolved }`，`Coverage.Text()` 输出 `en: 10/10 (100%), own 5` 形式。

## 边界

不做 ICU 完整复数规则（`few` / `many` / 俄语、阿拉伯语多档）。当前只支持 zero/one/other；需要 `few`/`many` 时用 `Set(code, "item.few", ...)` 按数字挑键再 `Get`。
## 深度补充

- `Load(code, text)` 是**事务式**的：先在暂存表解析全部行，任何一行失败整批不落地（保留原表内容）。
- `PluralForm(code, key, n, form, a)`：显式档位选择（如 `"few"` / `"many"`）——先本语言 `key.<form>`，再本语言 `key.other`，再整链 `key.other`，最后裸 `key`；自动 `a.SetInt("n", n)` 后格式化。
- `Clear(code) -> int64`：清空某语言全部词条并返回条数（未知语言 `-1`）。
- `AllKeys() -> List<string>`：全部语言键的并集（字节序）。
