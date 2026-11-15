# MdBlogs

一套使用 Markdown 文件组成的博客和知识库前端应用，特别适用于纯静态前端部署。

## 工作模式

MdBlogs 使用 Hyper-JSON Engine 作为渲染引擎。其汇总并路由至对应 Markdown 文件，以此作为页面渲染的内容主体。

### 静态文件索引

系统通过 HTTP 或 HTTPS 请求读取配置和 Markdown 文件，不会自动遍历目录，也不要求后端数据库。配置和索引可以保存在一个静态 JSON 文件中。

因此，除了 Markdown 文档外，还需要一个 JSON 文件作为统一配置，通常放在博客或知识库的根目录中。MdBlogs 依赖该文件管理博客文章、知识库文章及其它站点配置项：它记录文章信息和文件路径，定义知识库的层级结构，并配置站点名称、路由别名等设置。

本手册的示例将该文件命名为 `config.json`，并在渲染站点时将其 URL 传给 MdBlogs。文件名和位置可以自行调整，但传入的 URL 必须与之对应。跨域请求需要目标服务器允许 CORS。

### 呈现与路由

当最终用户从浏览器访问时，访问该 HTML 时将呈现首页，内含知识库和博客目录。点击一项后，页面地址会变更，增加 `?` 及后面一串路由地址，同时页面主体区域呈现选中的文档。

## 安装

目前，MdBlogs 随 Hyper-JSON Engine（Hje）发布，并无独立的 NPM 包。下面的快速搭建示例以浏览器直接加载脚本为例。

### NPM

```bash
npm i hje
```

安装后，可从 `node_modules/hje/dist/` 取得浏览器脚本和 Schema 文件，并通过静态服务器发布。`mdblogs.bundle.js` 包含 Hje 和 MdBlogs；`mdblogs.js` 只包含 MdBlogs，需要先加载 Hje。

当前版本的 `hje/modules/mdblogs` 依赖全局 `Hje`；仅通过普通模块导入 Hje 不一定能满足此依赖，使用 CommonJS 或打包工具时需先确认运行环境提供全局 `Hje`。以下浏览器示例不依赖模块打包。

### 直接引入JS文件

在与 `config.json` 同一目录下创建 `index.html`：

```html
<!doctype html>
<html lang="zh">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>示例站点</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/hje/css/site.org.css">
  <script src="https://cdn.jsdelivr.net/npm/marked@18.1.0/lib/marked.umd.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/hje/dist/mdblogs.bundle.js"></script>
</head>
<body>
  <main id="content"></main>
  <script>
    DeepX.MdBlogs.render("content", "./config.json", { title: true });
  </script>
</body>
</html>
```

示例中的 Hje jsDelivr 地址未指定版本号，因此指向最新发布版本；marked 的地址则已指定版本。生产环境建议通过 `hje@<版本号>/dist/mdblogs.bundle.js` 指定 Hje 的具体版本，并将样式表固定为同一版本，以避免新版本发布后产生非预期变化。请确保所选版本提供上述文件。

也可以分别加载 `hje/dist/index.js` 和 `hje/dist/mdblogs.js`，前者必须在后者之前，并将两者固定为同一版本。

### 依赖

- MdBlogs 依赖 Hje；使用 `mdblogs.bundle.js` 时无需另行加载。
- 默认使用全局 `marked.parse` 渲染 Markdown；没有可用的 marked 时会显示 Markdown 原文。也可设置 `DeepX.MdBlogs.hooks.renderMd = (element, md) => { /* 渲染到 element */ }`，使用自己的渲染器。
- 若 Markdown 内容不可信，应在渲染后插入 DOM 前进行适当的 HTML 清理；marked 本身不负责清理生成的 HTML。

## 快速搭建

只需将 Markdown 文件及内附的图片，按照约定的文件目录结构放置，并将信息填入至配置中，便可完成搭建。

假设需要同时支持博客和知识库：其中，博客有3篇，包括2024年一篇和2025年两篇；知识库也是3篇。

### 文件目录结构

所有的文章需要放置在目录中，建议为每一篇文章创建文件夹，并将内附图片也放置于对应文件夹或子文件夹内。

不过请特别注意，博客文章需要在外层还有一级目录，且该级目录需要是以博客发布的年份来命名。也就是说，示例中的场景，至少需要两个文件夹，分别名为 `2024` 和 `2025`。知识库则无此要求。下方是依据示例所建立的文件夹结构。

```
- 2024
  - blog-a
    - README.md
- 2025
  - blog-b
    - README.md
  - blog-c
    - article.md
- intro
  - README.md
- tools
  - cli.md
  - gui.md
- config.json (配置文件)
- index.html (页面入口)
```

以上示例不同文章采用了不同的目录存放形态，这些形态都是受支持的。

- 博客 A 和 B 均放置于对应年份目录下自己的目录中，且主体文章的文件命名为 `README.md`，这个名字是 Markdown 目录结构中经典的目录介绍文件名；
- 而博客 C 则使用了自定义文件名 `article.md`；
- 同样的，知识库文章《介绍》被放置于自身独立目录 `intro` 中，且命名为经典的 `README.md`；
- 于此同时，另外两篇知识库文章则放置于同一个目录 `tools` 中，并分别有不同的文件名 `cli.md` 和 `gui.md`。

### 配置文件填写

在 `config.json` 中，配置以下内容，将这些文章引入进来，并添加更多附加信息。其中，

- 博客均放置于 `blog` 字段中，该字段是个数组，里面元素均为对象，通过配置 `name` 为文章名、`dir` 为目录名（不含年份）、`file` 为文件名（如果为 `README.md` 可简写为布尔值 true）、`date` 为发布日期（采用 `YYYYMMDD` 格式），另外还可以有作者姓名 `author`、关键词 `keywords`、简介 `intro` 等可选字段。博客文章按照从早到新顺序排列，展示时会自动以此进行倒序。
- 知识库文章放置于 `docs` 字段中，结构与博客的类似，不过其内元素 `date` 不再为必选而是可选，以及 `dir` 目录需要是完整的相对路径。另外，知识库文章支持树形结构，通过在需要设置子文章的文章结构中，新增 `children` 字段，值为数组，放置各子文章对象结构。

```json
{
  "name": "示例站点",
  "blog": [
    {
      "name": "博客 A",
      "date": "20241020",
      "dir": "blog-a",
      "file": true
    }, {
      "name": "博客 B",
      "date": "20250201",
      "dir": "blog-b",
      "file": true
    }, {
      "name": "博客 C",
      "date": "20250201",
      "dir": "blog-c",
      "file": "article.md"
    }
  ],
  "docs": [
    {
      "name": "介绍",
      "dir": "intro",
      "file": true
    }, {
      "name": "CLI",
      "dir": "tools",
      "file": "cli.md"
    }, {
      "name": "GUI",
      "dir": "tools",
      "file": "gui.md"
    }
  ]
}
```

将上述文件放在同一站点目录下，用静态 HTTP 服务器提供该目录，然后通过浏览器访问 `index.html`；不要直接用 `file://` 打开，因为浏览器可能阻止读取配置或文章。配置中的相对路径以配置文件的位置为基准，而不一定是 HTML 页面所在目录。

### 目录呈现

- 介绍
- CLI
- GUI

> 2025

- 博客 C
- 博客 B

> 2024

- 博客 A

### 页面路由映射

文件名会影响最终的页面路由，以上示例最终会被映射为如下。

假设配置文件位于站点根目录：

| 文章 | URL 参数 | 指向文件路径 |
| -------- | ------------------ | -------------------- |
| 博客 A | `?2024/blog-a` | `/2024/blog-a/README.md` |
| 博客 B | `?2025/blog-b` | `/2025/blog-b/README.md` |
| 博客 C | `?2025/blog-c/article` | `/2025/blog-c/article.md` |
| 介绍 | `?intro` | `/intro/README.md` |
| CLI | `?tools/cli` | `/tools/cli.md` |
| GUI | `?tools/gui` | `/tools/gui.md` |

对于 `README.md`，示例使用 `file: true`，路由省略文件名；若写成 `file: "README.md"`，文件地址相同，但路由会包含 `/README`。

### 添加博客

> 本节内容以最佳范式为例，实际方式可能因使用者配置或策略而不同。

1. 以当前日期（博客发布日期）的年份（4位数字）为名，创建文件夹；如果该文件夹已存在，则无需额外创建，直接复用即可。
2. 在该年份文件夹内，创建子文件夹，子文件夹的名称即新增博客文章的名称或相同含义的短语，该文件名将会作为 URL 参数的一部分，因此建议只能使用英文字母、数字、短横线构成。
3. 在该子文件夹内，创建 README.md 文件，该文件即该篇博客文章的内容正文。
4. 在配置文件（可能是 `config.json`）中，检查其 JSON 对象的的 `blog` 字段。
   - 如果是数组，则在末尾处新增一个 JSON 对象；
   - 如果是对象，则其 `list` 字段应为一个数组，在其结尾处新增一个 JSON 对象；但请注意，此时如果 `blog` 中有 `reverse` 字段，且值为 `true`，则应在该 `list` 是字段值数组的顶部插入一个 JSON 对象。
5. 在新插入的对象中，添加至少如下字段。这个对象即对应的是这篇博客文章。
   - `name` 博客文章名。
   - `date` 博客文章的发布日期，以 `YYYYMMDD` 的格式。
   - `dir` 在步骤 2 所定的子文件夹名。
   - `file` 为 `true`（意为有文件且使用默认的 `README.md`）。
   - 对于多作者博客站点，还可增加可选的 `author` 字段，是个数组，内容为作者名。

### 添加知识库页面

> 本节内容以最佳范式为例，实际方式可能因使用者配置或策略而不同。

1. 创建一个文件夹，其名称将成为 URL 参数的一部分，建议使用英文字母、数字和短横线。
2. 在该文件夹内创建 `README.md`，作为知识库文章的正文。
3. 在配置文件（可能是 `config.json`）的 `docs` 数组中插入一个新 JSON 对象。目录按 `docs` 中的顺序展示。
4. 在新插入的对象中，添加至少如下字段。
   - `name` 知识库文章名。
   - `date` 可选的发布日期，以 `YYYYMMDD` 的格式。
   - `dir` 在步骤 1 所定的文件夹名。
   - `file` 为 `true`（意为有文件且使用默认的 `README.md`）。
5. 如果该知识库文章里有子节点，则可以在上述新对象中增加 `children` 字段，值为数组，其结构同步骤 4，但映射为子节点文章。子节点文章的目录结构依旧是以根目录为基础的，如果需要放置于父节点的子文件夹，则子节点的 `dir` 字段应当体现出该文件夹相对路径关系，即通过斜线 `/` 连接两个文件夹名。

## 配置文件说明

配置文件采用 JSON 格式，其描述了该博客或知识库的基本信息，以及罗列了所有文档。

### 概述

为 `IArticleCollection` 类型。

以下可作为实际案例的参考，

| 类型 | 案例 | 配置文件地址 |
| ------ | ------------ | ---------------------- |
| 博客 | [Kingcean 前端博客](https://kingcean.org/blog/) | `https://kingcean.org/blog/config.json` |
| 知识库 | [DataSense 库介绍](https://datasense.js.org/articles) | `https://datasense.js.org/articles/config.json` |

配置文件的 JSON 各属性如下。

可在配置文件中添加 `"$schema": "https://cdn.jsdelivr.net/npm/hje/dist/mdblogs.schema.json"`，让支持 JSON Schema 的编辑器提供提示；建议将 URL 中的 `hje` 固定为实际使用的版本。完整定义参见 [JSON Schema](../../dist/mdblogs.schema.json) 和 [类型声明](../../dist/mdblogs.d.ts)。Schema、类型声明和实际运行行为存在少量差异，下文在相关字段处说明。

- `name` _字符串_ 🌐：站点名称。
- `description` _字符串_ 🌐：站点描述。
- `blog` _对象数组 或 对象_：博客配置信息。如果是对象数组，那么数组里面的内容即为该博客中各文档的文档信息（`IArticleInfo`）；如果是对象，那么为博客的详细配置信息，其主要结构如下。
  - `list` _对象数组 *_：博客文档列表。数组中的各项为文档信息（`IArticleInfo`），按发布时间顺序升序（从早到近）排列。
  - `dir` _字符串_：所有博客文档所在根目录相对于配置文件的路径；文章的日期目录和 `dir` 将相对于该目录解析。
  - `reverse` _布尔值_：指示字段 `list` 是否为反转，即其实际内容为按时间顺序降序（从近到早）排列。默认为 `false`。
  - `count` _整数_：博客数量配置，可通过 `blogsInfo()` 获取；当前默认渲染不会据此限制列表。
  - `further` _字符串数组_：其它博客分页数据的相对路径。
  - `year` _字符串_：博客路径的日期分组方式；默认按年，`"month"` 或 `"m"` 按年和月分组。修改时须同步调整实际文件路径。
- `docs` _对象数组_：知识库文档列表。支持通过数组元素内 `children` 字段形成树形结构，但建议层级不要超过3层。数组中的各项为文档信息（`IArticleInfo`）；数组中也可包含分组标签。
- `hiddenArticles` _对象数组_：隐藏文档列表，默认不会显示在目录中。数组中的各项为文档信息（`IArticleInfo`）。
- `redir` _对象_：别名路由，其中 key 为预期的路径路由，value 为跳转到的路径路由。
- `links` _对象数组_：显示在文章列表下方的额外链接，每项包含 `name`、`url`，可选 `newWindow`。
- `gallery` _对象数组_：图片集配置，具体字段参见 Schema 和 `IImageGalleryInfo` 类型声明。
- `options` _对象_：其它配置信息。
  - `disableName` _布尔值_：首页不显示站点名称和描述。
  - `disableMenu` _布尔值_：指示是否禁用文章内目录。
  - `disableAuthors` _布尔值_：指示是否不显示贡献者信息及发布日期。
  - `disableSearch` _布尔值_：禁用搜索。
  - `home` _字符串_ 🌐：首页 Markdown 文件的相对地址，配置在 `options` 内，而非根对象。
  - `linksTitle`、`galleryTitle`、`galleryTips` 等：界面文字，完整字段参见类型声明。
- `$defs` _对象_：引用资源。
  - `keywords` _对象数组_：关键词的本地化翻译列表。其数组元素均为对象，这些对象可以包含以下字段。
    - `value` _字符串 \*_：关键词的标识符或 ID。
    - `name` _字符串_ 🌐：关键词的显示名称。
  - `roles` _对象数组_：角色名称的本地化翻译列表。其数组元素均为对象，这些对象可以包含以下字段。
    - `value` _字符串 \*_：角色的标识符或 ID。
    - `name` _字符串_ 🌐：角色的显示名称。
  - `contributors` _对象数组_：所有的文章贡献者（如作者）列表。其数组元素均为对象，这些对象可以包含以下字段。
    - `name` _字符串 \*_：贡献者的姓名或显示名称。
    - `email` _字符串_：贡献者的电子邮箱地址。
    - `url` _字符串_：贡献者的个人首页。
    - `avatar` _字符串_：贡献者的头像地址。
  - 其它预计被引用的信息。

注：

- 字段名后类型旁带有 \* 星号的表示使用该功能时需要提供；具体必填约束可能因 Schema、类型声明或运行时而异。例如，文章的 `file` 在类型声明和 Schema 中可省略，但省略后无法取得文章路径，不能作为普通文章加载。
- 字段名后带有 🌐 的表示支持语言扩展：同层级可添加 `name#zh`、`name#fr` 等字段。默认根据浏览器语言查找，优先使用完整语言标识（如 `zh-CN`），再尝试语言部分（如 `zh`），最后回退到原字段；也可通过相关 API 的 `mkt` 指定语言。
- 下同。

在一个站点内，允许博客和知识库同时存在，此时在文章列表菜单中，会优先显示知识库列表，再显示博客列表。

### 文档信息

博客、知识库、隐藏文档列表中，各项的文档信息，均为对象格式，为 `IArticleInfo` 类型，其属性如下。

- `id` _字符串_：唯一标识，需为 UUID 或 GUID。虽然是唯一标识，但通常可以不需要。
- `name` _字符串 \*_ 🌐：文章的显示名称。
- `disable` _布尔值_：指示是否下线该文章。当为 `true` 时，文章不被展现，也不会被指向。
- `subtitle` _字符串_ 🌐：副标题，会以较弱样式显示于标题旁。
- `intro` _字符串_ 🌐：简介。仅出现于首页目录的，各文章链接的 Tooltips 中，或根据定制在目录中呈现。
- `date` _字符串_：文章发布的日期，推荐使用 `YYYYMMDD` 格式，共8个字符。博客文章必须有可解析的日期，且当前实现只展示年份不早于 2000 年的博客；其它文章可选填。
- `thumb` _字符串 或 对象_：缩略图 URL，或按 `square`、`common`、`wide`、`tall` 指定不同比例的 URL。
- `dir` _字符串_ 🌐：Markdown 文档所在目录路径，相对于本配置文件的相对 URL 地址，路径前后无需斜线或反斜线。
  - 对于默认按年分组的博客，Markdown 文件需放置于以发布日期年份命名的文件夹中，但本字段无需包含年份。例如，前面示例中 `/2025/blog-c/article.md` 的 `dir` 为 `blog-c`，`date` 的年份为 `2025`。如果设置了 `blog.year`，则需按该分组方式调整路径。
  - 对于知识库和隐藏文档列表，则该路径需要包含完整目录路径。例如，前面示例中 `/tools/cli.md` 需要配置为字符串 `tools`。
- `file` _字符串 或 布尔值 \*_ 🌐：Markdown 文件名（含扩展名）。当文件名为 `README.md` 时，此字段可设为布尔值 `true` 以简化书写；当仅访问路径而无文件名时亦能获取到该 Markdown 格式内容时，可设为布尔值 `false`。例如，前面示例中 `/tools/cli.md` 需要配置为字符串 `cli.md`，而 `/2025/blog-b/README.md` 则可配置为字符串 `README.md` 或布尔值 `true`。
- `keywords` _数组_：关键词列表，元素可以是字符串或包含 `value`、`name` 的对象。字符串可引用 `$defs.keywords` 中对应的 `value`。
- `author`
  - _字符串_：当只有一个作者时，可以为字符串，此时内容即为作者的姓名或显示名，如果配置文件 `$defs.contributors` 字段中包含了该作者，则会自动关联。
  - _数组_：各项可以是作者的姓名或包含 `name` 等信息的贡献者对象；姓名可与 `$defs.contributors` 中的条目关联。
  - _对象_：可以按角色分别指定对应的贡献者列表。其中 key 为角色名，如果配置文件 `$defs.roles` 字段下，各数组中其中一项的 `value` 值与之相等，则会自动关联；如果配置文件 `$defs.contributors` 字段中包含了该作者，则会自动关联。
- `location` _字符串 或 对象_：文章发布时所在城市。仅当需要显示表达此信息时，才需要填写。
- `related` _对象列表_：相关参考资料的链接列表。数组中的各项为对象，具体字段如下；数组中也可包含分组标签。
  - `name` _字符串 \*_ 🌐：链接的显示标题。
  - `url` _字符串 \*_ 🌐：链接 URL。
  - `subtitle` _字符串_ 🌐：链接的子标题，会以较弱的样式呈现于显示标题旁。
  - `data` _对象_：额外的数据，用于编程时访问。
- `end` _布尔值 或 字符串 或 对象_：截断标识。如果 Markdown 中包含的内容，仅需呈现其前部或中间部内容，可用此标识进行控制。
- `notes` _字符串数组_ 🌐：文章呈现的结尾处，支持配置一些小字进行声明，本字段中数组每一项将作为一行进行呈现。
- `children` _对象数组_：子文章列表。数组中各项为文档信息（`IArticleInfo`）。
  - 对于博客，子内容不会在默认博客目录中呈现，可通过文章路由或相关参考链接访问。博客子文章的日期也影响其路径，应按需要填写。
  - 对于知识库，支持多层级，并以此构建树状文档结构，但不建议超过3层。
  - 对于隐藏文章列表，子内容同样不会在默认目录中呈现。
- `data` _对象_：用于编程控制时读取。
- `options` _对象_：其它控制能力。
  - `disableMenu` _布尔值_：指示是否禁用文章内目录。
  - `disableAuthors` _布尔值_：指示是否不显示贡献者信息及发布日期。
  - `banner` _字符串 或 对象_：题图。用于文章显示时，在标题的上部显示的额外图片。当为字符串时，内容即为图片的 URL；当为对象时，其字段如下。
    - `name` _字符串_：图片说明。
    - `url` _字符串 \*_：图片 URL。
    - `maxHeight` _整数_：图片呈现时的最大高度。
    - `cover` _布尔值_：图片是否横向拉伸，并在有 `maxHeight` 设置并实际高度超过时执行裁剪；否则，自适应等比缩放。
  - `kind` _字符串数组 或 字符串_：用于编程筛选时用的关键词。Schema 将其限定为数组，建议使用数组。
  - `gallery` _字符串 或 字符串数组_：关联的图片集 ID。

### 文章截断标识

对于文档信息（`IArticleInfo`）中的 `end` 字段，可以用于控制在 Markdown 内容输出时，是否进行特定的截断处理。这种场景通常出现于，Markdown 文件本身包含了完整信息，然而这些信息在渲染时，有些其实不想输出。

- `end` 不存在或为 `false` 时不截断；为 `true` 时，在最后一个匹配的 `<!-- End -->` 标记处截去标记及后续内容。标记前需要有换行，并且不能紧挨文件开头。
- `end` 为对象时，可以设置 `start: true`，在第一个匹配的 `<!-- Start -->` 标记之后开始输出；该标记后需要换行，标记前也需要有内容。`end: true` 与上述结束标记相同。
- 对象中的 `urls` 可设为 `{ "old": "旧地址", "by": "新地址" }` 数组。每项只替换 Markdown 中第一个精确匹配的 `(旧地址)`，区分大小写。

类型声明和 Schema 也允许自定义字符串标记，但当前实现不能正确匹配这些字符串；使用本版本时请优先使用上述布尔值标记，并在升级后核对实际行为。

例如，当 `end` 设置为 `true` 时，有以下 Markdown 文档。

```markdown
简介：这是一篇关于26个英文字母的文章。
<!-- Start -->

ABCDEFG
HIJKLMN
OPQ RST
UVW XYZ

<!-- End -->
【注】以上字母均是大写。
```

此时会去除结束标记及其后的内容，于是只展现以下部分。

```markdown
简介：这是一篇关于26个英文字母的文章。
<!-- Start -->

ABCDEFG
HIJKLMN
OPQ RST
UVW XYZ

```

如果设置 `end` 为以下结构体。

```json
{
  "start": true,
  "end": true
}
```

那么得到的结果如下。

```markdown

ABCDEFG
HIJKLMN
OPQ RST
UVW XYZ

```

### 分组标签

配置文件中的 `docs` 字段（知识库列表），及各文档信息（`IArticleInfo`）中的 `related` 字段（相关参考链接），除了对应类型对象外，还可以包含分组标签，用于将这些信息进行分组。其结构如下。

- `name` _字符串_ 🌐：标签显示名。
- `disable` _固定字符串_：固定为字符串 `label` 或字符串 `header`。

另请注意，

- 文档信息（`IArticleInfo`）的子文档（即 `children` 字段）不支持插入此类型；
- 分组标签也可以不以对象形式存在，而是以字符串形式，此时该字符串即成为标签显示名，但不支持多语言情形；
- 当有多个连续分组标签时，仅最后一个会被显示，前面的会被过滤；如果数组最后一项为分组标签，即其后没有其它内容，也会被过滤。

## 程序控制

可以通过 JavaScript 或 TypeScript 渲染站点、读取文章信息或单独生成目录。以下示例使用浏览器中的 `DeepX.MdBlogs` 命名空间。

### 获取完整结构体

函数 `fetchArticles` 可用于获取完整结构体，返回的是 `Promise`，里面是 `Articles` 类型对象，其内可继续通过相关属性或方法来获取具体信息。

```javascript
DeepX.MdBlogs.fetchArticles("./config.json").then(articles => {
  console.log(articles.blog(), articles.docs());
}).catch(error => console.error("加载配置失败", error));
```

`fetchArticles` 的可选第二个参数用于自定义文章内容的获取；`hooks.fetchList` 可自定义配置文件的请求。

### 直接渲染

可以通过 Hyper-JSON Engine 控件 `ArticlesPart` 来执行渲染，其描述结构中的 `data` 字段为 `IArticlesPartData` 类型，通过其中 `articles` 字段接受配置文件的 URL 地址或 `Articles` 对象。

或者，函数 `render` 用于在指定 DOM 上渲染该博客或知识库前端组件，并托管页面路由。

### 仅渲染目录

函数 `generateMenu` 或 `generateMenuPromise` 可以用于仅渲染目录，并通过传参可进一步进行过滤和控制具体渲染。

```javascript
DeepX.MdBlogs.generateMenuPromise("./config.json", "docs", { deep: true })
  .then(model => {
    if (model) Hje.render("content", model);
  })
  .catch(error => console.error("生成目录失败", error));
```

`generateMenuPromise` 返回的是 Hje 描述模型，而不是 DOM；`"blog"` 或 `"blogs"` 可选择博客目录，也可传入函数自行筛选。

## 常见问题

- **文章没有出现在目录中**：检查 `name`、`file` 和 `disable`；博客还需要有效的 `date`。检查文件实际路径是否与配置及日期分组一致。
- **配置或文章加载失败**：通过 HTTP/HTTPS 访问，检查浏览器网络面板中的请求路径、状态码和 CORS 配置；相对路径以配置文件的位置为基准。
- **显示 Markdown 原文**：检查 marked 是否在渲染前加载，或是否正确设置了 `hooks.renderMd`。
