# Xingyu Sans（兴语无衬线）

[下载字体 v1.1.0](https://github.com/0mn1si2i5/xingyu-sans/releases/download/v1.1.0/xingyu-sans-v1.1.0.zip) · [配套输入法](https://github.com/0mn1si2i5/xingyu-pinying-ime/releases/tag/v1.1.0)

在文档里读新字，请更新字体。要用 Rime 输入新字，请同时升级[兴语拼英输入法](https://github.com/0mn1si2i5/xingyu-pinying-ime)。输入法安装包已经包含两份桌面字体。

本版收录《外星来信》构建 27436188 的 **1,351 个游戏字**。[查七个新字](https://xingyu-translator.envorn.com/#appendix=1)。

旧 1,344 字的码位不变。比较、腔吸、腔喷、寄生虫、铭记、希望、预测七字按新版游戏重画。旧信里的「铭记」仍是「铭记」，升级字体就能看到新写法。看旧截图要留意，旧「铭记」和旧「希望」的构形，现在分别用来写「回忆」和「预测」。

新字已经出现在游戏里。它们的码位由本项目参照 [windlandneko 社区规则](https://github.com/windlandneko/xingyu/tree/v1.4) 暂定，尚未经社区登记。交换含新字的纯文本时，请让对方也更新字体，并在正文外注明 `xy-27436188-p1`。日后若码位有变，可依据 [encoding.json](encoding.json) 中的稳定词条 ID 转换。请勿仅凭字形批量替换。

| 新字 | 暂定码位 | 全拼 | 简拼 | 英语 |
|---|---|---|---|---|
| 有用的 | U+F715A | `youyong`、`youyongde` | `yy`、`yyd` | `useful` |
| 无用的 | U+F715B | `wuyong`、`wuyongde` | `wy`、`wyd` | `useless` |
| 危险 | U+F715C | `weixian` | `wx` | `danger` |
| 安全 | U+F715D | `anquan` | `aq` | `safety`、`safe` |
| 回忆 | U+F7538 | `huiyi` | `hy` | `recall` |
| 信使 | U+F7619 | `xinshi` | `xs` | `messenger` |
| 咬 | U+F750A | `yao` | — | `bite` |

## 双视尺寸切面（Optical Sizes）

标题用 Display，正文和候选栏用 Text。两款均提供桌面和网页文件。

| 文件 | 字体名 | 适用场景 | 笔画特征 |
| --- | --- | --- | --- |
| `fonts/XingyuSansDisplay-Regular.ttf` / `.woff2` | `Xingyu Sans Display` | 词典词头、标题、卡片大字（≥ 36px） | 较细，保留字内部件的空隙 |
| `fonts/XingyuSansText-Regular.ttf` / `.woff2` | `Xingyu Sans Text` | 句子连排、正文混排、手机屏幕、输入法候选栏（≤ 28px） | 较粗，笔画密集的合体字适当收窄 |

## 桌面安装

- **macOS**：双击 `fonts/XingyuSansText-Regular.ttf` 与 `fonts/XingyuSansDisplay-Regular.ttf` 在字体册中安装（或复制到 `~/Library/Fonts/`）。日常笔记与输入法候选推荐使用 `Xingyu Sans Text`，大标题推荐 `Xingyu Sans Display`。
- **Windows**：右键两份 `.ttf` 文件选择「为所有用户安装」或「安装」。

## 网页使用示例（CSS）

```css
@font-face {
  font-family: "Xingyu Sans Display";
  src: url("./fonts/XingyuSansDisplay-Regular.woff2") format("woff2");
  font-weight: 400;
  unicode-range: U+F7000-F7FFF;
  font-display: swap;
}
@font-face {
  font-family: "Xingyu Sans Text";
  src: url("./fonts/XingyuSansText-Regular.woff2") format("woff2");
  font-weight: 400;
  unicode-range: U+F7000-F7FFF;
  font-display: swap;
}

.xingyu-heading { font-family: "Xingyu Sans Display", sans-serif; font-synthesis: none; }
.xingyu-body    { font-family: "Xingyu Sans Text", sans-serif;    font-synthesis: none; }
```

## 相关项目

- 免费兴语社区解读词典：https://xingyu-translator.envorn.com/
- 配套桌面 Rime 输入法（兴语拼英输入法）：https://github.com/0mn1si2i5/xingyu-pinying-ime

## 版权与使用边界

请务必阅读 [FONT_NOTICE.md](FONT_NOTICE.md) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)：原始字形设计版权归 **Artless Games**，旧码位兼容 **windlandneko** 社区约定，七个新增码位由本项目暂定，字体文件仅供个人学习与非商业使用，不套用 OFL 或 MIT。
