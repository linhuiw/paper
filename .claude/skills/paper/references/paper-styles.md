# 纸 · Paper 纸张样式

四种纸张纹理全部是**纯 CSS**（无图片），矢量、任意打印分辨率都清晰，纹理铺满到纸边。已内置在模板 `<style>` 里，通过 `<body data-paper="...">` 一键切换；用户也能用工具栏实时换。

## 切换方式

```html
<body data-paper="grid">   <!-- grid | dots | lines | blank -->
```

| 值 | 名称 | 适合 | 视觉 |
|---|---|---|---|
| `grid` | 方格 | 费曼 / 速查表 / 工科内容 | 6mm 淡蓝灰方格 |
| `dots` | 点阵 | 思维导图 / 自由排版 | 6mm 点阵，干扰最小 |
| `lines` | 横线 | 康奈尔 / 文字笔记 | 8mm 横线 + 左侧页边红线 |
| `blank` | 空白 | 极简 / 大量手绘 | 纯暖纸，无纹理 |

## CSS 配方（已在模板中，供参考 / 调整）

```css
/* 方格 grid —— 6mm */
body[data-paper="grid"] .page{
  background-image:
    linear-gradient(var(--rule) 1px, transparent 1px),
    linear-gradient(90deg, var(--rule) 1px, transparent 1px);
  background-size:6mm 6mm;
}

/* 点阵 dots —— 6mm */
body[data-paper="dots"] .page{
  background-image:radial-gradient(var(--rule-strong) 1.1px, transparent 1.4px);
  background-size:6mm 6mm;
}

/* 横线 lines —— 8mm，含左侧页边红线 */
body[data-paper="lines"] .page{
  background-image:repeating-linear-gradient(
      transparent, transparent calc(8mm - 1px),
      var(--rule) calc(8mm - 1px), var(--rule) 8mm);
  background-position:0 8mm;
}
body[data-paper="lines"] .page::before{
  content:""; position:absolute; top:0; bottom:0; left:20mm;
  width:1.5px; background:var(--margin-red);
}

/* 空白 blank */
body[data-paper="blank"] .page{ background-image:none; }
```

## 调纹理密度

改 `background-size`（方格/点阵）或横线的 `8mm` 步距即可。比如更密的方格用 `5mm 5mm`。注意纹理太密会和手写字打架，6mm 是手写体的舒适值。

## 打印注意

纹理是 `.page` 的 `background-image`，必须靠 `@media print` 里的 `print-color-adjust:exact` 才会打印；用户打印对话框也要勾「背景图形 / Background graphics」。这两处模板已保证，提醒用户勾选即可。
