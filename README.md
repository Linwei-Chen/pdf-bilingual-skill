# pdf-bilingual

把英文 PDF 做成**一段英文、一段中文**的对照版。中文紧跟对应英文，阅读时可以直接对照原句，复制时能单独选中译文。

适用于 Codex 和 ZCode。核心是一个 [SKILL.md](./SKILL.md) 提示词文件。当前对话模型负责翻译和逐段二审，运行环境里的工具负责提取文字、排版和技术验证。

## 先看效果

假设输入文件是 `paper.pdf`，默认输出为 `paper_英中对照.pdf`。下面用两段示例展示阅读顺序。

> The model reduced the average error from 10% to 8%.
>
> 该模型将平均误差从 10% 降至 8%。
>
> The improvement was smaller on unseen data.
>
> 在未见过的数据上，改善幅度较小。

排版时尽量保留英文原有的字体、换行、分栏、图表和公式。中文匹配对应段落的字号、字重、颜色和缩进。为容纳译文，后续内容会下移，页面可能变长，页宽保持不变。

如果希望逐句学懂背景知识、术语和推理过程，可以使用 [paper-tutor](https://github.com/Linwei-Chen/paper-tutor-skill) 生成离线自学网页。两个 Skill 可以独立使用。

## 安装

选择你使用的应用，执行对应的一组命令。以下命令在 macOS 或 Linux 终端中运行，需要已安装 Git。已有同名目录时，请先看下方的更新说明。

**Codex**

```bash
mkdir -p "$HOME/.codex/skills"
git clone https://github.com/Linwei-Chen/pdf-bilingual-skill.git "$HOME/.codex/skills/pdf-bilingual"
```

**ZCode**

```bash
mkdir -p "$HOME/.zcode/skills"
git clone https://github.com/Linwei-Chen/pdf-bilingual-skill.git "$HOME/.zcode/skills/pdf-bilingual"
```

也可以打开 [SKILL.md 原始文件](https://raw.githubusercontent.com/Linwei-Chen/pdf-bilingual-skill/main/SKILL.md)，将它另存到对应应用的 `skills/pdf-bilingual/` 目录。文件名保留为 `SKILL.md`，注意不要多出一层文件夹或 `.txt` 后缀。

安装后新建会话，在技能列表里查找 `pdf-bilingual`。如果列表尚未刷新，重启应用再查看。

## 开始使用

**下面的内容发到应用的对话框里。** 先上传英文 PDF，再输入以下提示。也可以把示例中的文件名换成应用能读取的完整路径。

```text
$pdf-bilingual 请把附件 paper.pdf 制作成英中逐段对照 PDF，保留书签和链接。
```

ZCode 也可以用斜杠命令指定技能。

```text
/skill pdf-bilingual 请处理附件 paper.pdf，生成英中对照 PDF。
```

### 双栏论文，公式和图表较多

```text
$pdf-bilingual 请翻译附件全文，包括标题、图注、表注和脚注。
按阅读顺序接好跨栏、跨页的段落。保留原公式、变量、上下标和引用编号。
完成后告诉我哪些页面的布局发生了变化。
```

### 长文档分批处理

```text
$pdf-bilingual 请分批完成整本报告，全文沿用同一份术语表。
每批翻译后逐段对照英文原稿二审，说明已审完和待审的范围。
最后合并为一个 PDF，检查批次交界处有没有漏译或重复。
```

### 指定术语和阅读器

```text
$pdf-bilingual 将 baseline 统一译为“基线”，保留模型名称和缩写。
我主要用 macOS「预览」阅读，请尤其检查中文跨行复制是否夹带英文。
如果无法在这个阅读器里实测，请说明用了什么工具、还有哪些项目未验证。
```

## 如何检查成品

| 检查项 | 可以怎么试 |
| --- | --- |
| 译文是否忠实 | 对照带否定、百分比、比较范围的句子。例如“从 10% 降到 8%”相差 2 个百分点。 |
| 段落是否完整 | 找一段跨两栏或两页的英文，检查中文是否接在整段之后，图表前后的句子是否连贯。 |
| 中文是否正常显示 | 在常用阅读器重新打开文件，检查生僻字、希腊字母、上下标和数学符号。 |
| 能否准确选中 | 先搜索一个中文短语，再用鼠标拖选一行、跨两行，粘贴到纯文本编辑器，确认没有多出别行或隐藏英文。 |
| 导航是否有效 | 点击目录书签、文内引用和外部链接，检查是否跳到正确位置。 |

这些检查用于验收文件。Skill 仍要求当前模型逐段对照英文原稿二审，禁止用脚本或抽查代替。

## 常见问题

**中文看得见，为什么复制时混入了英文？**

一种常见原因是排版时反复插入整页英文，只把局部显示出来。阅读器可能仍能选中被遮住的文字。另一种原因是相邻行的选区重叠。把原件、成品、出错页码和阅读器名称一起交给模型，可以直接这样描述。

```text
请修复第 2 页中文跨行复制时带出英文的问题。保留现有译文和版式，
检查隐藏的重复文字、字体映射和相邻行选区。另存修复版，并用同一段文字复测。
```

**扫描件可以处理吗？**

需要运行环境支持文字识别（OCR）。扫描模糊、复杂表格和公式会增加识别难度。建议先用有代表性的几页检验效果，尤其留意小数点、负号和上下标。

**需要单独配置翻译接口吗？**

Skill 要求当前对话模型亲自翻译，不另调翻译服务。生成文件仍需要应用能读取原件、写入 PDF，并使用合适的中文字体和排版工具。不同阅读器对文字选区的处理可能有差异。

## 更新

通过上面的 Git 命令安装后，在终端执行对应的一行。如果手动安装过，请先备份个人修改，再用新版 [SKILL.md](./SKILL.md) 更新。

```bash
# Codex
git -C "$HOME/.codex/skills/pdf-bilingual" pull --ff-only

# ZCode
git -C "$HOME/.zcode/skills/pdf-bilingual" pull --ff-only
```
