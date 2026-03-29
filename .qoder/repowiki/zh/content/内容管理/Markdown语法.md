# Markdown语法

<cite>
**本文引用的文件**
- [_config.yml](file://_config.yml)
- [_config.butterfly.yml](file://_config.butterfly.yml)
- [package.json](file://package.json)
- [getting-started-with-blog.md](file://source/_posts/getting-started-with-blog.md)
- [spring-photography.md](file://source/_posts/spring-photography.md)
- [index.md（相册）](file://source/gallery/index.md)
- [index.md（关于）](file://source/about/index.md)
- [post.md（文章草稿模板）](file://scaffolds/post.md)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本文件为该Hexo博客项目的Markdown语法参考文档，覆盖基础语法（标题、段落、列表、链接、图片、代码块、表格等）与高级特性（摘要分隔符、引用块、主题增强功能等），并结合项目中的实际示例与配置说明，帮助你在写作时准确使用语法、规避常见问题，并充分利用Hexo与主题提供的渲染能力。

## 项目结构
本仓库采用标准Hexo目录组织方式，Markdown文章位于source/_posts目录，页面型内容位于source目录下的子路径，主题配置位于_config.butterfly.yml，全局Hexo配置位于_config.yml，渲染器与主题通过package.json声明。

```mermaid
graph TB
A["_config.yml<br/>全局配置"] --> B["渲染器：hexo-renderer-marked"]
A --> C["主题：hexo-theme-butterfly"]
D["package.json<br/>依赖声明"] --> B
D --> C
E["source/_posts/*.md<br/>文章内容"] --> F["渲染流程"]
G["source/about/index.md<br/>页面内容"] --> F
H["source/gallery/index.md<br/>页面内容"] --> F
F --> I["public/<br/>静态站点输出"]
```

**图表来源**
- [_config.yml:1-107](file://_config.yml#L1-L107)
- [package.json:1-28](file://package.json#L1-L28)

**章节来源**
- [_config.yml:1-107](file://_config.yml#L1-L107)
- [package.json:1-28](file://package.json#L1-L28)

## 核心组件
- 渲染器：hexo-renderer-marked（基于marked，支持DOM净化与安全策略）
- 代码高亮：highlight.js 或 prismjs（由配置决定）
- 主题：hexo-theme-butterfly（提供导航、美化、字体、懒加载等增强）
- 文章与页面：Markdown源文件位于source/_posts与source目录，配合Front Matter元数据

**章节来源**
- [_config.yml:48-59](file://_config.yml#L48-L59)
- [_config.butterfly.yml:16-21](file://_config.butterfly.yml#L16-L21)
- [package.json:14-27](file://package.json#L14-L27)

## 架构总览
下图展示Markdown内容从源文件到最终渲染的关键流程，包括摘要分隔符、图片处理、代码高亮与主题样式应用。

```mermaid
sequenceDiagram
participant Author as "作者"
participant Hexo as "Hexo引擎"
participant Renderer as "渲染器<br/>hexo-renderer-marked"
participant Sanitizer as "DOM净化<br/>dompurify"
participant Theme as "主题<br/>hexo-theme-butterfly"
participant Browser as "浏览器"
Author->>Hexo : 提交Markdown源文件
Hexo->>Renderer : 解析Markdown
Renderer->>Sanitizer : 净化HTML片段
Sanitizer-->>Renderer : 安全HTML
Renderer-->>Theme : 渲染结果含样式占位
Theme-->>Browser : 输出静态页面
```

**图表来源**
- [_config.yml:48-59](file://_config.yml#L48-L59)
- [package.json:21](file://package.json#L21)

## 详细组件分析

### 基础语法与示例
- 标题：使用#到######表示层级标题
- 段落：普通文本段落，空行分隔
- 列表：有序与无序列表
- 引用：以>开头的块级引用
- 链接：[文本](地址)
- 图片：![替代文本](地址)
- 代码块：三反引号包裹语言标识
- 表格：使用|与-构建
- 强调与删除线：*斜体*、**粗体**、~~删除线~~

示例来源（不含具体代码内容）：
- 标题与段落：[getting-started-with-blog.md:13-17](file://source/_posts/getting-started-with-blog.md#L13-L17)
- 列表：[getting-started-with-blog.md:21-25](file://source/_posts/getting-started-with-blog.md#L21-L25)
- 引用：[getting-started-with-blog.md:54](file://source/_posts/getting-started-with-blog.md#L54)
- 链接与图片：[index.md（关于）:24-25](file://source/about/index.md#L24-L25)
- 图片：[spring-photography.md:23](file://source/_posts/spring-photography.md#L23)
- 代码块：[getting-started-with-blog.md:35-40](file://source/_posts/getting-started-with-blog.md#L35-L40)

**章节来源**
- [getting-started-with-blog.md:13-55](file://source/_posts/getting-started-with-blog.md#L13-L55)
- [spring-photography.md:13-43](file://source/_posts/spring-photography.md#L13-L43)
- [index.md（关于）:24-28](file://source/about/index.md#L24-L28)

### 高级与特殊语法
- 摘要分隔符：<!-- more -->用于首页摘要截断
- Gallery标签：主题提供的galleryGroup标签用于相册分组展示

示例来源：
- 摘要分隔符：[getting-started-with-blog.md:17](file://source/_posts/getting-started-with-blog.md#L17)
- Gallery标签：[index.md（相册）:7-9](file://source/gallery/index.md#L7-L9)

**章节来源**
- [getting-started-with-blog.md:17](file://source/_posts/getting-started-with-blog.md#L17)
- [index.md（相册）:7-9](file://source/gallery/index.md#L7-L9)

### 代码高亮与渲染器配置
- 代码高亮器：highlight.js或prismjs（二者择一启用）
- 配置项：line_number、auto_detect、tab_replace、wrap、hljs、preprocess等
- 渲染器：hexo-renderer-marked（基于marked），内置DOM净化

示例来源：
- 高亮配置：[_config.yml:49-59](file://_config.yml#L49-L59)
- 渲染器声明：[package.json:21](file://package.json#L21)

**章节来源**
- [_config.yml:49-59](file://_config.yml#L49-L59)
- [package.json:21](file://package.json#L21)

### 主题增强与排版
- 导航与菜单：主题配置menu字段
- 代码块美化：highlight_theme、highlight_copy、highlight_lang、highlight_shrink
- 字体与全局样式：font字段
- 图片懒加载：lazyload.enable与field
- 页面美化：beautify.enable与title-prefix-icon

示例来源：
- 导航与菜单：[_config.butterfly.yml:2-8](file://_config.butterfly.yml#L2-L8)
- 代码块美化：[_config.butterfly.yml:16-21](file://_config.butterfly.yml#L16-L21)
- 字体设置：[_config.butterfly.yml:78-82](file://_config.butterfly.yml#L78-L82)
- 懒加载：[_config.butterfly.yml:93-96](file://_config.butterfly.yml#L93-L96)
- 页面美化：[_config.butterfly.yml:71-76](file://_config.butterfly.yml#L71-L76)

**章节来源**
- [_config.butterfly.yml:2-8](file://_config.butterfly.yml#L2-L8)
- [_config.butterfly.yml:16-21](file://_config.butterfly.yml#L16-L21)
- [_config.butterfly.yml:71-82](file://_config.butterfly.yml#L71-L82)
- [_config.butterfly.yml:93-96](file://_config.butterfly.yml#L93-L96)

### Front Matter与文章模板
- Front Matter：文章顶部的YAML元数据区域，用于设置标题、日期、标签、分类、封面等
- 文章模板：scaffolds/post.md定义新建文章的默认Front Matter结构

示例来源：
- Front Matter示例（文章）：[getting-started-with-blog.md:1-11](file://source/_posts/getting-started-with-blog.md#L1-L11)
- Front Matter示例（页面）：[index.md（关于）:1-5](file://source/about/index.md#L1-L5)
- 文章模板：[post.md（文章草稿模板）:1-6](file://scaffolds/post.md#L1-L6)

**章节来源**
- [getting-started-with-blog.md:1-11](file://source/_posts/getting-started-with-blog.md#L1-L11)
- [index.md（关于）:1-5](file://source/about/index.md#L1-L5)
- [post.md（文章草稿模板）:1-6](file://scaffolds/post.md#L1-L6)

### 数据流与处理逻辑
以下流程图展示了从Markdown到最终页面的关键步骤：

```mermaid
flowchart TD
Start(["开始"]) --> Parse["解析Markdown"]
Parse --> More["检测摘要分隔符"]
More --> Split{"存在摘要？"}
Split --> |是| Excerpt["生成摘要"]
Split --> |否| Full["全文渲染"]
Excerpt --> Highlight["代码高亮"]
Full --> Highlight
Highlight --> Sanitize["DOM净化"]
Sanitize --> Theme["主题样式应用"]
Theme --> Output["生成静态页面"]
Output --> End(["结束"])
```

**图表来源**
- [getting-started-with-blog.md:17](file://source/_posts/getting-started-with-blog.md#L17)
- [_config.yml:49-59](file://_config.yml#L49-L59)
- [package.json:21](file://package.json#L21)

## 依赖分析
- 渲染器依赖：hexo-renderer-marked依赖marked与jsdom，并集成dompurify进行安全净化
- 代码高亮：highlight.js与prismjs二选一，由配置控制
- 主题依赖：hexo-theme-butterfly提供页面布局与样式增强

```mermaid
graph LR
Hexo["Hexo核心"] --> MR["hexo-renderer-marked"]
MR --> Marked["marked"]
MR --> JSDOM["jsdom"]
MR --> DOMPurify["dompurify"]
Hexo --> Theme["hexo-theme-butterfly"]
Hexo --> HL["highlight.js 或 prismjs"]
```

**图表来源**
- [package.json:21](file://package.json#L21)
- [_config.yml:49-59](file://_config.yml#L49-L59)

**章节来源**
- [package.json:14-27](file://package.json#L14-L27)
- [_config.yml:49-59](file://_config.yml#L49-L59)

## 性能考虑
- 启用代码行号与预处理可能增加渲染时间，建议在文章较多时按需开启
- 图片懒加载可提升首屏性能，适用于相册与多图场景
- 使用摘要分隔符避免首页渲染过多内容
- 合理选择高亮器（highlight.js vs prismjs），根据项目规模与需求权衡

[本节为通用建议，不直接分析具体文件]

## 故障排查指南
- 代码高亮未生效
  - 检查高亮器配置是否正确启用（highlight.js或prismjs）
  - 参考：[_config.yml:49-59](file://_config.yml#L49-L59)
- 图片显示异常
  - 确认图片URL有效且可访问
  - 检查主题懒加载配置
  - 参考：[_config.butterfly.yml:93-96](file://_config.butterfly.yml#L93-L96)
- 摘要截断不符合预期
  - 确认使用了正确的摘要分隔符
  - 参考：[getting-started-with-blog.md:17](file://source/_posts/getting-started-with-blog.md#L17)
- Gallery标签无效
  - 确认主题已启用galleryGroup标签
  - 参考：[index.md（相册）:7-9](file://source/gallery/index.md#L7-L9)

**章节来源**
- [_config.yml:49-59](file://_config.yml#L49-L59)
- [_config.butterfly.yml:93-96](file://_config.butterfly.yml#L93-L96)
- [getting-started-with-blog.md:17](file://source/_posts/getting-started-with-blog.md#L17)
- [index.md（相册）:7-9](file://source/gallery/index.md#L7-L9)

## 结论
本项目基于Hexo与Butterfly主题，采用hexo-renderer-marked进行Markdown渲染，并通过Front Matter与主题配置实现良好的内容管理与视觉呈现。遵循本文档的语法规范与最佳实践，可在保证可读性的同时获得稳定的渲染效果与良好的用户体验。

[本节为总结性内容，不直接分析具体文件]

## 附录
- 写作最佳实践
  - 使用清晰的标题层级，避免过度嵌套
  - 在长文使用摘要分隔符，提升首页加载速度
  - 图片尽量使用外链或本地资源，确保可访问性
  - 代码块指定语言，便于高亮与阅读
  - 合理使用引用块表达强调或摘录
- 常见错误与解决
  - 语法错误：检查反引号、方括号、括号配对
  - 渲染异常：确认渲染器与高亮器配置一致
  - 样式错乱：检查主题配置与CSS覆盖关系

[本节为通用建议，不直接分析具体文件]