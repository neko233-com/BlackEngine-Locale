# BlackEngine-Locale233

给 BlackEngine / Wang 游戏用的**本地化运行时**：回退链、占位符、复数、覆盖率报告，纯数据 + 纯函数。

```
menu.start=开始游戏
hud.gold=金币：{n}
item.one=一件物品
item.other={n} 件物品
```

```wang
import "Locale233.wang" as lo;

let l = lo.LocaleNew("zh");
lo.LocaleAdd(l, "en", "zh");
lo.LocaleLoad(l, "en", EN_TABLE);

lo.LocaleGet(l, "en", "menu.start");        // 缺词自动回退 zh
let a = lo.ArgsNew();
lo.ArgsSetInt(a, "n", 1200);
lo.LocaleFormat(l, "en", "hud.gold", a);    // "Gold: 1200"
lo.LocalePlural(l, "en", "item", 5, a);     // "5 items"
```

## 装

```powershell
git clone https://github.com/neko233-com/BlackEngine-Locale233.git
```

```wang
import "../BlackEngine-Locale233/src/Locale233.wang" as lo;
```

## 能力

| 能力 | 说明 |
| --- | --- |
| 回退链 | `en-US -> en -> zh`，最长 16 跳防环；`Hit.fallback` 能查出"这行其实是回退来的" |
| 表格式 | `key=value`，# 注释，只按第一个 `=` 切分；`\\` `\n` `\r` 三种转义，非法转义整行报错 |
| 占位符 | `{key}` 替换；未传的参数**原样保留**，屏幕可见，不静默吞字 |
| 复数 | `key.zero` / `key.one` / `key.other`，**先在当前语言里找**再走回退，避免英文界面冒中文 |
| 缺词可见 | 返回 `!key` 并计数，白屏不可查、`!key` 一眼定位 |
| 覆盖率 | `LocaleCoverage` / `CoverageText` / `LocaleMissingKeys`，CI 里直接断言漏翻 |
| 确定性导出 | `LocaleEncode` 按键字节序输出，可直接 diff / 进 git |

完整 API 与语义见 [`docs/Locale233.md`](docs/Locale233.md)。

## 边界

不做文件 IO 与热重载、不做 ICU 全量复数规则（无 `few`/`many` 自动档）、不做性别变化、不做富文本。要 `few`/`many` 就自己按数字挑键名再 `LocaleGet`，库不挡路。

## 测试

```powershell
$wang = "..\BlackEngine\build\toolchain\wang.exe"
& $wang check src\Locale233.wang
& $wang test tests -j 1              # 10 passed
& $wang run examples\Demo.wang
```

## 版本

1.0.0 — 首版：回退链 / 表加载 / 占位符 / 复数 / 覆盖率 / 导出。

## License

MIT