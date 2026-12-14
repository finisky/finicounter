[[English](https://github.com/finisky/finicounter/blob/master/README.en.md)]

# <img src="https://finicounter.eu.org/logo.png" title="FiniCounter" width="64" align="center"> FiniCounter

[![views](https://finicounter.eu.org/badge?host=finicounter.eu.org)](https://finicounter.eu.org)

[Demo网站](https://finicounter.eu.org/)

[Finisky Garden](https://finisky.github.io/finicounter/)

![FiniCounter Demo](https://raw.githubusercontent.com/finisky/finicounter/master/finicounterdemo.png)

## 简介

FiniCounter是一个极简网站访客计数器，适用于各种静态网站的全站访客数统计 (如 Hexo/Hugo/Jekyll 等生成的静态站)。每当有用户访问了该网站的任意页面，网站访问量加1 (**非UV，同一用户刷新页面两次会计数2**)。进行统计的key为该网站的域名，如 `example.com`，而非 `example.com/path`。

FiniCounter:

* **完全免费**
* **无需注册**


## 如何使用
### 基本用法

1. 添加一行javascript到网页：

```javascript
<script async src="//finicounter.eu.org/finicounter.js"></script>
```

2. 添加任意容器来显示访客数，id 必须为 `finicount_views` :

```html
<span id="finicount_views"></span>
```

搞定！访客数已经可以在你的网站中显示了，就像这样：`12,345,678` 。

**注意**: 上面的javascript需要在网站的**每个页面**都添加 (无需都显示)，否则计数器可能会丢失这些未添加页面的访问计数。

如有必要，也可直接使用这里的计数API `https://finicounter.eu.org/counter?host=xxx.com`，自行定制对应的javascript进行计数展示。

API限制：

* `host` 参数必须为合法域名且字符串长度不超过 50，不支持 IP 地址或 `localhost`
* `/counter` 接口需携带匹配的 `Referer` 请求头

### 动态 SVG 徽章（支持 GitHub README / Notion / Markdown）

在不支持执行 `<script>` 的场景（如 GitHub README、个人主页、Notion 或任意 Markdown 页面），可以直接通过图片嵌入实时动态 SVG 徽章：

Markdown：

```markdown
[![views](https://finicounter.eu.org/badge?host=your.domain)](https://finicounter.eu.org)
```

HTML：

```html
<img src="https://finicounter.eu.org/badge?host=your.domain&style=modern&color=blue" alt="views">
```

可选参数：

| 参数 | 说明 | 可选值 / 默认值 |
|------|------|------|
| `host` | 统计的网站域名（必填，合法域名，≤ 50 字符） | 如 `example.com` |
| `style` | 徽章外观样式 | `modern`（默认，暗黑渐变）/ `pill`（胶囊）/ `flat`（经典 Shields 对齐） |
| `color` | 右侧数值区主题色 | `blue`（默认）/ `cyan` / `purple` / `green` / `amber` / `rose` / `dark` 或任意 6 位十六进制色值（如 `ff6b6b`） |
| `label` | 左侧自定义文案（支持中英文，≤ 24 字符） | 默认 `views` |
| `icon` | 是否显示左侧小眼睛图标 | `1`（默认显示）/ `0`（隐藏） |

示例：

```markdown
![访问量](https://finicounter.eu.org/badge?host=your.domain&label=访问量&style=pill&color=purple)
```

### 注意事项

* 服务带有监控，如有异常流量或滥用，可能会被封禁。
* 如果某网站计数三个月没有修改，则计数可能被自动清除。

### Hexo NexT集成

如果使用NexT主题，可采用 [Injects](https://theme-next.js.org/docs/advanced-settings/injects) 的方法进行集成，将网站访问数显示在页脚：

![FiniCounter Hexo NexT Demo](https://cdn.jsdelivr.net/gh/finisky/finiskyimages/nextpageviewfooter.png)

在Hexo根目录的 `scripts/` 中添加新文件 `totalpageview.js` 即可:

```javascript
hexo.extend.filter.register('theme_inject', function(injects) {
  injects.footer.raw('totalpageview', '<div><span><a href="https://finicounter.eu.org/" target="_blank">Total Pageview:</a></span><span id="finicount_views" style="display:inline;padding-left:5px;"></span></div><script async src="//finicounter.eu.org/finicounter.js"></script>', {}, {cache: false});
});
```

如果受欢迎，可以开发一个Hexo NexT Plugin进一步简化集成操作 :-) 。


## 已知问题

* 重置计数器：如希望删除、初始化或重置计数器，可在这里提 Issue 或发邮件 (邮件在 [这里](https://finisky.github.io/links/))。
