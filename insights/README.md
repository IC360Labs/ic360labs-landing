# Insights

Static articles for [https://ic360labs.ai/insights/](https://ic360labs.ai/insights/).

The hub at `insights/index.html` is live by direct URL. Do not add an Insights link to the homepage top navigation until article #1 is ready to publish.

## Publish a new article

1. Copy `_template.html` to a new file in this folder, for example `applied-ai-pilot.html`. Do not publish `_template.html` as an article.
2. Replace every `REPLACE:` marker: title, description, canonical URL, Open Graph and Twitter tags, JSON-LD, date, topic, heading, and body.
3. Remove `<meta name="robots" content="noindex, nofollow">` from the published article.
4. Keep asset paths relative to this folder: `../styles.css`, `../brand/header-logo.png`, `../favicon.ico`, and the other `../` files used by the template.
5. Add a card to the published-articles block in `insights/index.html` (the commented `#articles` section). Uncomment that section when the first article goes live.
6. If the article is FleetCifu or Cifu field research, add a research link on the matching product card in `insights/index.html`.
7. Add the article URL to `/sitemap.xml`.
8. When article #1 is ready, add this line to the primary nav in `/index.html`:

```html
<a href="insights/">Insights</a>
```

## Guardrails

- Use **FleetCifu** and **Cifu**. Do not use internal product shorthand.
- Do not include prices, proprietary scoring weights, invented statistics, crash-savings claims, or citations you cannot source.
- Do not publish placeholder articles.
- The public location line on this site is Grand Cayman, Cayman Islands.
