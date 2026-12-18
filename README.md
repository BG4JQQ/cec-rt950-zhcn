# CEC RT-950 Pro Manager — 简体中文语言包 (zh-CN)

社区汉化：**BG4JQQ**（业余无线电 B 类，呼号 BG4JQQ）。不是 KD8CEC 官方发行内容。

Community Simplified-Chinese translation for **CEC RT-950 Pro Manager 0.6.0** (the Manager shipped with firmware `v_beta0.3`). Not an official release.

## 文件 / Files

| 文件 | 说明 |
| --- | --- |
| `zh-CN.po` | 完整语言包，1474 条全部译完，`msgfmt -c` 通过 |
| `zh-CN-po.zip` | 同一个 `.po` 的 zip 包（GitHub issue 不接受 `.po` 附件时用这个） |

- `zh-CN.po` — 182,175 bytes, sha256 `836689b040f1fd493c9998d166aed3c701463984e52fabe60ff29816f7703117`
- `zh-CN-po.zip` — 59,170 bytes, sha256 `cd60f010a07d06569e0dc83a31ed3d1f2ec076a1d890b615ef0bc8d005a88aff`

## 用法 / Installation

1. 把 `zh-CN.po` 放进 Manager 安装目录下的 `lang\` 里（和 `template.pot`、`TRANSLATING.md` 同级）。
2. 重启 CECManager，界面即为中文。

1. Put `zh-CN.po` into the Manager's `lang\` folder, next to `template.pot` and `TRANSLATING.md`.
2. Restart CECManager.

## 遵循的翻译规则 / Rules followed

按 `lang/TRANSLATING.md` 的要求：

- 保留所有占位符与格式符，不改 key。
- 电台自身的菜单名（`Channel / VFO`、`Trans Power`、`Busy Lockout`、`RX CTCSS` 等，见 Manager「电台设置」页）保持英文——这些字符串运行时从电台读取，不在 `.po` 里，按文档要求不译。
- `Last-Translator: BG4JQQ`，`X-Language-Name: 中文（简体）`。

## 相关 / Related

- 提交与讨论：https://github.com/phdlee/RT950-AppStore/issues/72
- 上游：KD8CEC 的 RT-950 Pro Manager / 固件

## 许可 / License

翻译文本按上游同许可使用；`.po` 结构与原始 `template.pot` 一致，仅替换 `msgstr`。
