# Xingyu Sans（兴语无衬线）

面向屏幕阅读与词典排版优化的《外星来信》兴语字体家族，仅含 1,344 个游戏正式可见兴语字，兼容社区 Unicode 私用区码位（`U+F7000–U+F7FFF`）。

## 双视尺寸切面（Optical Sizes）

为了同时兼顾大字号的几何清瘦感与小字号/手机端的易读性，`Xingyu Sans` 提供两个完全对齐、共用宽裕字距的切面：

| 文件 | 字体名 | 适用场景 | 笔画特征 |
| --- | --- | --- | --- |
| `fonts/XingyuSansDisplay-Regular.ttf` / `.woff2` | `Xingyu Sans Display` | 词典词头、标题、卡片大字（≥ 36px） | 纯矢量直出（约 36–39u），忠实还原游戏原字的利落线条 |
| `fonts/XingyuSansText-Regular.ttf` / `.woff2` | `Xingyu Sans Text` | 句子连排、正文混排、手机屏幕、输入法候选栏（≤ 28px） | 整字均匀增重（约 49–51u，高密合体字自动收束至 37–41u 防止糊成一团） |

## 桌面安装

- **macOS**：双击 `fonts/XingyuSansText-Regular.ttf` 与 `fonts/XingyuSansDisplay-Regular.ttf` 在字体册中安装（或复制到 `~/Library/Fonts/`）。日常笔记与输入法候选推荐使用 `Xingyu Sans Text`，大标题推荐 `Xingyu Sans Display`。
- **Windows**：右键两份 `.ttf` 文件选择「为所有用户安装」或「安装」。

## 网页使用示例（CSS）

```css
@font-face {
  font-family: "Xingyu Sans Display";
  src: url("./fonts/XingyuSansDisplay-Regular.woff2") format("woff2");
  font-weight: 400;
  unicode-range: U+F0000-FFFFD;
  font-display: swap;
}
@font-face {
  font-family: "Xingyu Sans Text";
  src: url("./fonts/XingyuSansText-Regular.woff2") format("woff2");
  font-weight: 400;
  unicode-range: U+F0000-FFFFD;
  font-display: swap;
}

.xingyu-heading { font-family: "Xingyu Sans Display", sans-serif; font-synthesis: none; }
.xingyu-body    { font-family: "Xingyu Sans Text", sans-serif;    font-synthesis: none; }
```

## 相关项目

- 免费兴语社区解读词典：https://xingyu-translator.envorn.com/
- 配套桌面 Rime 输入法（兴语拼英输入法）：https://github.com/0mn1si2i5/xingyu-pinying-ime

## 版权与使用边界

请务必阅读 [FONT_NOTICE.md](FONT_NOTICE.md) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)：原始字形设计版权归 **Artless Games**，码位兼容 **windlandneko** 社区约定，字体文件仅供个人学习与非商业使用，不套用 OFL 或 MIT。
