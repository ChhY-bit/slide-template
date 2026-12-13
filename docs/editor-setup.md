# 编译、预览与源码定位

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
