# 学术幻灯片模板

- 面向课题组学术交流的 LaTeX Beamer 模板。
- 支持中英文固定标签、三种配色主题、公式图表编号、信息栏和参考文献。
- [查看示例 PDF](main.pdf) · [组件与命令参考](docs/components.md)。

## 模板预览

| 封面与章节目录 | 公式与图文排版 |
| :---: | :---: |
| ![学术汇报封面](docs/previews/cover.png) | ![行内公式与自动编号](docs/previews/equations.png) |
| ![高亮当前章节并展开小节的目录](docs/previews/agenda.png) | ![左文右图与自动编号的图题](docs/previews/figures.png) |

## 快速开始

1. 下载或克隆项目，用 VS Code 或 TeXstudio 打开项目文件夹。
2. 另行安装 TeX Live 等 TeX 发行版，确保包含 **XeLaTeX、latexmk 和 BibTeX**。
3. 在 `main.tex` 中设置汇报信息、主题、语言和 Logo 开关。
4. 在 `sections/` 中编写章节，在 `references.bib` 中维护文献。
5. 在项目根目录编译，得到 `main.pdf`：

```sh
latexmk main.tex
```

- 仓库仅提供模板及配置，**不自带编译环境**。
- 可使用下方 skill，让 AI 协助设置、编写与编译。
- 现有正文、数据和文献均为占位示例，正式使用前请替换。

## 使用 AI Skill

1. 在能访问本地文件的 AI 工具中打开本项目。
2. 提供 Markdown 底稿、其他附件或简略思路。
3. 发送以下提示词，通过文件路径使用 skill，无需先安装：

```text
请阅读并使用 .agents/skills/write-academic-slides/SKILL.md，
根据我提供的材料制作学术汇报。
请先阅读材料，通过问答确认需求，待我确认制作约定后再开始制作。
```

### 自动识别与注册

- **含义**：让 AI 工具将 skill 识别为可用能力，使用时不必每次提供文件路径。
- **Codex**：本项目已采用标准目录 `.agents/skills/`，在项目中使用 Codex 时可自动发现，无需另行安装；识别后可通过 `$write-academic-slides` 调用。
- **未显示时**：重启 Codex；也可直接使用上面的文件路径提示词。
- **其他 AI 工具**：按各自规则发现或安装 skill，也可让其直接读取本项目的 skill 文件。

## 编译与预览

- VS Code 安装 **LaTeX Workshop** 后，可使用项目配置，保存自动编译。
- PDF 预览与源码双向定位操作见 [编辑器与编译说明](docs/editor-setup.md)。

## 相关文档

- [组件与命令参考](docs/components.md)：设置、版式、公式、图表与信息栏用法。
- [Skill 工作流程](.agents/skills/write-academic-slides/SKILL.md)：材料阅读、问答确认、制作与验证。
- [AI 协作规范](AGENTS.md)：仓库修改规则；`CLAUDE.md` 引用同一份规范。
- [项目规划](docs/project-plan.md) · [素材来源](assets/logos/README.md)。
