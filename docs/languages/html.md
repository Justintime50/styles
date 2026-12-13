# HTML

## Tools

- **Linter:** [HTMLHint](https://github.com/htmlhint/HTMLHint)

## Styles

- Don't repeat `&nbsp;` over and over when you want to space something, use a CSS class in a `<span>` to do this instead
- Avoid using inline CSS styles (use CSS classes and external stylesheets)
- `<br />` tags should only be contained inside a set of `<p>` tags. CSS classes should be used otherwise to provide vertical spacing
- Always list the `href/src` first for stylesheets and scripts for easy readability and visual scanning (eg: `<a href="https://example.com" target="_blank">example</a>`)
- `rel` is required for stylesheets

The following is a checklist of items that every website should have:

- Site must have a Favicon
- Site must show a well-formed `404 Page` when users visit a page that does not exist
- Site must appropriately handle other `4xx` and `5xx` pages
- Site must have a method of analytics
- Site must use modularized pages (eg: nav/footer are their own components and can be reused)
- Site must have a `meta author tag`
- Site must have a `meta description tag`
- Site must define a `language` in the `html` tag
- Site must define a `meta character set` (eg: UTF-8)
- Site must define a `robots.txt` file that allowlists all public pages (can use wildcard), and explicitly blocklists pages that should not be accessible
- Site must define `alt & title tags` on every image
- Site must have a publicly available `Sitemap`
