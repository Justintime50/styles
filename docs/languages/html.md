# HTML

## Tools

- **Linter:** [HTMLHint](https://github.com/htmlhint/HTMLHint)

## Styles

- Don't repeat `&nbsp;` to add space. Use a CSS class on a `<span>` instead
- Avoid inline CSS styles. Use CSS classes and external stylesheets
- Only put `<br />` tags inside `<p>` tags. Use CSS classes for vertical spacing otherwise
- List `href/src` first on stylesheets and scripts so they're easy to scan (eg: `<a href="https://example.com" target="_blank">example</a>`)
- Always set `rel` on stylesheets

Every website should have:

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
