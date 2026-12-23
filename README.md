# 学术幻灯片模板

- 面向课题组学术交流的 LaTeX Beamer 模板。
- 支持中英文固定标签、三种配色主题、公式图表编号、信息栏和参考文献。
- [查看示例 PDF](main.pdf) · [组件与命令参考](docs/components.md)。

**建议使用 AI 修改模板和汇报内容。** 通过[仓库自带的 Skill](#使用-ai-skill)，用自然语言描述想改的地方，就能让 AI 编辑 LaTeX 源码、编译并检查 PDF。新建汇报时，一份简略大纲或几条笔记就可以开始。

## 模板预览

### 主题对比

| PICO 蓝（默认） | 北理工绿 | 延安红 |
| :---: | :---: | :---: |
| ![PICO 蓝章节目录](docs/previews/agenda.png) | ![北理工绿章节目录](docs/previews/agenda-bit-green.png) | ![延安红章节目录](docs/previews/agenda-bit-red.png) |
| `pico-blue` | `bit-green` | `bit-red` |

在 [main.tex](main.tex) 中只启用一行主题设置。例如，切换到延安红时，取消 `\input{theme/bit-red.tex}` 前的 `%`，并注释掉当前主题。

### 版式示例

| 封面与表格 | 公式与图文排版 |
| :---: | :---: |
| ![学术汇报封面](docs/previews/cover.png) | ![行内公式与自动编号](docs/previews/equations.png) |
| ![三线表与表格引用](docs/previews/table.png) | ![左文右图与自动编号的图题](docs/previews/figures.png) |

## 快速开始

1. 下载或克隆完整项目，保留其中的 `.agents/` 目录。
2. 另行安装 TeX Live 等 TeX 发行版，确保包含 **XeLaTeX、latexmk 和 BibTeX**。
3. 推荐跳转到[使用 AI Skill](#使用-ai-skill)，复制适合你的提示词。也可以用 VS Code 或 TeXstudio 手动编辑。

### 手动编辑

1. 在 `main.tex` 中设置汇报信息、主题、语言和 Logo 开关。
2. 在 `sections/` 中编写章节，在 `references.bib` 中维护文献。
3. 在项目根目录编译，得到 `main.pdf`：

```sh
latexmk main.tex
```

- 仓库仅提供模板及配置，**不自带编译环境**。
- 现有正文、数据和文献均为占位示例，正式使用前请替换。

## 使用 AI Skill

用 Codex 或其他能读写本地文件、运行命令的 AI 工具打开项目根目录（包含 `main.tex` 的文件夹）。Codex 可自动发现仓库中的 [write-academic-slides](.agents/skills/write-academic-slides/SKILL.md)，无需单独安装。在对话框输入 `$write-academic-slides`，接着写下需求即可。

### 修改已有汇报

说明要改的位置、预期效果和需要保留的内容。局部修改可直接执行，无需重新确认整场汇报的安排。

```text
$write-academic-slides
请把主题切换为北理工绿，隐藏实验室 Logo，保留学校 Logo。
正文和封面文字保持不变。修改后请编译并检查 PDF。
```

### 新建汇报

上传材料、提供本地文件路径，或直接在对话中描述思路。下面的示例可以按实际情况改写。

```text
$write-academic-slides
我要做一次 10 分钟的中文组会汇报，主题是控制器设计。
目前只有设计笔记和一张仿真曲线，想请大家讨论参数选择。
请先根据附件建议汇报主线和内容取舍，指出还缺哪些信息。
等我确认制作约定后，再替换示例内容并生成 PDF。
```

首次制作时，AI 会先阅读材料，按需分轮提问，再汇总制作约定。你可以直接提出调整意见，或回复“按这个做”开始制作。完成后查看 `main.pdf`，可继续按页标题提出修改要求。

### 未识别 Skill 时

如果 Codex 未显示该 Skill，可重启 Codex，或将上面示例的第一行替换为以下指令。其他能读取项目文件的 AI 工具也可以用这种方式。

```text
请先阅读 .agents/skills/write-academic-slides/SKILL.md，按照其中的流程完成以下任务。
```

## 编译与预览

- VS Code 安装 **LaTeX Workshop** 后，可使用项目配置，保存自动编译。
- PDF 预览与源码双向定位操作见 [编辑器与编译说明](docs/editor-setup.md)。

## 相关文档

- [组件与命令参考](docs/components.md)：设置、版式、公式、图表与信息栏用法。
- [Skill 工作流程](.agents/skills/write-academic-slides/SKILL.md)：材料阅读、问答确认、制作与验证。
- [AI 协作规范](AGENTS.md)：仓库修改规则；`CLAUDE.md` 引用同一份规范。
- [项目规划](docs/project-plan.md) · [素材来源](assets/logos/README.md)。
