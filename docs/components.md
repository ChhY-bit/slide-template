# 模板组件与命令参考

本文以当前 TeX 源码为依据，供作者与 AI skill 查阅。它是现有接口清单，不是 skill，也不表示已有 Markdown 自动转换功能。更新接口时应同步更新本文；实际定义以源码为准。

## 1. 使用范围与依赖

- 入口：[main.tex](../main.tex)。包含宏包、全局配置、汇报信息及章节编排。
- 配色入口：[theme/](../theme/)。每次只加载一个主题；主题自动加载共用的 [layout.tex](../theme/layout.tex)，不要重复加载。
- 内容示例：[sections/](../sections/)。新汇报直接替换这些内容并调整主文件中的 `\input`。
- 编译：在项目根目录运行 `latexmk main.tex`，由项目 `.latexmkrc` 使用 XeLaTeX，并自动完成 BibTeX、目录、引用与总页数更新。
- 以下示例均假定已使用当前主文件的导言区，不是可独立编译的文档。

本文区分三种接口：**自定义命令**由本模板定义；**标准接口**来自 LaTeX、Beamer 或已加载宏包，但模板为其配置了样式；**布局组合**由标准接口组合而成，没有额外专用命令。

## 2. 全局配置与汇报信息

这些设置放在 `main.tex`，不要在各章节重复定义。

| 接口 | 来源与参数 | 用途及约束 |
| --- | --- | --- |
| `\newcommand{\DeckLanguage}{zh}` | 自定义配置；`zh` / `en` | 必须在加载主题前设置；仅切换固定标签，不翻译作者内容 |
| `\newcommand{\SchoolLogoVisible}{true}` | 自定义配置；`true` / `false` | 主题加载前设置，控制封面、页眉、封底学校标识 |
| `\newcommand{\LabLogoVisible}{true}` | 自定义配置；`true` / `false` | 主题加载前设置，控制封面、页脚、封底实验室标识 |
| `\input{theme/主题名.tex}` | 标准接口；文件路径 | 三选一：`bit-green`、`pico-blue`、`bit-red`；切换主题不需改正文 |
| `\title{标题}` | 标准接口；文字 | 封面主标题 |
| `\subtitle{副标题}` | 标准接口；文字 | 封面副标题 |
| `\author{姓名}` | 标准接口；文字 | 封面汇报人 |
| `\advisor{姓名}` | 自定义；文字 | 封面导师，英文标签为 `Supervisor` |
| `\date{日期}` | 标准接口；文字 | 封面日期，可填写固定日期 |
| `\DeckToday` | 自定义；无参数 | 随语言切换格式的当前日期，通常写为 `\date{\DeckToday}` |
| `\closingmessage{结束语}` | 自定义；文字 | 设置封底结束语，可用 `\\` 换行 |
| `\DeckText{中文}{English}` | 自定义；两个文本参数 | 根据语言选择固定标签；不执行翻译 |
| `\AgendaTitle` | 自定义；无参数 | 输出“目录”或“Outline” |

当前三个主题主色分别为 `#006747`、`#0047B2`、`#940B01`。红色来自用户提供的参考图，不代表已核实的官方标准色。Logo 保留原始配色。

Logo 开关不影响通过 `\includegraphics` 作为正文内容插入的标识图片。若需关闭这些图片，须直接修改对应页面。

## 3. 页面、章节与导航

| 接口 | 来源 | 行为 |
| --- | --- | --- |
| `\input{sections/01-文件名.tex}` | 标准接口 | 引入章节；章节顺序由主文件中的引入顺序决定，文件名前缀不控制编号 |
| `\section{章标题}` | 标准接口 + 模板钩子 | 自动编号、加入目录，并在正文前生成本章进度目录页 |
| `\subsection{节标题}` | 标准接口 | 自动编号、加入目录；本章进度页展开这些小节，不额外生成小节标题页 |
| `\begin{frame}{页标题} … \end{frame}` | 标准环境 + 模板样式 | 正文页：上方显示章编号与章名，下方显示小节编号与该页标题 |
| `\subsecname` | 标准接口 | 当前小节名称，可作为 frame 标题，避免重复填写 |
| `\begin{frame}[plain]{标题}` | 标准环境选项 | 去掉页眉页脚区域，仍按模板显示 frame 标题；用于总目录等特殊页 |
| `\titlepage` | 标准接口 + 模板样式 | 在无 frame 标题的 `[plain]` 页内生成封面 |
| `\tableofcontents[hideallsubsections]` | 标准接口 + 模板样式 | 总目录只列章，由编译结果生成，不手写条目 |
| `\closingpage{文献区内容}` | 自定义 | 在无 frame 标题的 `[plain]` 页内生成 Logo、结束语和文献区 |
| `\begin{frame}[label=page:名称]{标题}` | 标准接口 | 给页面设置唯一标签，供页面引用 |

最小正文结构：

```tex
% !TeX root = ../main.tex
\section{章节标题}
\subsection{小节标题}
\begin{frame}{\subsecname}
  示例正文。
\end{frame}
```

同一小节可有多个 frame，单页标题可自由填写，不必重复声明小节。一级标题序号和二级序号由计数器生成，不写入标题文字。

章节进度目录保留全部章名，已结束章变灰，当前章高亮并展开小节，淡色背景随内容增高。总目录与进度目录**不自动缩字或分页**。暂不为三级章节提供专门设计。

封面、总目录、章进度页、封底没有页脚，但均计入 PDF 页序与总页数。模板暂按静态页面使用，不使用逐次出现效果。

## 4. 文字、列表与提示

| 接口 | 来源 | 样式与用途 |
| --- | --- | --- |
| 普通段落、`\par` | 标准接口 | 正文默认 24.2 bp，行距 30 bp |
| `\alert{文字}` | 标准接口 + 模板样式 | 主题色强调，不自动加粗 |
| `\textbf{文字}` | 标准接口 | 加粗 |
| `itemize` 环境与 `\item` | 标准接口 + 模板样式 | 三级无序符号：实心圆、实心方形、空心圆 |
| `enumerate` 环境与 `\item` | 标准接口 + 模板样式 | 三级有序编号：`1.`、`(a)`、`(i)` |
| `\medskip`、`\bigskip` | 标准接口 | 按需分隔段落；不作为自动布局机制 |
| `\alert{提示}\quad 补充文字` | 布局组合 | 普通行内提示，**没有 `\提示` 或专用提示环境** |

列表一级 26 bp、二三级 24 bp，常规字重。嵌套对应环境即可生成层级，不手写符号。示例见 [01-text.tex](../sections/01-text.tex)。

## 5. 公式与交叉引用

| 接口 | 来源 | 行为与参数 |
| --- | --- | --- |
| `\(公式\)` | 标准接口 | 行内公式，不编号 |
| `equation` 环境 | 标准接口 + 编号配置 | 独立公式，按章生成 `(2.1)` 等编号 |
| `equation*` 环境 | 标准接口 | 独立公式，不编号 |
| `aligned` 环境 | 标准接口 | 在数学环境中通过 `&` 对齐、`\\` 换行；嵌入一个 `equation` 时共用一个编号 |
| `\label{eq:名称}` | 标准接口 | 唯一公式标签；只给有编号的公式设置编号引用标签 |
| `\eqref{eq:名称}` | 标准接口 + 模板重定义 | 输出带括号的公式编号，整体使用主题色并可跳转 |
| `\figref{fig:名称}` | 自定义；标签 | 输出主题色链接“图4.1”或“Fig. 4.1”，名称与编号属于同一个链接 |
| `\tabref{tab:名称}` | 自定义；标签 | 输出主题色链接“表2.1”或“Table 2.1” |
| `\ref{标签}` | 标准接口 | 仅输出编号，不添加图表名称，也不套用上述主题色规则 |
| `\pageref{标签}` | 标准接口 | 输出目标所在页码，可跨页引用 |

```tex
\begin{equation}\label{eq:model}
  y=ax+b .
\end{equation}
由公式 \eqref{eq:model} 可知……
```

不要手写公式编号、图表编号、引用页码。标签在整个项目内唯一；建议统一使用 `eq:`、`fig:`、`tab:`、`page:` 前缀。引用可跨章节文件，完整编译后自动更新。示例见 [02-math-tables.tex](../sections/02-math-tables.tex) 与第 4 章双栏公式。

PDF 已生成内部链接；用户实测 WPS 普通阅读可跳转、放映模式不可跳转，不能据此认定源码缺少链接。

## 6. 表格与表题

使用标准 `table`、`tabular` 和已加载的 `booktabs`，没有模板专用表格函数。

```tex
\begin{table}
  \centering
  \caption{表格标题}\label{tab:results}
  \medskip
  \begin{tabular}{lcc}
    \toprule
    项目 & 指标 A & 指标 B\\
    \midrule
    示例 & 1.0 & 2.0\\
    \bottomrule
  \end{tabular}
\end{table}
参见 \tabref{tab:results}。
```

- `\toprule`、`\midrule`、`\bottomrule`：三线表线条。
- `\caption{表题}`：放在表格上方；紧接 `\label{tab:名称}`。
- 不用 `table` 时可用 `\captionof{table}{表题}`，仍共用表格计数器。
- 表号按章重置，随语言切换“表2.1 / Table 2.1”；表题灰色，保持正文大小。
- 示例中 `\renewcommand{\arraystretch}{1.2}` 调整行高，是局部排版选择，不是模板专用接口。

## 7. 图片、图题与布局组合

### 图片基础接口

```tex
\includegraphics[width=\linewidth,height=200bp,keepaspectratio]{图片路径}
\par\medskip
\captionof{figure}{图片说明}\label{fig:example}
```

| 接口 | 来源与参数 | 规则 |
| --- | --- | --- |
| `\includegraphics[选项]{路径}` | 标准宏包接口 | `width`、`height` 约束尺寸，`keepaspectratio` 保持比例；栏内优先用 `\linewidth` |
| `figure` 环境中的 `\caption{说明}` | 标准接口 + 模板样式 | 自动图号；`\label` 紧接说明 |
| `\captionof{figure}{说明}` | `capt-of` 接口 + 模板样式 | 在分栏或自由布局等非 figure 区域添加图题，共用计数器 |
| `\figref{fig:名称}` | 自定义 | 自动名称、编号、主题色及跳转 |

图号按章重置，中英文统一使用点号，例如“图4.1 / Fig. 4.1”。图题灰色 20 bp，是正文字号要求的明确例外；说明内容不会自动翻译。装饰性 Logo 不加图题、不计入图号。

优先使用可直接插入的 PDF 矢量图，或 PNG/JPG 位图。素材库保留 SVG 源文件，当前模板**没有直接加载 SVG 的配置或自动转换命令**；需要时先转换为 PDF。作者提前完成内容图片裁剪，不新增裁剪接口。

### 已有布局组合

这些是可借用的代码模式，**没有 `\双栏图文` 等封装函数**。完整示例见 [04-layout-images.tex](../sections/04-layout-images.tex)。

| 布局 | 使用的标准接口 | 当前示例参数 / 注意事项 |
| --- | --- | --- |
| 双栏文字与公式 | `columns[T,onlytextwidth]` + `column` | 两栏各 `.47\textwidth`；顶部对齐，公式正常编号 |
| 左文右图 | `columns[c,onlytextwidth]` | 左 `.52`、右 `.42\textwidth`；图片限制宽高 |
| 上图下文 | 居中分组 + 段落 | 上图限高，下文单独安排；分组前注意 frame 参数扫描 |
| 单张大图 | `\centering` + 图片 + 图题 | 同时约束可用宽高，给图题留空间 |
| 双图对比 | 两栏 + 等高 `minipage` 图片区 | 各 `.47\textwidth`；等高区域用于对齐图题 |
| 自由图片布局 | `picture`、`\put(x,y){...}`、`\parbox` | 原点在画布左下角，示例单位 1 bp、画布 840 × 280 bp；图片及图题分别定位 |

栏宽总和应留出间隙。坐标布局不自动避让文字、图片、页眉页脚；修改正文边距或画布尺寸后必须重新检查。示例尺寸是参考值，不是所有内容都适用的固定规定。

若 frame 内容直接以 `{...}` 分组开始，应先写 `\par`，避免 Beamer 将该分组当作 frame 副标题参数；当前上图下文和自由布局示例已这样处理。

## 8. 可选修饰样式

使用已加载的 `tcolorbox`。以下是**样式键**，不是命令或新环境；按外观命名，均可容纳文字、公式或图片。

| 样式键 | 外观 |
| --- | --- |
| `deck tinted` | 淡主题色背景，无边框 |
| `deck outlined` | 淡主题色背景，主题色细框 |
| `deck shadowed` | 白色背景、灰色细框与轻阴影 |

```tex
\begin{tcolorbox}[deck outlined]
  \alert{说明标题}\par\medskip
  示例正文，也可以改为公式或图片。
\end{tcolorbox}
```

三种样式都是直角，左右内边距 14 bp、上下 12 bp，正文保持正常字号。框内图片说明仍为 20 bp。普通内容不会自动加框；样式不自动分页或解决溢出。`deck base` 是这些样式复用的基础定义，一般不直接调用。

## 9. 底部信息栏

| 自定义命令 | 参数 | 行为 |
| --- | --- | --- |
| `\takeaway{内容}` | 一段简短结论 | 深主题色背景、白字；替代普通页脚，保留右侧页码 |
| `\warningbar{内容}` | 一段提醒 | 红色背景、白字；替代普通页脚，保留右侧页码 |
| `\keypoint{短语}` | 栏内关键词 | 亮黄 `#FFFF00`；所在结论/警示栏统一采用加粗字体，本命令自身只设置颜色 |
| `\referencebar{来源文字}` | 自由文本，可含引用命令 | 淡主题色来源区，位于普通页脚或结论/警示栏上方；17 bp |

建议写在页面正文之后；同一页最多一种结论/警示栏，最多一个参考文献栏。同一种重复调用不会累计生成多条，后一次会覆盖保存的内容。不要用于 `[plain]` 页面，这些栏依赖普通页脚模板输出。

```tex
\begin{frame}{页标题}
  示例正文。
  \referencebar{来源：\cite{demo-reference} \citetitle{demo-reference}。}
  \takeaway{本页结论：\keypoint{关键发现}。}
\end{frame}
```

组合时先参考文献栏、再结论或警示栏。结论/警示栏 26 bp，基准高度与普通页脚同为 48 bp，多行时可增高；需要为内容留出空间，不自动压缩正文。黄色关键词用于深色信息栏，不建议直接放在白底正文。

## 10. 参考文献与封底

| 接口 | 来源 | 用途 |
| --- | --- | --- |
| `\addbibresource{references.bib}` | BibLaTeX | 导言区指定统一文献库 |
| `\cite{文献键}` | BibLaTeX | 数字式文献引用，可放正文或来源栏 |
| `\citeauthor{键}` / `\citetitle{键}` / `\citeyear{键}` | BibLaTeX | 输出作者 / 标题 / 年份 |
| `\nocite{*}` | BibLaTeX | 将库中全部文献纳入末尾列表；若只列实际引用文献，删除主文件这一行 |
| `\printbibliography[heading=none]` | BibLaTeX | 输出列表，避免与封底自带文献标题重复 |
| `\closingmessage{文字}` | 自定义 | 导言区填写结束语 |
| `\closingpage{内容}` | 自定义 | 输出封底，可传入文献列表 |

```tex
% 导言区
\closingmessage{敬请批评指导，欢迎交流讨论！}
% 文档末尾
\begin{frame}[plain]
  \closingpage{\printbibliography[heading=none]}
\end{frame}
```

文献使用 BibTeX 后端，按作者、年份、标题排序生成编号。当前虚构占位文献必须在正式报告中替换；不把它当作真实来源。封底不显示姓名或页脚；结束语 40 bp，文献 18 bp，文献标题保持正文大小。文献区随条目增高，结束语在剩余空间居中；不自动缩字或另起文献页，较多文献需重新安排并检查容量。

## 11. 维护接口：不建议正文直接依赖

下列定义用于主题与版式内部组合。列出是为了便于维护，不作为撰写汇报时的默认调用方式。

| 分类 | 现有定义 | 维护用途 |
| --- | --- | --- |
| 素材路径与渲染 | `\BrandLockup`、`\LabLogo`、`\InstitutionLogo{宽度}`、`\LabMark{宽度}` | 替换品牌素材；后两个尊重 Logo 开关，学校组合图已有透明边缘裁切设置 |
| 页眉 Logo | `\HeaderLogoWidth`、`\HeaderLogoSpace`、`\HeaderLogo` | 控制页眉标识宽度和标题避让空间 |
| 页面边距 | `\DeckMargin`、`\EdgeMargin` | 正文 18.9 mm；页眉页脚 8 mm；分隔线贯通全宽 |
| 标题与色彩 | Beamer 字体/颜色模板、`Brand`、`Ink`、`Muted`、`Completed`、`HeadingRule`、`PageHeading`、`TocEntry`、`TakeawayRed`、`TakeawayYellow` | 配色在主题文件，字体和公共排版在 layout 中统一维护 |
| 规则与编号 | `\HeadingRuleWidth`、`\SubsectionNumber{章号}{节号}` | 页眉横线宽度与二级序号格式 |
| 目录内部状态 | `\TocIndent`、`\TocNumberWidth`、`\TocPanel{内容}`、`\ifSectionAgenda` | 目录缩进、编号宽度、当前章背景及页面状态；由章节钩子自动维护 |
| 页脚与页码 | `\DeckPage`、`\PageSlot`、`\PageSlotWidth`、`\FooterHeight`、`\CenterVertically{内容}` | 输出 PDF 页序/总页数、预留页码区及垂直对齐 |
| 信息栏内部 | `\FooterBanner{背景色}{内容}`、`\BannerLeading`、`\BannerPadding`、`\BannerText`、`\BannerFill` | 结论栏与警示栏的共用实现，正文优先调用两种语义命令 |
| 页级缓存 | `\TakeawayBox`、`\TakeawayPage`、`\ReferenceBox`、`\ReferencePage` | 保存并定位当前页面的底部信息栏；不在正文手动设置 |
| 信息存储 | `\insertadvisor`、`\insertclosingmessage` | 存储导师与结束语，由设置命令更新 |
| 开关内部状态 | `\ifShowSchoolLogo`、`\ifShowLabLogo` 及其 true/false 状态命令 | 主题加载时读取 main 中的字符串配置；不逐页切换 |
| 公式引用原实现 | `\OriginalEquationReference` | 包装主题色公式引用时保存的原始实现 |

加载主题后再次改 Logo 字符串不会重新计算页眉预留宽度，因此应在主题前配置。一般写报告只修改主文件与章节；确需改公共样式时改共享定义，不逐页覆盖字体和间距。

## 12. 使用与验证约束

- 正文段落、列表、表格、公式主体不小于 24 bp；图片说明、文献与页码采用已约定的辅助字号。不要用 frame 的 `shrink` 或整体缩放内容绕过正文要求。
- 内容多时优先精简或拆页；目录、自由图片布局和封底均不保证任意内容自动适配。
- 新增或调整页面后运行完整 `latexmk main.tex`，检查未定义引用与溢出，并查看对应 PDF 页面；仅编译成功不足以证明布局合理。
- 编译、VS Code 预览与 SyncTeX 操作见 [编辑器与编译说明](editor-setup.md)；skill 复用这些项目配置。
- [write-academic-slides](../.agents/skills/write-academic-slides/SKILL.md) 引用本文选择组件；制作约定确认与执行流程见该 skill，已定写作原则与后续方向见 [项目规划](project-plan.md)，不在本文另建一套内容语法。
