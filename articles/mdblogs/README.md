# MdBlogs

A front-end application for blogs and knowledge bases built from Markdown files, especially suited to fully static deployments.

## How it works

MdBlogs uses Hyper-JSON Engine as its rendering engine. It indexes and routes to Markdown files, which provide the main content of each page.

### Static file index

The system reads configuration and Markdown files over HTTP or HTTPS. It does not scan directories automatically and does not require a backend database. Configuration and the article index can be stored in a single static JSON file.

In addition to Markdown documents, you therefore need a JSON configuration file, usually placed in the root directory of the blog or knowledge base. MdBlogs relies on this file to manage blog posts, knowledge-base articles, and other site settings. It records article metadata and file paths, defines the knowledge-base hierarchy, and configures settings such as the site name and route aliases.

The examples in this guide name this file `config.json` and pass its URL to MdBlogs when rendering the site. You can use a different filename or location as long as the URL matches. Cross-origin requests require the target server to allow CORS.

### Rendering and routing

When visitors open the HTML page in a browser, the home page displays the knowledge-base and blog menus. Clicking an item adds `?` followed by its route to the page URL and displays the selected document in the main content area.

## Installation

MdBlogs is currently distributed with Hyper-JSON Engine (Hje) and does not have a separate NPM package. The quick-start examples below load scripts directly in the browser.

### NPM

```bash
npm i hje
```

After installation, browser scripts and the Schema file are available in `node_modules/hje/dist/` and can be served by a static server. `mdblogs.bundle.js` includes both Hje and MdBlogs; `mdblogs.js` contains only MdBlogs and requires Hje to be loaded first.

The current version of `hje/modules/mdblogs` depends on a global `Hje`. Importing Hje as a regular module may not satisfy this dependency. When using CommonJS or a bundler, make sure the runtime provides a global `Hje` first. The browser example below does not require a bundler.

### Loading JavaScript files directly

Create `index.html` in the same directory as `config.json`:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Example site</title>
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

The example's Hje jsDelivr URLs omit a version number and therefore resolve to the latest published version; the marked URL already specifies a version. For production, specify an exact Hje version using `hje@<version>/dist/mdblogs.bundle.js`, and pin the stylesheet to the same version. This avoids unexpected changes when new versions are published. Ensure that the selected version includes these files.

Alternatively, load `hje/dist/index.js` and `hje/dist/mdblogs.js` separately, in that order, and pin both to the same version.

### Dependencies

- MdBlogs depends on Hje. Loading Hje separately is unnecessary when using `mdblogs.bundle.js`.
- By default, Markdown is rendered using the global `marked.parse`. If marked is unavailable, the raw Markdown is displayed. You can also supply your own renderer with `DeepX.MdBlogs.hooks.renderMd = (element, md) => { /* Render into element */ }`.
- If Markdown content is untrusted, sanitize the generated HTML before inserting it into the DOM. marked itself does not sanitize its HTML output.

## Quick start

To set up a site, organize Markdown files and their images in the expected directory structure and register them in the configuration.

Suppose the site contains both a blog and a knowledge base: three blog posts, one from 2024 and two from 2025, and three knowledge-base articles.

### Directory structure

Place articles in directories. We recommend creating a directory for each article and keeping its images in that directory or its subdirectories.

Blog posts also need an outer directory named after their publication year. This example therefore needs directories named `2024` and `2025`. Knowledge-base articles have no such requirement. The following structure implements the example:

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
- config.json (configuration file)
- index.html (page entry point)
```

The example demonstrates several supported layouts:

- Blog posts A and B each have their own directory under the corresponding year directory. Their main files are named `README.md`, a conventional filename for a directory's Markdown introduction.
- Blog post C uses the custom filename `article.md`.
- The knowledge-base article "Introduction" has its own `intro` directory and uses `README.md`.
- The other two knowledge-base articles share the `tools` directory and use separate filenames, `cli.md` and `gui.md`.

### Filling in the configuration

Add the following content to `config.json` to register these articles and provide their metadata:

- Blog posts go in the `blog` array. Each object specifies `name` for the title, `dir` for the directory name without the year, `file` for the filename (use the boolean `true` for `README.md`), and `date` for the publication date in `YYYYMMDD` format. Optional fields include `author`, `keywords`, and `intro`. List posts from oldest to newest; they are reversed for display.
- Knowledge-base articles go in `docs`. Their structure is similar, but `date` is optional and `dir` must contain the full relative directory path. For a tree structure, add a `children` array of child article objects to a parent article.

```json
{
  "name": "Example site",
  "blog": [
    {
      "name": "Blog A",
      "date": "20241020",
      "dir": "blog-a",
      "file": true
    }, {
      "name": "Blog B",
      "date": "20250201",
      "dir": "blog-b",
      "file": true
    }, {
      "name": "Blog C",
      "date": "20250201",
      "dir": "blog-c",
      "file": "article.md"
    }
  ],
  "docs": [
    {
      "name": "Introduction",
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

Place these files in one site directory, serve it with a static HTTP server, and open `index.html` in a browser. Do not open it directly with `file://`, because the browser may block requests for the configuration or articles. Relative paths in the configuration are resolved from the configuration file's location, not necessarily the HTML page's directory.

### Displayed menu

- Introduction
- CLI
- GUI

> 2025

- Blog C
- Blog B

> 2024

- Blog A

### Page route mapping

Filenames affect the resulting page routes. Assuming the configuration file is at the site root, the example produces these mappings:

| Article | URL query | Target file path |
| -------- | ------------------ | -------------------- |
| Blog A | `?2024/blog-a` | `/2024/blog-a/README.md` |
| Blog B | `?2025/blog-b` | `/2025/blog-b/README.md` |
| Blog C | `?2025/blog-c/article` | `/2025/blog-c/article.md` |
| Introduction | `?intro` | `/intro/README.md` |
| CLI | `?tools/cli` | `/tools/cli.md` |
| GUI | `?tools/gui` | `/tools/gui.md` |

For `README.md`, the example uses `file: true`, so the route omits the filename. Using `file: "README.md"` points to the same file, but includes `/README` in the route.

### Adding a blog post

> This section follows the recommended layout. Your configuration or conventions may differ.

1. Create a directory named after the publication year (four digits). Reuse it if it already exists.
2. Inside the year directory, create a subdirectory named after the post or a short phrase describing it. Its name becomes part of the URL query, so we recommend using only English letters, digits, and hyphens.
3. Create `README.md` in that subdirectory for the post's content.
4. Check the `blog` field in the configuration file, such as `config.json`.
   - If it is an array, append a new JSON object.
   - If it is an object, append a new object to its `list` array. However, if `blog.reverse` is `true`, insert the new object at the beginning of `list`.
5. Add at least the following fields to the new object representing the post:
   - `name`: The post's title.
   - `date`: Its publication date in `YYYYMMDD` format.
   - `dir`: The subdirectory name from step 2.
   - `file`: `true`, meaning that the content uses the default `README.md` filename.
   - For a multi-author blog, optionally add `author` as an array of author names.

### Adding a knowledge-base page

> This section follows the recommended layout. Your configuration or conventions may differ.

1. Create a directory whose name will become part of the URL query. We recommend using English letters, digits, and hyphens.
2. Create `README.md` in the directory for the article's content.
3. Insert a new JSON object into the configuration file's `docs` array. The menu follows the order of items in `docs`.
4. Add the following fields:
   - `name`: The article's title.
   - `date`: An optional publication date in `YYYYMMDD` format.
   - `dir`: The directory name from step 1.
   - `file`: `true`, meaning that the content uses the default `README.md` filename.
5. If the article has child pages, add a `children` array of objects with the same structure. Child directory paths are still relative to the root, not the parent article. To place a child in a subdirectory of its parent, include that full relative path in the child's `dir`, joining directory names with `/`.

## Configuration reference

The JSON configuration describes the blog or knowledge base and lists its documents.

### Overview

The configuration uses the `IArticleCollection` type.

The following sites provide real-world examples:

| Type | Example | Configuration URL |
| ------ | ------------ | ---------------------- |
| Blog | [Kingcean front-end blog](https://kingcean.org/blog/) | `https://kingcean.org/blog/config.json` |
| Knowledge base | [DataSense library documentation](https://datasense.js.org/articles) | `https://datasense.js.org/articles/config.json` |

The configuration properties are described below.

Add `"$schema": "https://cdn.jsdelivr.net/npm/hje/dist/mdblogs.schema.json"` to enable suggestions in editors that support JSON Schema. Pin `hje` in the URL to the version you use. See the [JSON Schema](../../dist/mdblogs.schema.json) and [type declarations](../../dist/mdblogs.d.ts) for the complete definitions. There are a few differences between the Schema, type declarations, and runtime behavior; these are noted below.

- `name` _string_: The site name. Supports localization.
- `description` _string_: The site description. Supports localization.
- `blog` _array of objects or object_: Blog configuration. An array contains article information (`IArticleInfo`). An object provides detailed blog configuration with these fields:
  - `list` _array of objects \*_: Blog posts (`IArticleInfo`), ordered by publication date from oldest to newest.
  - `dir` _string_: The blog root directory relative to the configuration file. Each post's date directory and `dir` are resolved from this root.
  - `reverse` _boolean_: Indicates that `list` is already ordered from newest to oldest. Defaults to `false`.
  - `count` _integer_: A blog count setting available through `blogsInfo()`. The current default renderer does not use it to limit the list.
  - `further` _array of strings_: Relative paths to additional pages of blog data.
  - `year` _string_: Date grouping for blog paths. The default is by year; `"month"` or `"m"` groups by year and month. Update the actual file paths when changing this setting.
- `docs` _array of objects_: Knowledge-base articles. Items are article information (`IArticleInfo`) and can form a tree using `children`. We recommend no more than three levels. The array can also contain grouping labels.
- `hiddenArticles` _array of objects_: Articles (`IArticleInfo`) that are not shown in the default menu.
- `redir` _object_: Route aliases. Each key is an alias route and its value is the target route.
- `links` _array of objects_: Additional links displayed below the article list. Each item contains `name`, `url`, and optionally `newWindow`.
- `gallery` _array of objects_: Image gallery configuration. See the Schema and the `IImageGalleryInfo` type declaration for details.
- `options` _object_: Additional configuration.
  - `disableName` _boolean_: Hides the site name and description on the home page.
  - `disableMenu` _boolean_: Disables the table of contents within articles.
  - `disableAuthors` _boolean_: Hides contributor information and publication dates.
  - `disableSearch` _boolean_: Disables search.
  - `home` _string_: The relative URL of the home page's Markdown file. Supports localization. Place this field inside `options`, not at the configuration root.
  - `linksTitle`, `galleryTitle`, `galleryTips`, and similar fields: Interface text. See the type declarations for the complete list.
- `$defs` _object_: Shared reference resources.
  - `keywords` _array of objects_: Localized keyword definitions. Each object can contain:
    - `value` _string \*_: The keyword identifier or ID.
    - `name` _string_: The keyword's display name. Supports localization.
  - `roles` _array of objects_: Localized role definitions. Each object can contain:
    - `value` _string \*_: The role identifier or ID.
    - `name` _string_: The role's display name. Supports localization.
  - `contributors` _array of objects_: Article contributors, such as authors. Each object can contain:
    - `name` _string \*_: The contributor's name or display name.
    - `email` _string_: The contributor's email address.
    - `url` _string_: The contributor's personal website.
    - `avatar` _string_: The contributor's avatar URL.
  - Other information intended for reference.

Notes:

- An asterisk (\*) beside a type indicates that the field is needed to use the corresponding feature. Required fields may differ between the Schema, type declarations, and runtime. For example, `file` is optional in the article type and Schema, but omitting it prevents the article path from being resolved, so the article cannot be loaded normally.
- Fields marked as supporting localization accept sibling properties such as `name#zh` and `name#fr`. By default, lookup follows the browser language: first the complete language tag (such as `zh-CN`), then its language component (such as `zh`), and finally the original field. Relevant APIs also accept `mkt` to specify a language.
- These conventions also apply below.

A site can contain both a blog and a knowledge base. The article menu displays the knowledge-base list first, followed by the blog list.

### Article information

Items in the blog, knowledge-base, and hidden-article lists are objects of type `IArticleInfo`, with the following properties:

- `id` _string_: A unique identifier, which should be a UUID or GUID. Usually unnecessary.
- `name` _string \*_: The article's display name. Supports localization.
- `disable` _boolean_: Disables the article. When `true`, the article is neither displayed nor available as a route target.
- `subtitle` _string_: A subtitle displayed less prominently beside the title. Supports localization.
- `intro` _string_: An introduction, shown in article-link tooltips on the home page or in a customized menu. Supports localization.
- `date` _string_: The publication date, preferably eight characters in `YYYYMMDD` format. Blog posts require a parseable date; the current implementation only displays posts from 2000 onward. Optional for other articles.
- `thumb` _string or object_: A thumbnail URL, or an object with `square`, `common`, `wide`, and `tall` URLs for different aspect ratios.
- `dir` _string_: The directory containing the Markdown file, expressed as a relative URL from the configuration file. Leading and trailing slashes or backslashes are unnecessary. Supports localization.
  - For blogs using the default yearly grouping, place Markdown files in a directory named after the publication year, but omit that year from this field. For `/2025/blog-c/article.md`, set `dir` to `blog-c` and use a `date` in 2025. If `blog.year` is configured, adjust paths to match its grouping.
  - For knowledge-base and hidden articles, include the complete directory path. For `/tools/cli.md`, set `dir` to `tools`.
- `file` _string or boolean \*_: The Markdown filename, including its extension. Supports localization. Use `true` for `README.md`; use `false` when requesting the directory URL without a filename returns Markdown content. For `/tools/cli.md`, use `cli.md`; for `/2025/blog-b/README.md`, use either `"README.md"` or `true`.
- `keywords` _array_: Keywords as strings or objects containing `value` and `name`. Strings can reference a corresponding `value` in `$defs.keywords`.
- `author`
  - _string_: For a single author, use their name or display name. It is associated with a matching entry in `$defs.contributors`, if present.
  - _array_: Items can be author names or contributor objects containing `name` and other information. Names can reference entries in `$defs.contributors`.
  - _object_: Contributor lists grouped by role. Keys are role names and can reference matching `value` entries in `$defs.roles`. Author names can also reference `$defs.contributors`.
- `location` _string or object_: The city where the article was published. Include it only when you want to display this information.
- `related` _list of objects_: Related reference links, with the fields below. The array can also contain grouping labels.
  - `name` _string \*_: The link's display title. Supports localization.
  - `url` _string \*_: The link URL. Supports localization.
  - `subtitle` _string_: A subtitle displayed less prominently beside the link title. Supports localization.
  - `data` _object_: Additional data for programmatic access.
- `end` _boolean, string, or object_: Content truncation settings for displaying only the beginning or a middle section of a Markdown file.
- `notes` _array of strings_: Notes displayed in small text at the end of the article, one line per item. Supports localization.
- `children` _array of objects_: Child articles (`IArticleInfo`).
  - Blog children are not shown in the default blog menu, but can be accessed through article routes or related links. Their dates also affect their paths, so set them as needed.
  - Knowledge-base children support multiple levels to form a tree. We recommend no more than three levels.
  - Children of hidden articles are also omitted from the default menu.
- `data` _object_: Data for programmatic access.
- `options` _object_: Additional controls.
  - `disableMenu` _boolean_: Disables the article's table of contents.
  - `disableAuthors` _boolean_: Hides contributor information and the publication date.
  - `banner` _string or object_: An image displayed above the article title. A string specifies the image URL; an object contains:
    - `name` _string_: The image description.
    - `url` _string \*_: The image URL.
    - `maxHeight` _integer_: The maximum displayed height.
    - `cover` _boolean_: Stretches the image horizontally and crops it if its height exceeds `maxHeight`; otherwise, it scales proportionally.
  - `kind` _array of strings or string_: Keywords for programmatic filtering. The Schema only accepts an array, so an array is recommended.
  - `gallery` _string or array of strings_: IDs of associated image galleries.

### Content truncation markers

The `end` field in `IArticleInfo` controls which part of a Markdown file is displayed. This is useful when the source file contains information you do not want to render.

- If `end` is absent or `false`, no truncation occurs. If it is `true`, the last matching `<!-- End -->` marker and everything after it are removed. The marker needs a preceding newline and must not be immediately at the start of the file.
- If `end` is an object, set `start: true` to begin output after the first matching `<!-- Start -->` marker. That marker must be followed by a newline and must have content before it. `end: true` uses the end marker described above.
- The object's `urls` field accepts an array of `{ "old": "old URL", "by": "new URL" }` objects. Each entry replaces only the first exact occurrence of `(old URL)` in the Markdown, with case-sensitive matching.

The type declarations and Schema also allow custom string markers, but the current implementation does not match them correctly. For this version, prefer the boolean markers above and verify behavior after upgrading.

For example, with `end` set to `true`, consider this Markdown document:

```markdown
Introduction: This article is about the 26 letters of the English alphabet.
<!-- Start -->

ABCDEFG
HIJKLMN
OPQ RST
UVW XYZ

<!-- End -->
Note: All letters above are uppercase.
```

The end marker and everything after it are removed, leaving:

```markdown
Introduction: This article is about the 26 letters of the English alphabet.
<!-- Start -->

ABCDEFG
HIJKLMN
OPQ RST
UVW XYZ

```

If `end` is set to the following object:

```json
{
  "start": true,
  "end": true
}
```

The result is:

```markdown

ABCDEFG
HIJKLMN
OPQ RST
UVW XYZ

```

### Grouping labels

The configuration's `docs` list and each article's `related` list can contain grouping labels alongside their usual objects. A label has this structure:

- `name` _string_: The label's display name. Supports localization.
- `disable` _fixed string_: Either `label` or `header`.

Note that:

- Labels are not supported in an article's `children` array.
- A label can also be a plain string, which becomes its display name but does not support localization.
- When consecutive labels appear, only the last one is displayed. A label at the end of the array, with no items after it, is also omitted.

## Programmatic usage

Use JavaScript or TypeScript to render the site, read article information, or generate a menu separately. The examples below use the browser's `DeepX.MdBlogs` namespace.

### Loading the article collection

`fetchArticles` returns a `Promise` that resolves to an `Articles` object. Use its properties and methods to retrieve more information.

```javascript
DeepX.MdBlogs.fetchArticles("./config.json").then(articles => {
  console.log(articles.blog(), articles.docs());
}).catch(error => console.error("Failed to load configuration", error));
```

The optional second argument to `fetchArticles` customizes article-content fetching. `hooks.fetchList` customizes configuration-file requests.

### Rendering the site

Use the Hyper-JSON Engine component `ArticlesPart` to render the site. Its description model's `data` field uses `IArticlesPartData`; the `articles` property accepts either a configuration URL or an `Articles` object.

Alternatively, `render` renders the blog or knowledge-base component into a specified DOM element and manages page routing.

### Rendering only the menu

Use `generateMenu` or `generateMenuPromise` to generate just a menu, with arguments for filtering and rendering options.

```javascript
DeepX.MdBlogs.generateMenuPromise("./config.json", "docs", { deep: true })
  .then(model => {
    if (model) Hje.render("content", model);
  })
  .catch(error => console.error("Failed to generate menu", error));
```

`generateMenuPromise` returns an Hje description model, not a DOM element. Use `"blog"` or `"blogs"` to select the blog menu, or pass a function for custom filtering.

## Troubleshooting

- **An article is missing from the menu**: Check `name`, `file`, and `disable`. Blog posts also need a valid `date`. Make sure the actual file path matches the configuration and date grouping.
- **The configuration or article fails to load**: Access the site over HTTP/HTTPS. Check request paths, status codes, and CORS settings in the browser's network panel. Relative paths are resolved from the configuration file's location.
- **Raw Markdown is displayed**: Check that marked is loaded before rendering, or that `hooks.renderMd` is configured correctly.
