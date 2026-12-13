# 学术幻灯片模板

面向课题组学术交流的 LaTeX Beamer 模板。[示例 PDF](main.pdf) 展示现有组件；正文、表格数值和文献均为占位示例。新建汇报时替换内容即可。

## 项目结构

```text
main.tex                    汇报信息、语言与 Logo 开关、主题选择和章节编排
references.bib              文献库
sections/
  01-text.tex               段落、强调、三级无序与有序列表、提示
  02-math-tables.tex        行内公式、编号与多行公式、三线表、交叉引用
  03-bars-references.tex    结论栏、警示栏、页内参考文献栏
  04-layout-images.tex      文字与图片布局、浅底、细框与阴影样式
theme/                     三个配色主题与共用 layout.tex
assets/logos/               原始标识素材及来源说明
.vscode/                    LaTeX Workshop 项目设置与扩展推荐
.latexmkrc                  XeLaTeX、SyncTeX 编译配置
docs/project-plan.md        已定原则与后续计划
```

`theme/` 中的三个主题文件保留配色与样式差异，`layout.tex` 统一维护 Logo、字体、版式和组件。修改共用版式只需改一处。`build/` 用于本地验证与临时输出，已被 Git 忽略。

## 编译与预览

安装包含 XeLaTeX、latexmk 和 BibTeX 的 TeX 环境（如 TeX Live），在项目根目录运行：

```sh
latexmk main.tex
```

latexmk 自动更新文献、目录、交叉引用和总页数，并生成 `main.pdf` 与 `main.synctex.gz`。TeXstudio 手动编译顺序为 XeLaTeX → BibTeX → XeLaTeX → XeLaTeX。文献使用 BibLaTeX 的 BibTeX 后端，其功能有限提示是已知的后端说明。

用 VS Code 打开整个文件夹，安装推荐扩展 [LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)。项目配置保存后自动编译，并使用内置 PDF 预览。

| Windows 操作 | 快捷键 |
| --- | --- |
| 编译 | Ctrl + Alt + B |
| 打开 PDF 预览 | Ctrl + Alt + V |
| 源码 → PDF | Ctrl + Alt + J |
| PDF → 源码 | Ctrl + 单击 PDF 内容 |

VS Code 使用 latexmk，禁用编译器 magic comment 覆盖，避免 `% !TeX program = xelatex` 绕过完整编译流程。子文件的 `% !TeX root = ../main.tex` 仍用于主文件识别。操作依据见扩展的[编译说明](https://github.com/James-Yu/LaTeX-Workshop/wiki/Compile)和 [SyncTeX 说明](https://github.com/James-Yu/LaTeX-Workshop/wiki/View)。

Beamer 的反向定位可能落在对应页的 `\end{frame}`；正向定位不准时，可把光标移到目标页的 `\end{frame}` 再试。PDF 和定位文件须来自同一次编译，保存在同一目录；定位文件不提交 Git。不要同时用两个编辑器或 `latexmk -pvc` 编译同一输出。

## 主文件中的设置

封面信息使用 `\title`、`\subtitle`、`\author`、`\advisor` 和 `\date`，封底结束语使用 `\closingmessage`。固定日期可直接写入 `\date{...}`，结束语可用 `\\` 换行。

主题每次只启用一个：

```tex
% \input{theme/bit-green.tex}
% \input{theme/bit-red.tex}
\input{theme/pico-blue.tex}
```

| 主题 | 配色与结论栏 |
| --- | --- |
| `bit-green` | 北理工绿，实色绿底白字、亮黄强调 |
| `bit-red` | 延安红风格，实色深红底白字、亮黄强调 |
| `pico-blue` | PICO 蓝，实色蓝底白字、亮黄强调 |

`bit-red` 主色 `#940B01`（RGB 148、11、1）取自用户提供的红色目录页参考图，未认定为官方标准色值。Logo 采用原始素材配色，不随主题重新着色。

在加载主题前设置以下开关：

```tex
\newcommand{\DeckLanguage}{en}       % zh 中文，en 英文
\newcommand{\SchoolLogoVisible}{true} % true 显示，false 隐藏
\newcommand{\LabLogoVisible}{true}    % true 显示，false 隐藏
```

语言只切换固定标签：目录 / Outline、汇报人 / Presenter、导师 / Supervisor、参考文献 / References，以及 `\date{\DeckToday}` 的自动日期格式。标题、正文、结束语、文献和手写固定日期不自动翻译。三个主题均支持相同开关；隐藏学校 Logo 后页眉标题会使用释放的空间。

## 章节与目录

章节顺序由 `main.tex` 的 `\input` 决定，文件名序号仅用于排序。新增文件时同步添加引用；重命名时同步更新路径。

```tex
% !TeX root = ../main.tex
\section{章节示例}
\subsection{小节示例}
\begin{frame}{\subsecname}
  示例文字。
\end{frame}
```

页眉自动显示章节与编号，正文标题显示二级编号。同一小节可以有多页；将 frame 标题换为其他文字即可使用单独的页标题。

总目录只列章；每章自动生成进度目录，已结束章节变灰，当前章加粗并展开小节，背后为淡主题色背景。背景随内容增高，目录不会自动缩小字号或分页；章节过多时需调整内容或目录安排。

封面、总目录、章节进度页及封底没有页脚，但均计入总页数。正文页脚显示课题组 Logo 和 PDF 页序 / 总页数。页面引用使用 `\begin{frame}[label=demo-text]{...}` 与 `\pageref{demo-text}`。

页眉、页脚的分隔线贯通页面宽度；一级标题、Logo 和页码采用 8 mm 的左右内边距，正文仍采用 18.9 mm 边距。页眉采用紧凑留白，普通页脚与底部信息栏共用 48 磅的基准高度，多行信息栏可按内容增高。共用版式中的 `\EdgeMargin` 与 `\DeckMargin` 分别控制这两组边距。

## 组件用法

正文、列表、表格和公式主体至少 24 磅；公式上下标遵循数学排版规则。图片说明按约定使用 20 磅；页码、参考文献栏等边角信息可用小字。内容太多时精简或拆页，不以缩小字号解决。

列表使用统一字体和常规字重：一级 26 磅，二、三级 24 磅；无序符号依次为实心圆、实心方形、空心圆，有序编号依次为 `1.`、`(a)`、`(i)`。层级通过符号、缩进和间距区分，重点短语按需加粗。示例中的“提示”用于补充说明或引导交流。

| 组件 | 用法与示例位置 |
| --- | --- |
| 主题色强调、加粗 | `\alert{...}`、`\textbf{...}`；第 1 章 |
| 列表与提示 | 标准 `itemize`、`enumerate`；第 1 章 |
| 行内公式 | `\(...\)`；第 2 章 |
| 编号公式 | `equation`，多行内嵌 `aligned`；第 2 章 |
| 无编号公式 | `equation*`；第 2 章 |
| 三线表 | `tabular` + `booktabs`；第 2 章 |
| 结论栏 | `\takeaway{...}`；第 3 章 |
| 警示栏 | `\warningbar{...}`；第 3 章 |
| 信息栏关键词 | `\keypoint{...}`；结论栏与警示栏均为亮黄（#FFFF00）加粗 |
| 页内参考文献栏 | `\referencebar{...}`；第 3 章 |
| 结束语与文献列表 | `\closingmessage{...}`、`\closingpage{...}`；主文件末尾 |

总结或警示栏替代普通页脚，右侧保留页码。每页使用一种底部信息栏；参考文献栏位于信息栏或普通页脚上方。同页组合时先写参考文献栏，再写结论栏。

```tex
\referencebar{参考文献栏示例：\cite{demo-reference}。}
\takeaway{结论栏示例：这里填写\keypoint{关键结论}。}
```

独立公式按章节自动编号，如 (2.1)。通过 `\label{eq:demo-linear}` 和 `\eqref{eq:demo-linear}` 引用，标签须唯一；正文中的引用编号及括号自动使用主题色，公式旁的编号保持原样。不要在无编号公式中放置用于编号引用的标签。

表格使用 `table` 环境，在 `tabular` 上方写 `\caption{表格名称}\label{tab:名称}`，按章自动编号为“表2.1、表2.2……”，英文固定标签为“Table 2.1、Table 2.2……”。使用 `\ref{tab:名称}` 引用编号，使用 `\pageref{tab:名称}` 引用所在页；表题保持正文大小。无需 `table` 环境时，也可通过 `\captionof{table}{...}` 使用同一套编号。

第 4 章展示双栏文字、左文右图、上图下文、单张大图、双图对比和自由图片布局，使用素材库已有的校徽、校名组合与实验室标识。标识在这些页面中作为正文图片示例，不受页眉、页脚及封面封底的 Logo 开关控制；正式汇报时替换为自己的图片。

图片说明使用标准 `figure` 环境中的 `\caption{...}`，或在分栏、自由布局的 `\parbox` 中使用 `\captionof{figure}{...}`。两种写法共用按章重置的图片计数器，自动生成“图4.1、图4.2……”；语言开关设为 `en` 时显示“Fig. 4.1、Fig. 4.2……”。图片说明为 20 磅，内容本身不自动翻译。紧接说明添加 `\label{fig:名称}`，可通过 `\ref{fig:名称}` 引用自动编号；装饰 Logo 不添加说明，不参与编号。

正文推荐使用 `\figref{fig:名称}`、`\tabref{tab:名称}` 引用图表，名称与编号整体使用主题色，并组成一个可点击的内部链接；语言开关自动切换为“图4.1 / Fig. 4.1”“表2.1 / Table 2.1”。图表标题仍为灰色，不额外加粗。普通 `\ref` 保留原有行为，仅显示编号。

图片使用标准 `\includegraphics`，通过 `width`、`height` 和 `keepaspectratio` 限定尺寸并保持比例；图文用 `columns` 分栏，双图示例使用等高图片区域对齐说明。自由布局使用标准 `picture` 环境，在正文画布内按坐标放置，位置和尺寸直接在该页修改。自由布局不自动避让，改动后须检查图文重叠和边界。图片裁剪由作者在插入前完成，模板不新增专用图片组件或固定版式。

第 4 章末尾另提供一页轻量修饰对照，样式在 `theme/layout.tex` 中共用维护，随主题色自动变化。使用 `tcolorbox` 环境搭配 `deck tinted`（无边框浅底）、`deck outlined`（浅底细框）或 `deck shadowed`（白底细框、轻阴影）。这些名称只描述外观，不限制内容类型，均可放置文字、公式或图片。三种样式均采用直角和统一内边距，按需使用；普通页面保持原有外观。框内正文与公式保持原字号，图片说明仍为 20 磅。

## 参考文献与封底

文献统一维护在 `references.bib`。当前 `demo-reference` 为明确标注的虚构占位条目，正式使用前必须替换。正文使用 `\cite{文献键}`；其他信息可用 `\citeauthor`、`\citetitle`、`\citeyear`。

编号按作者、年份、标题排序生成。主文件使用 `\nocite{*}` 在封底列出全部文献，重复引用仅列一次；若只列实际引用的文献，删除该行。

封底将可编辑结束语与文献声明放在同一页，不显示汇报人和页脚。结束语水平居中，并在顶部 Logo 与下方文献区之间垂直居中；文献区随条目和换行自然增高，结束语在剩余空间内自动调整位置。参考文献栏为 17 磅，封底文献为 18 磅辅助信息，文献标题保持正文大小；文献较多时不会自动缩放，需要检查是否放得下。

## 素材与后续计划

[素材库说明](assets/logos/README.md)记录素材来源。未使用的原始 SVG、白色版和其他组合标识作为可选素材保留；学校及课题组标识的使用权限与代码许可证分开。代码许可证及 GitHub 发布尚未完成。

[项目规划](docs/project-plan.md)保留普通 Markdown 写作和 AI 协作的约定。Skill 编写暂缓，目前没有自动 Markdown 转换器。
