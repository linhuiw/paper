# 纸 · Paper 设计系统

手写板书风的视觉规范。四个模板共用同一套 `:root` 变量与手绘套件，改内容时遵守这里的规则即可保持一致。

## 配色（墨色板书）

| 变量 | 值 | 用途 |
|---|---|---|
| `--paper` | `#fbf9f3` | 纸面暖白（不是纯白，更像真纸） |
| `--ink` | `#2b3340` | 主墨色，正文与标题 |
| `--ink-soft` | `#5b6473` | 次级灰墨，引导语 / 注释 |
| `--red` | `#d24b3e` | 红批、重点、卡壳、警示 |
| `--blue` | `#2f6db5` | 蓝笔、链接感、次重点 |
| `--pencil` | `#8a8f99` | 铅笔灰，meta / kicker |
| `--hl` / `--hl-pink` / `--hl-mint` | 半透明黄/粉/薄荷 | 荧光笔涂抹 |
| `--rule` / `--rule-strong` | 极淡蓝灰 | 纸张纹理线 / 点 |

**克制用色**：一页里红批别超过 3-4 处，荧光笔别超过 5-6 处。颜色多了就不像「重点」了。一页的主色是墨色，红/蓝/荧光是点睛。

## 字体

```css
/* 正文：拉丁走 Kalam，中文走 Ma Shan Zheng */
font-family:'Kalam','Ma Shan Zheng','Patrick Hand',cursive;
/* 标题 / 大手写：志莽行书 + Caveat */
.hand-xl{ font-family:'Zhi Mang Xing','Caveat',cursive; }
```

- 中文板书感主力是 **Ma Shan Zheng（马善政）**——楷书毛笔感，正文清楚。
- 标题用 **Zhi Mang Xing（志莽行书）** 更潦草、更像随手写的大字。
- 英文标题 **Caveat**，英文正文 **Kalam / Patrick Hand**。
- 全部来自 `fonts.loli.net`（国内可访问），模板 `<head>` 已引入，勿改源。

**可选：徐静蕾手写体（方正静蕾简体）**
- 通过 `@font-face { font-family:"Xu Jinglei"; src:local("FZJingLeiS-R-GB"), local("方正静蕾简体"), ... }` 命中**本机已安装**的方正静蕾，`body[data-font="jinglei"]` 启用（工具栏「静蕾」按钮）。
- 方正静蕾是**方正字库商用授权字体**，不可上传 CDN 热链分发，故只用 `local()`；没装则回退 `Ma Shan Zheng` → 系统楷体，不报错。
- macOS 安装后可在「字体册」按 Cmd+I 查看真实 PostScript/家族名，若与默认 `local()` 别名不同可补充。

## 字号 / 行距 / 节奏

- `.page` 基准 `font-size:15.5px; line-height:1.55`（手写体行距要松一点才透气）。
- 大标题约 `3.1rem`，小节标题 `1.5rem`，引导语 `1.18rem`。
- 用户可用工具栏 `A− / A+` 微调基准字号（13–19px），用于把内容压进一页或撑满一页。
- 段落之间留白比印刷体更大——手写笔记本来就疏。

## 排版规则（手写感）

1. **像板书，不像 PPT**：分点、画框、圈重点、写批注；少用居中大色块。
2. **重点靠手绘标记**，不靠加粗堆砌：荧光笔扫一道、红圈一圈、波浪线一划。
3. **留呼吸感**：一页别塞满，60–85% 填充最自然，底部留点空白像真笔记。
4. **一个主角**：一页纸只讲清楚一件事 / 一个主题，别贪多。
5. **结尾要有「一句话总结 / 口诀」**：费曼和速查表都靠它收口，便利贴或高亮带承载。

## A4 与打印（命脉）

- `.page` 固定 `210mm × 297mm`，`padding:16mm`（内容安全区）。
- `@page{ size:A4; margin:0 }` + `print-color-adjust:exact` 保证纹理与颜色印出来。
- 卡片 / section 加 `break-inside:avoid` 防跨页撕裂。
- 细节见 `paper-styles.md` 与 SKILL.md「打印规范」。
