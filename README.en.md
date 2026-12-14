[[中文版](https://github.com/finisky/finicounter#readme)]

# <img src="https://finicounter.eu.org/logo.png" title="FiniCounter" width="64" align="center"> FiniCounter

[![views](https://finicounter.eu.org/badge?host=finicounter.eu.org)](https://finicounter.eu.org/en)

[Demo](https://finicounter.eu.org/en)

[Finisky Garden](https://finisky.eu.org/finicounter/en)

![FiniCounter Demo](https://raw.githubusercontent.com/finisky/finicounter/master/finicounterdemo.en.png)

## Introduction

FiniCounter is an extremely simple website page views counter for static websites (Hexo/Hugo/Jekyll etc.). When a visitor comes to your website, the page view counter (**not unique visitor**) will increment by 1. The count key is your website's domain name: `example.com`.

FiniCounter is:

* **Totally free**
* **No registration required**

## How to Use

### Basic Usage

1. Add the following script to your websites:

```javascript
<script async src="//finicounter.eu.org/finicounter.js"></script>
```

2. Add a container with id `finicount_views` to show the view counts:

```html
<span id="finicount_views"></span>
```

You are done! The view count will be shown on your site like this `12,345,678`.

**Attention**: the script should be added to **every** pages of your website. Otherwise, the page view counter might missing counts.

It is OK to directly use the counter API `https://finicounter.eu.org/counter?host=xxx.com` and customize the javascript yourself.

API Restrictions:

* The `host` parameter must be a valid domain name with a length of at most 50 characters. IP addresses and `localhost` are not supported.
* The `/counter` endpoint requires a matching `Referer` header.

### Dynamic SVG Badge (for GitHub README / Notion / Markdown)

Where `<script>` tags are not allowed (such as GitHub READMEs, profiles, Notion, or Markdown docs), you can embed a live dynamic SVG badge directly as an image:

Markdown:

```markdown
[![views](https://finicounter.eu.org/badge?host=your.domain)](https://finicounter.eu.org)
```

HTML:

```html
<img src="https://finicounter.eu.org/badge?host=your.domain&style=modern&color=blue" alt="views">
```

Query parameters:

| Parameter | Description | Options / Default |
|------|------|------|
| `host` | Domain name to count (required, valid domain, ≤ 50 chars) | e.g. `example.com` |
| `style` | Badge visual style | `modern` (default, dark gradient) / `pill` / `flat` (Shields-aligned) |
| `color` | Accent color for the count area | `blue` (default) / `cyan` / `purple` / `green` / `amber` / `rose` / `dark`, or any 6-digit hex (e.g. `ff6b6b`) |
| `label` | Custom left label (≤ 24 chars) | Default `views` |
| `icon` | Show/hide the eye icon | `1` (default) / `0` (hide) |

Example:

```markdown
![visitors](https://finicounter.eu.org/badge?host=your.domain&label=visitors&style=pill&color=purple)
```

### Notes

* The service includes monitoring. Abnormal traffic or abuse may result in a ban.
* If a website's count remains unchanged for three months, it may be automatically cleared.

### Hexo NexT Theme Integration

For Hexo NexT theme, we can easily integrate FiniCounter by [Injects](https://theme-next.js.org/docs/advanced-settings/injects). The total pageview can be displayed in the footer:

![FiniCounter Hexo NexT Demo](https://cdn.jsdelivr.net/gh/finisky/finiskyimages/nextpageviewfooter.png)

Just add a new js file `totalpageview.js` in the Hexo root folder `scripts/`:

```javascript
hexo.extend.filter.register('theme_inject', function(injects) {
  injects.footer.raw('totalpageview', '<div><span><a href="https://finicounter.eu.org/" target="_blank">Total Pageview:</a></span><span id="finicount_views" style="display:inline;padding-left:5px;"></span><div> <script async src="//finicounter.eu.org/finicounter.js"></script>', {}, {cache: false});
});
```

Leave Hexo NexT Plugin as future work :-) .


## Known Issues

* Reset Counter: if you want to delete or reset the counter, send me an email (can be found [here](https://finisky.eu.org/links/))
* Counter Initialization (todo): each key can be initialized one time within 3 days after creation
