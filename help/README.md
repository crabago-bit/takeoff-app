# In-app help screenshots

The `.webp` files here are the screenshots shown by the Help Guide panel
(`src/lib/help-topics.ts`, referenced as `/help/<name>.webp`).

They are generated — do not edit by hand:

```sh
node scripts/prep-help-images.mjs
```

The script reads every `shot("<name>")` in `help-topics.ts`, downsizes
`site-assets/screenshots/<name>.png` to 1600px webp, and writes it here. To add
a screenshot: capture `<name>.png` into `site-assets/screenshots/` (see the
MANIFEST there), reference `shot("<name>")` in a help step, and re-run the
script. The marketing-site copies live in `site/assets/img/screens/`
(`node scripts/prep-site-images.mjs`).
