# Haku

Haku 是一个内容优先的 Hugo 主题。

## 本地预览

STFW.

## 在 Hugo 站点中使用

把仓库放到你的站点 `themes/Haku` 下，然后在站点配置中启用：

```toml
theme = "Haku"
```

建议至少合并这些配置：

```toml
enableRobotsTXT = true
disablePathToLower = true

[taxonomies]
tag = "tags"

[pagination]
pagerSize = 7
path = "page"

[outputs]
home = ["HTML", "RSS"]

[outputFormats.RSS]
baseName = "rss"

[params]
subtitle = "站点副标题"
description = "站点描述"
mainSections = ["posts"]

[params.seo]
defaultImage = "/images/og-default.png"
logo = "/favicon.png"
favicon = "/favicon.png"
twitterSite = "@example"

[params.posts]
excerptLength = 60

[params.author]
name = "作者名"

[params.copyright]
enabled = true
license = "cc-by-nc-sa-4.0"

[markup]
  [markup.tableOfContents]
  startLevel = 2
  endLevel = 4
  ordered = false
  [markup.goldmark]
    [markup.goldmark.extensions]
      [markup.goldmark.extensions.passthrough]
        enable = true
        [markup.goldmark.extensions.passthrough.delimiters]
          block = [['\[', '\]'], ['$$', '$$']]
          inline = [['\(', '\)']]
    [markup.goldmark.parser]
    wrapStandAloneImageWithinParagraph = false
      [markup.goldmark.parser.attribute]
      block = true
      title = true
    [markup.goldmark.renderer]
    unsafe = true
  [markup.highlight]
  codeFences = true
  guessSyntax = true
  lineNos = false
  noClasses = true

[frontmatter]
date = ["date", "publishDate", "publishdate", "pubDate", "pubdate"]
lastmod = ["lastmod", "modified", "updated"]
```

### SEO

主题默认会输出：

- canonical URL
- Open Graph / Twitter Card 元数据
- `BlogPosting` / `CollectionPage` / `WebSite` JSON-LD
- `robots` meta
- 自定义 `robots.txt` 模板
- RSS 浏览器视图和 RSS `<image>` 共用站点 favicon

推荐至少配置：

```toml
[params.seo]
defaultImage = "/images/og-default.png"
logo = "/favicon.png"
favicon = "/favicon.png"
```

文章页分享图按下面顺序解析：

- `seo.images[0]`
- `images[0]`
- `cover`
- `featuredImage`
- `featured`
- page bundle 中命名匹配 `cover*` / `featured*` / `og*` 的资源
- `params.seo.defaultImage`
- 站点 favicon

页面级 SEO 覆盖支持这些 front matter：

```toml
description = "文章摘要"
images = ["/images/post-cover.png"]

[seo]
title = "自定义 SEO 标题"
description = "覆盖默认描述"
canonical = "https://example.org/custom-url/"
noindex = true
images = ["/images/post-og.png"]
```

默认情况下，首页、文章页、section、taxonomy / term 和友链页都会保持可索引；只有显式设置 `seo.noindex = true` 时才会输出 `noindex,nofollow`。

## 可选功能

### 评论

```toml
[params.comments]
providers = ["sodesu", "giscus", "linuxdo"]

[params.comments.giscus]
repo = "user/repo"
repoId = "R_xxxx"
category = "Announcements"
categoryId = "DIC_xxxx"
# 可选：mapping / strict / reactionsEnabled / inputPosition / theme / lang

[params.comments.sodesu]
serverUrl = "https://sodesu.example.com"
# 可选：turnstileKey / lang / emoji / requiredMeta / login / pageSize / commentSorting / copyright

[params.comments.linuxdo]
discourseUrl = "https://linux.do/"
username = "your-linuxdo-username"
# 可选：fullApp / embedHeight / topicId / className
```

目前支持三个提供者：

- `giscus` 需要 `[params.comments.giscus]` 以及 `repo` / `repoId` / `category` / `categoryId`
- `sodesu` 需要 `[params.comments.sodesu]` 以及 `serverUrl`
- `linuxdo` 需要 `[params.comments.linuxdo]`

### 友情链接

创建 `content/friends/_index.md` 启用友情链接页面。

友链数据放在：

```text
data/friends.toml
```

### 关于我

创建 `content/about.md` 或 `content/about/index.md` 启用“关于我”页面。

### 页脚

```toml
[params.footer]
text = "自定义页脚文本"
link = "https://example.org"
```

### 搜索

通过 Google。

## 内容组件

### Ruby 注音

主题内置了 `ruby` shortcode，用来在正文里输出标准 HTML Ruby 注音结构。

推荐把被注音的文字写成 shortcode 内文：

```go-html-template
{{< ruby rt="hàn" >}}汉{{< /ruby >}}
```

也可以用参数或位置参数：

```go-html-template
{{< ruby base="漢字" rt="かんじ" />}}
{{< ruby "漢字" "かんじ" />}}
```

可用参数：

- `base` 被注音的文字
- `rt` 注音文本

### MediaWiki 风格图片框

主题内置了 `mwfigure` shortcode，用来做“浮动图文环绕 + 轻微破边”的图片框。

基础用法：

```go-html-template
{{< mwfigure
  src="/images/example.jpg"
  side="right"
  width="300px"
  title="示意图"
  caption="这段说明文字会跟图片一起进入浮动框。"
/>}}
```

也可以把说明写成 shortcode 内文，这样可以直接用 Markdown：

```go-html-template
{{< mwfigure src="/images/example.jpg" side="left" width="18rem" title="示意图" >}}
说明里可以包含 **强调**、[链接](https://example.org) 或更长的补充文字。
{{< /mwfigure >}}
```

可用参数：

- `src`：图片地址，也支持当前 page bundle 里的资源名
- `side`：`left` 或 `right`，默认 `right`
- `width`：浮动框宽度，默认 `18rem`
- `bleed`：向正文外侧突破的最大距离，默认 `4rem`
- `title`：图片框标题
- `caption`：说明文字
- `alt`：图片替代文本
- `link`：给图片包一层链接
- `class`：附加自定义类名

它在移动端会自动取消浮动。
