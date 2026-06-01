# 成都信息工程大学硕士学位论文 LaTeX 模板

这是一个按照成都信息工程大学硕士学位论文格式要求整理的 LaTeX 模板，适用于使用 XeLaTeX 编写中文硕士学位论文。

## 制作依据

本模板主要参考仓库根目录下 `硕士学位论文格式规范要求/` 中的以下文件制作：

- `成都信息工程大学硕士学位论文规范.doc`
- `（2025年版）中文硕士学位论文格式范例.docx`
- `（2025年版）中文硕士学位论文格式范例.pdf`
- `附件1：UDC分类号中文版.pdf`

模板尽量按照上述 Word 模板和 PDF 范例落实封面、声明页、摘要、目录、正文、图表、公式、参考文献、成果简介、致谢、页眉页脚等格式要求。

## 文件结构

```text
.
├── latex-template/             # LaTeX 模板目录
│   ├── cuitthesis.cls          # 论文模板类文件，主要格式都在这里定义
│   ├── main.tex                # 主文件，填写论文信息并组织全文
│   ├── main.pdf                # 示例编译结果
│   ├── chapters/               # 正文章节文件
│   └── figures/                # 图片资源
├── 硕士学位论文格式规范要求/      # 学校 Word/PDF 格式规范与范例
└── README.md
```

## 编译方法

请使用 XeLaTeX 编译。推荐命令：

```bash
cd latex-template
latexmk -g -pdf -interaction=nonstopmode -xelatex main.tex
```

编译成功后会生成：

```text
main.pdf
```

如果没有安装 `latexmk`，也可以多次运行 `xelatex main.tex`，直到目录和交叉引用稳定。

## 使用方法

### 1. 填写论文基本信息

打开 `latex-template/main.tex`，在文件开头填写封面和论文信息：

```tex
\cuitclassification{}
\cuitudc{}
\cuitsecurity{公开}
\cuitstudentnumber{}
\cuitcoverctitle{论 文 中 文 题 目}
\cuitcoveretitle{Dissertation in English}
\cuitctitle{学位论文题目中文名称}
\cuitetitle{Dissertation in English}
\cuitauthor{}
\cuitcollege{}
\cuitdegreetype{}
\cuitstudytype{}
\cuitdiscipline{}
\cuitresearchfield{}
\cuitsupervisor{姓名\quad 职称}
\cuitcosupervisor{姓名\quad 职称}
\cuitfinishdate{\qquad 年\qquad 月}
```

不需要显示的字段可以留空。封面顶部的分类号、UDC、编号等空值不会显示横线。

### 2. 编写摘要和关键词

中文摘要使用：

```tex
\begin{cuitabstractcn}
这里写中文摘要内容。
\cuitkeywords{关键词一，关键词二，关键词三}
\end{cuitabstractcn}
```

英文摘要使用：

```tex
\begin{cuitabstracten}
Write the English abstract here.
\cuitenglishkeywords{Keyword One, Keyword Two, Keyword Three}
\end{cuitabstracten}
```

关键词建议 3-5 个。中文关键词之间使用中文逗号 `，`，英文关键词之间使用英文逗号 `,`。

### 3. 编写正文

正文建议按章节拆分到 `latex-template/chapters/` 目录中，然后在 `latex-template/main.tex` 中引入：

```tex
\include{chapters/chapter1}
\include{chapters/chapter5}
```

章节标题按普通 LaTeX 写法即可：

```tex
\chapter{绪论}
\section{课题研究的重要意义}
\subsection{几种常用的雪深测量方法}
```

模板已设置：

- 一级标题：宋体三号加粗居中
- 二级标题：宋体四号加粗左对齐
- 三级标题：宋体小四号加粗左对齐
- 正文：中文宋体小四，英文和数字 Times New Roman，小四，固定 20 磅行距

### 4. 插入图、表和公式

图片可按常规 LaTeX 写法插入：

```tex
\begin{figure}[htbp]
  \centering
  \includegraphics[width=0.6\textwidth]{figures/example.png}
  \caption{试验装置图}
\end{figure}
```

表格示例：

```tex
\begin{table}[htbp]
  \centering
  \caption{试验测试用具及性能指标}
  \begin{tabular}{ccc}
    \hline
    序号 & 名称 & 主要性能指标 \\
    \hline
    1 & 传感器 & 分辨率 1 mm \\
    \hline
  \end{tabular}
\end{table}
```

公式示例：

```tex
\begin{equation}
  E = mc^2
\end{equation}
```

模板已设置图、表、公式按章编号，如 `图 1-1`、`表 1-1`、`(1-1)`。

### 5. 参考文献、附录、成果和致谢

当前示例使用 `thebibliography` 环境写参考文献：

```tex
\begin{thebibliography}{99}
\bibitem{ref-example} 作者. 文献题名[J]. 期刊名,年份,卷(期):页码.
\end{thebibliography}
```

参考文献标题为宋体三号加粗，内容为中文宋体小四、英文和数字 Times New Roman 小四，固定 20 磅行距。作者、著者、译者若为多人，建议写出前 3 位；3 人以上在著录 3 人姓名后加“等”字。

如需添加附录，可使用：

```tex
\cuitappendix{附录标题}
这里写附录内容。
```

附录标题格式同参考文献；附录内容为中文宋体小四、英文和数字 Times New Roman，小四，固定 20 磅行距，首行缩进 2 个汉字符。

成果简介使用：

```tex
\cuitachievement
这里写作者简历及攻读学位期间发表的学术论文与研究成果。
```

成果简介标题为宋体三号加粗，正文为宋体小四、固定 20 磅行距。内容应列出在校期间发表的论文及期刊名称，以及完成的项目名称、类型；学术论文条目的书写格式可参考参考文献格式。

致谢使用：

```tex
\cuitacknowledgement
这里写致谢内容。
```

## 已实现的主要格式

- A4 页面，上下边距 2.5 cm，左右边距 3 cm。
- 封面按学校硕士学位论文格式制作，封面主体信息使用仿宋风格，英文和数字使用 Times New Roman；封面顶部不显示横线或点线，`UDC:` 无字母间空格，且 `UDC:` 与 `编 号:` 的冒号对齐。
- 封面、扉页、封底页不显示页眉；声明页开始到最后页显示页眉“成都信息工程大学硕士学位论文”并带横线，页眉为宋体小五居中。
- 中文摘要、英文摘要均与前后内容分页排版；中文摘要标题为“摘 要”，宋体三号加粗居中，段前段后 0.5 行；正文小四，固定 20 磅行距。
- 英文摘要标题 Times New Roman 四号加粗居中；正文 Times New Roman 小四，固定 20 磅行距；关键词标签加粗，英文关键词之间使用英文逗号分隔。
- 目录标题宋体三号加粗居中，段前段后 0.5 行；目录点线较密，页码右对齐，四级标题默认不显示。
- 正文从开始到结尾页脚为“第 X 页 共 X 页”，宋体小五居中。
- 正文一级标题、二级标题、三级标题分别按学校规范设置字号、加粗、对齐方式、段前段后 0.5 行和固定 20 磅行距；正文段落宋体小四，首行缩进 2 个汉字符，固定 20 磅行距。
- 图题置于图下方，表题置于表上方，均按章编号，宋体五号居中，固定 20 磅行距；续表表头按规范靠右显示。
- 公式居中，编号按章编号并右对齐，中文使用宋体五号，英文和数字使用 Times New Roman 五号。
- 参考文献、附录、作者简历及成果、致谢进入目录，并按学校规范设置标题字号、正文小四和固定 20 磅行距。
- 去除了双面排版自动插入的空白页。

## 注意事项

本模板是依据当前目录中的学校规范、Word 模板和 PDF 范例整理出的 LaTeX 实现。由于 Word/WPS 与 LaTeX 的排版机制不同，字体渲染、行距、字距、表格线位置、页眉页脚距离、目录点线密度等细节可能仍存在细微差别。

如果学校之后发布新的格式标准、学院有额外要求，或导师/研究生院对某些细节有明确意见，请以最新正式标准为准，并在 `latex-template/cuitthesis.cls` 中自行微调相应参数。
