---
title: 'AsciiDoc'
description: '想写什么写什么'
pubDate: 'Jul 08 2022'
---

# AsciiDoc

官网 [AsciiDoc](https://asciidoc.org/) 
> # 以简洁全面的创作形式发布丰富内容。
> 
> AsciiDoc 是一种用于编写技术内容的纯文本标记语言。 它包含语义元素,并具备用于模块化和重用内容的功能。 AsciiDoc 内容可以使用文本编辑器进行合成,在版本控制系统中进行管理,并发布到多种输出格式。


1. 原生支持高级语义（无需 HTML 补丁）

Markdown 的核心设计目标是简单，这导致它在处理复杂格式时必须依赖嵌入原始 HTML。
而 AsciiDoc 原生支持： 
- **警告/提示框 (Admonitions)：** 直接使用 `NOTE:`、`TIP:`、`WARNING:` 等关键字即可生成美观的提示框。
- **复杂表格：** 支持跨行/跨列、嵌套表格以及在表格内放置多行代码块。
- **脚注与交叉引用：** 提供强大的文档内跳转和自动页码/章节引用功能。 

2. 标准统一，无“方言”困扰

Markdown 存在众多的“方言”（GitHub Flavored, CommonMark 等），导致同一份文件在不同编辑器中渲染效果不一。 

- **单一标准：** AsciiDoc 拥有严格的语法规范（由 [Asciidoctor](https://asciidoctor.org/) 驱动），保证了文档在任何环境下渲染的一致性。 

3. 强大的文档模块化 (`include`)

对于大型项目，AsciiDoc 的 `include` 指令是杀手锏。它允许你将一个巨大的文档拆分成多个小文件，或者直接在文档中引用外部源代码文件（并保持语法高亮）。这在 Markdown 中通常需要复杂的第三方插件或脚本才能实现。 

4. 真正多格式输出

虽然 Markdown 可以通过 Pandoc 转成其他格式，但 AsciiDoc 天生就为了发布而设计：

- **出版级 PDF：** 配合 Asciidoctor PDF，可以生成带目录、封面和页眉页脚的专业书籍。
- **其他格式：** 原生支持 HTML5、EPUB3、man pages（帮助手册）和 DocBook。 

5. 变量与属性管理

AsciiDoc 允许你定义**文档属性**（类似变量）。例如，你可以定义一个版本号变量 `{project-version}`，在全文多处引用。当版本更新时，只需修改文件开头的一行代码，全篇文档同步更新。 

总结建议

- **选择 Markdown：** 简单的项目说明（README）、个人笔记、博客短文。
- **选择 AsciiDoc：** 技术白皮书、软件用户指南、出版图书、需要多仓库协同的大型文档站（如使用 Antora）。


