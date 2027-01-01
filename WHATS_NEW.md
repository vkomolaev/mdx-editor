# What's new in MDX Editor

## 1.0.4: a more stable editor

*December 30, 2026*

**Fixed a serious IDE error.** While checks were running, the IDE could get stuck in an endless loop looking for a way to optimize imports in an `.mdx` file and report a `StackOverflowError`. This no longer happens.

We recommend this update to everyone who uses 1.0.3 or 1.0.2.

## 1.0.3: preview pages with `[locale]` and `[slug]`, and docs next to your site

*December 29, 2026*

![Typing a page address and switching the language of the page](screenshots/page-address.gif)

### Localized and dynamic pages

A page such as `app/[locale]/about/page.mdx` has no single address, so the preview now asks for one:

1. Open the page and choose **Editor and Preview** in the top-right corner.
2. Type the real address in **Page address**, for example `/en/about`, and press Enter.
3. To see another language, change the address to `/cs/about`. The dev server is not restarted.

This works for Next.js and Astro pages with parameters such as `[locale]`, `[slug]` or `[...path]`. The plugin remembers the address for the project. If the address does not match the page, the preview shows what it should look like.

![A Next.js page in Czech, opened by its address](screenshots/5-page-address.png)

### Docs next to your Docusaurus site

If your files are in `docs/` and the site is in `website/`, the preview now finds the site and opens the right page. Checks follow the syntax settings of that site, for example for `{#my-id}` headings.

The site must be in the open project, and its config must contain the path as a string: `path: '../docs'` or `path: path.resolve(__dirname, '../docs')`.

![Docs and the Docusaurus site in neighboring folders, with the real page in the preview](screenshots/6-docs-next-to-site.png)

### Checks inside quotes

Wrong imports and props are now found in files with a multi-line component inside a `>` quote. Before, such files could look correct even with errors. Completion and go to definition work inside quotes too.

![The same file in 1.0.2 without an error and in 1.0.3 with the error found](screenshots/7-quote-check.png)

### Tested on Windows

Checks and the preview were tested in WebStorm on Windows. Start commands may contain quotes, for example around a path with spaces, and the site server restarts correctly after you change its settings.

### Also in this version

- A wrong path in an `.astro` import is reported as an error.
- Light pages without their own background are readable in a dark IDE theme.
- The plugin is no longer offered for Rider, where it cannot work.

**Try it now:** update the plugin, open an `.mdx` page and choose **Editor and Preview**. Checks and the real page preview are included in the free 7-day trial. Highlighting, formatting and a simple Markdown preview stay free.

## 1.0.2

*December 27, 2026*

- Reformat Code keeps components, expressions and `import`/`export` as they are, and formats the Markdown around them.
- Pasting a list or a code block into a component keeps its nesting, and Enter in a nested code block keeps the indentation.
- Fixed false errors on footnotes, on components inside quotes and on Docusaurus `{#id}` headings inside components, lists and quotes.

![An MDX page before and after Reformat Code](screenshots/4-reformat.png)

## 1.0.1

*December 26, 2026*

If the plugin crashes or freezes the IDE, you can send an error report to its author through JetBrains Marketplace.

## 1.0.0

*December 25, 2026*

First release: highlighting, import, type and syntax checks, completion, go to definition and a preview of the real Docusaurus, Next.js or Astro page.

---

[Install from JetBrains Marketplace](https://plugins.jetbrains.com/plugin/37753-mdx-editor) · [Report a problem or suggest an idea](https://github.com/vkomolaev/mdx-editor/issues/new/choose)
