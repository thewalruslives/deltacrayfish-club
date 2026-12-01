# Delta Crayfish Club website

## Meta Pixel (required on every page)

Every HTML page on this site must include the Meta Pixel, ID `1910196613476431`.
When you create a new page, copy the pixel block from `index.html`:

- The `<!-- Meta Pixel Code -->` script goes at the end of `<head>`, right before `</head>`.
- The `<noscript>` image goes right after `<body>`.

Before committing, check that every page has it:

```bash
for f in $(git ls-files '*.html'); do grep -q "fbq('init', '1910196613476431')" "$f" || echo "MISSING PIXEL: $f"; done
```
