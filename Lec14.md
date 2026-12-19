## Data transformation

 原始数据并非以文本形式 text 呈现，它是 HTML、PDF（arxiv）或目录（代码库）。

HTML to text：

- 移除样板内容（例如导航、广告）并提取内容 content。

  对于 哪些 content是有益的并不明确。

- 网页中的图片：有损 lossy 处理。（linearize）

从 HTML to Text的方法 是 rule-based，工具有 trafilatura, resiliparse, jusText, lynx 等。

> 十分迅速，简单。 但任何基于规则的处理都存在一定的失败率.

PDF 格式：

[PDF数据集](https://huggingface.co/spaces/HuggingFaceFW/FinePDFsBlog)

- 从 PDF to text，通常要 OCR
- 虽然PDF在互联网中占比很小，但一般来说, PDF文件的质量高于HTML 文件.
- 对PDF 需要进行大量的清理和过滤工作。
- PDF转换过程中会有很多布局信息缺失。



## filtering

过滤算法：

给定目标 T 和原始 R，找到 R 中与 T 相似的子集。

- 算法能从目标数据中泛化
- 过滤速度极快

1. 先根据 R 和 T 训练模型, 建立评分标准
2. 根据 R 中数据的得分进行筛选

分类器：

- Generative model：
- Simple classifier：通常用 fastText

使用分类器对每个新文档打分，根据自己设置的threshold来过滤。

这是 model-based filtering。



**Language identification：**给定一段文本，判断属于哪种语言 （如English）。

使用 fastText（由Meta训练）模型。



