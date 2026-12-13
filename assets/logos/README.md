# 标识素材库

## 校院联合标识

封面和页眉使用 bit-automation-lockup.png，即北京理工大学与自动化学院的横向联合标识。原图为用户提供的「校标+院标.png」，尺寸为 607 × 141 像素，保留透明边缘。排版时由 [共用版式](../../theme/layout.tex) 处理留白，替换素材时请同步检查裁切参数。

## 课题组相关标识

以下 PNG 由用户提供，以原始文件复制保存，保留原有像素、颜色及透明度信息，未进行裁剪或重新编码。名称依据图片中的文字命名。

| 文件 | 内容 | 来源文件 |
| --- | --- | --- |
| `pico-logo.png` | 蓝底白色 PICO 图标 | `341264430.png` |
| `pi-control-lab-logo.png` | PI-Control lab 横向标识 | `logo.png` |

PNG 可直接通过 LaTeX 的 `\includegraphics` 使用。缩放时保持宽高比。

## 北京理工大学标识

来源：用户提供的 `素材2.pptx`，共两页。按独立对象导出，保留原始矢量路径与配色；不包含幻灯片背景及操作提示。

所有 SVG 均为透明背景，文字已转为路径，不依赖本地字体。白色版本应在深色背景上使用。

| 文件 | 内容 | 原始位置 |
| --- | --- | --- |
| `bit-emblem-color.svg` | 彩色独立校徽 | 第 1 页 |
| `bit-emblem-white.svg` | 白色独立校徽 | 第 2 页 |
| `bit-lockup-horizontal-color-black.svg` | 彩色校徽＋黑色中英文校名，横向组合 | 第 1 页 |
| `bit-lockup-horizontal-color-white.svg` | 彩色校徽＋白色中英文校名，横向组合 | 第 2 页 |
| `bit-lockup-horizontal-white.svg` | 白色校徽＋白色中英文校名，横向组合 | 第 2 页 |
| `bit-lockup-stacked-color-black.svg` | 彩色校徽＋黑色中英文校名，上下组合 | 第 1 页 |
| `bit-lockup-stacked-color-white.svg` | 彩色校徽＋白色中英文校名，上下组合 | 第 2 页 |
| `bit-lockup-stacked-white.svg` | 白色校徽＋白色中英文校名，上下组合 | 第 2 页 |
| `bit-motto-black.svg` | 黑色校训：德以明理，学以精工 | 第 1 页 |
| `bit-motto-white.svg` | 白色校训：德以明理，学以精工 | 第 2 页 |

命名约定：`bit` 表示北京理工大学，`emblem` 表示独立校徽，`lockup` 表示校徽与校名组合，`motto` 表示校训。`color-black` 和 `color-white` 分别表示彩色校徽搭配黑色或白色校名。

使用时保持原始宽高比。常规 XeLaTeX 工作流可使用由这些 SVG 转换而来的 PDF 矢量文件。

本次导出不改变原有标识权属，也不为其授予额外使用许可；项目代码许可证不自动适用于这些品牌素材。
