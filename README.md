# paper

**墨 · Sumi** —— 把一个知识 / 一段内容呈现到一页 A4 纸上，手写体 + 模仿板书，产物极其适合打印。

这是一个 [Claude Code](https://claude.com/claude-code) 技能（skill），位于 [`.claude/skills/sumi/`](.claude/skills/sumi/)。

## 它能做什么

把一个概念、知识点、笔记浓缩成一张**可打印的手写风一页纸**。产物是单文件自包含 HTML，所见即所打（精确 210×297mm），背景纹理 / 荧光笔 / 墨色都能打印，内容保证落在一页内。

## 四种版式

| 版式 | 适合 | 模板 |
|---|---|---|
| 费曼讲解 | 把一个概念讲到小白能懂（类比 + 要点 + 总结） | [`feynman.html`](.claude/skills/sumi/templates/feynman.html) |
| 康奈尔笔记 | 听课 / 读书笔记，线索栏 + 笔记栏 + 总结 | [`cornell.html`](.claude/skills/sumi/templates/cornell.html) |
| 思维速记 / 概念图 | 一个主题发散出多个分支、知识网络 | [`mindmap.html`](.claude/skills/sumi/templates/mindmap.html) |
| 速查表 / 知识卡 | 密集信息速查（命令 / 属性 / 公式 / 快捷键） | [`cheatsheet.html`](.claude/skills/sumi/templates/cheatsheet.html) |

## 四种纸张

方格 `grid` · 点阵 `dots` · 横线 `lines` · 空白 `blank`，通过 `<body data-paper="...">` 切换，工具栏也可实时切换。

## 参考文档

- [`references/design-system.md`](.claude/skills/sumi/references/design-system.md) —— 配色 / 字体 / 字号 / 行距 / 手写排版规则
- [`references/paper-styles.md`](.claude/skills/sumi/references/paper-styles.md) —— 四种纸张纹理 CSS 配方与切换
- [`references/sketch-kit.md`](.claude/skills/sumi/references/sketch-kit.md) —— 手绘元素库（荧光笔 / 边框 / 徽标 / 便利贴 / 箭头…）

## 用法

在 Claude Code 中说「做成一页纸 / 费曼 / 康奈尔笔记 / 速查表 / 思维导图」等触发词即可调用。详见 [`SKILL.md`](.claude/skills/sumi/SKILL.md)。
