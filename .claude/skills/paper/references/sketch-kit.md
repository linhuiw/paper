# 纸 · Paper 手绘套件

让一页纸有「随手写、随手画」的板书感。全部是**纯 CSS / 内联 SVG**，无运行时库，可离线、可打印。已内置在每个模板的 `<style>` 里，填内容时直接套 class 即可。

> 原则：**点睛，不堆砌**。重点处才用。一页里荧光笔 ≤ 5-6 道、红批 ≤ 3-4 处。

## 文字标记

```html
<!-- 荧光笔涂抹（黄 / 粉 / 薄荷） -->
<span class="hl">重点</span>
<span class="hl pink">另一种</span>
<span class="hl mint">再一种</span>

<!-- 红批 / 蓝笔 / 灰注 -->
<span class="red">错！</span> <span class="blue">次重点</span> <span class="soft">小字注释</span>

<!-- 手绘下划线（直线 / 波浪） -->
<span class="uline">划重点</span>
<span class="uline wave">波浪线</span>

<!-- 代码 / 键位 -->
<code>flex:1</code> <kbd>Cmd</kbd>
```

## 圈号徽标（不规则手绘圆）

```html
<span class="badge">1</span>      <!-- 红圈，默认 -->
<span class="badge ink">2</span>   <!-- 墨色圈 -->
<span class="badge blue">3</span>  <!-- 蓝圈 -->
<span class="badge">?</span>       <!-- 也可放 ? ★ 等 -->
```

常用于小节标题前：`<div class="s-head"><span class="badge">1</span> 这是什么？</div>`

## 框 / 卡片

```html
<!-- 潦草手绘边框（不规则圆角制造手感） -->
<div class="sketch-box">框住一段重点</div>
<div class="sketch-box red">红框</div>
<div class="sketch-box blue">蓝框</div>

<!-- 虚线「卡壳框」（费曼模板里的待解决） -->
<div class="gap-box"><span class="red">？</span> 还没搞懂的地方</div>
```

## 便利贴 / 胶带 / 分割线

```html
<!-- 便利贴（黄 / 薄荷 / 粉），自带轻微旋转 -->
<div class="sticky">便签内容</div>
<div class="sticky mint">绿色便签</div>
<div class="sticky pink">粉色便签</div>

<!-- 和纸胶带标签 -->
<span class="tape">TIP</span>

<!-- 潦草分割线（内联 SVG，手画感横线） -->
<svg class="divider" viewBox="0 0 600 12" preserveAspectRatio="none">
  <path d="M2 7 q60 -6 120 0 t120 0 t120 1 t120 -2 t116 1"
        fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
</svg>
```

## 列表（手写勾选）

```html
<ul class="points">
  <li>勾选项一</li>     <!-- ✓ 蓝勾，模板已定义 -->
  <li>勾选项二</li>
</ul>
```

## 箭头 / 连线（内联 SVG，按需放）

直箭头：

```html
<svg width="60" height="20" viewBox="0 0 60 20">
  <path d="M2 11 q26 -7 50 -2" fill="none" stroke="var(--ink)" stroke-width="2" stroke-linecap="round"/>
  <path d="M44 4 l10 5 -9 5" fill="none" stroke="var(--ink)" stroke-width="2" stroke-linecap="round"/>
</svg>
```

思维导图的「中心→分支」连线：用一层绝对定位的 SVG（`position:absolute; inset:0; pointer-events:none; z-index:0`），用略带抖动的贝塞尔 `<path>`（`stroke:var(--ink-soft); stroke-width:2~3; fill:none; stroke-linecap:round`）从中心连到各分支；卡片 `position:relative; z-index:1` 浮在线上方。参考 `templates/mindmap.html`。

## 圈选某个词（叠加椭圆）

```html
<span style="position:relative; display:inline-block;">
  关键词
  <svg style="position:absolute; left:-6px; top:-4px; width:calc(100% + 12px); height:calc(100% + 8px);"
       viewBox="0 0 100 40" preserveAspectRatio="none">
    <path d="M50 3 C84 3 97 12 97 20 C97 32 70 37 50 37 C24 37 3 31 3 20 C3 10 22 3 50 3"
          fill="none" stroke="var(--red)" stroke-width="2"/>
  </svg>
</span>
```

## 草稿感模式（body[data-mode="draft"]）

给 `<body>` 加 `data-mode="draft"`（或工具栏「✍️草稿感」按钮）即整体切到「随手草稿」气质：整页轻微歪斜、section / 手绘框 / 便利贴 / 徽标按 `nth-child` 各自小角度旋转、荧光笔与下划线更随性、加纸面脏点与一处淡咖啡渍、标题基线轻抖。

- 默认关闭，零影响整洁态；纯 CSS、无 JS。
- 打印安全：整页 0.35° 歪斜在 `@media print` 归零防贴边，块级小旋转保留；旋转用 `transform` 不改内容高度，**不影响一页守卫**。
- 只旋转「块容器」，正文 `p`/`li` 不旋转 → 每行字仍水平、可读。

草稿态专属的「手绘划掉」：

```html
<span class="strike">改主意了，划掉</span>
<span class="strike twice">反复涂改（双划）</span>
```

（`.strike` 仅在 draft 模式生效，用歪斜渐变红线划过，带极淡墨晕。）

## 速记

| 想要 | 用 |
|---|---|
| 划重点 | `.hl` 荧光笔 / `.uline` 下划线 |
| 序号小节 | `.badge` |
| 框一段 | `.sketch-box` |
| 待解决 | `.gap-box` |
| 提示 / 便签 | `.sticky` / `.tape` |
| 总结收口 | `.summary`（费曼）/ `.sticky` |
| 代码 | `<code>` / `<pre>` |
| 分支连线 | 绝对定位 SVG 贝塞尔 |
| 划掉/涂改 | `.strike`（仅草稿态） |
| 整体草稿感 | `body[data-mode="draft"]` |
| 徐静蕾字体 | `body[data-font="jinglei"]` |
