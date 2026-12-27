# MDX Editor for JetBrains IDEs

MDX editing for WebStorm, IntelliJ IDEA and other JetBrains IDEs with accurate checks and a preview of the real page.

Highlighting, formatting and a simple Markdown preview are free. Checks, completion and the real page preview require a paid license.

**[Install from JetBrains Marketplace](https://plugins.jetbrains.com/plugin/37753-mdx-editor)**

![The real site page next to the MDX code](screenshots/2-preview.png)

> [!NOTE]
> This repository is for documentation and bug reports. It does not contain the plugin's source code. Found a bug? [Open an issue](https://github.com/vkomolaev/mdx-editor/issues/new/choose).

## Features

- **Checks:** broken imports, wrong types and syntax errors. Path aliases from `tsconfig.json` and Docusaurus syntax (`{#heading-id}` and `<!-- comments -->`) work with no setup.
- **Highlighting:** Markdown, JSX, `import`/`export` and expressions in one file.
- **Formatting:** Reformat Code aligns tables and lists and leaves components, expressions and `import`/`export` as they are. Available since 1.0.2.
- **Navigation and completion:** for imported components and their props.
- **Preview:** the real Docusaurus, Next.js or Astro page next to your code. The plugin uses your running dev server or starts one.

For example, both typos here are underlined:

```mdx
import { Button } from '@/components/Buton'
import { items } from '@/data'

The first plan is {items[0].nmae}.

<Button>Read the docs</Button>
```

- `'@/components/Buton'`: there is no such file. The `@/` alias comes from `tsconfig.json`.
- `nmae`: `Property 'nmae' does not exist on type '{ id: number; name: string; }'`.

<details>
<summary>See checks and completion</summary>

![A wrong import path and a misspelled property are underlined](screenshots/1-checks.png)

![Completion of component props](screenshots/3-completion.png)

</details>

<details>
<summary>See formatting</summary>

![An MDX page before and after Reformat Code](screenshots/4-reformat.png)

</details>

## Requirements

- WebStorm 2026.3 or newer, or another JetBrains IDE 2026.3+ with the JavaScript and Node.js plugins (except Rider). Tested in WebStorm and IntelliJ IDEA.
- Node.js 22 or newer, installed locally. Node.js in WSL or Docker is not supported.

> [!IMPORTANT]
> Disable JetBrains' official MDX plugin first: the two cannot run together.

## Getting started

1. In **Settings | Plugins**, disable JetBrains' official MDX plugin if you have it.
2. Install [MDX Editor](https://plugins.jetbrains.com/plugin/37753-mdx-editor) from the **Marketplace** tab and restart the IDE.
3. Open an `.mdx` file and trust the project when asked.
4. For the preview, choose **Editor and Preview** in the top-right corner of the editor.
5. Save the file to update the page in the preview.

**Already installed both plugins and see "Plugin error"?** Disable the official one, make sure MDX Editor is enabled, and restart the IDE.

## FAQ

### The checks do not work

Look at the message above the editor. It appears when the project is not trusted, or when Node.js is missing or older than version 22. Use its **Configure Node.js…** link to choose another version.

### The preview shows plain Markdown instead of my page

The project must be trusted, and the file must be a page of the site:

- **Docusaurus:** docs, blog and pages
- **Next.js:** `app/**/page.mdx` and `pages/**`, with or without `src/`
- **Astro:** `src/pages/**`, and `src/content/docs/**` for Starlight

Pages with parameters, such as `[slug]`, are not detected.

The plugin looks for the site in the file's folder and the folders above it. If your `docs/` folder is next to the site folder, the page is not found. You can set **Server address** to open the site itself in the preview and go to the page from there.

### The preview fails to start or opens the wrong server

Open **Settings | Languages & Frameworks | MDX**. Set **Server address** to use a specific server, or **Start command** if your site needs its own command, such as `yarn dev`.

### A typo in an `.astro` import is not reported

Imports of `.astro` files are supported, but a wrong path to an `.astro` file is not reported yet.

## Privacy

The plugin itself sends no telemetry. Checks run on your computer. The preview opens your site from your dev server, and the site itself can make its own network requests.

If the plugin crashes or freezes the IDE, the IDE can send an error report (stack trace or thread dumps, OS, IDE and plugin versions) to JetBrains Marketplace, where the plugin's author can read it. It is sent automatically only if you enabled automatic error reports in the IDE; otherwise the IDE asks you first.

## License

MDX Editor is free to install. Some features need a paid license:

| Feature | Free | Paid |
| --- | :-: | :-: |
| Highlighting | ✓ | ✓ |
| Formatting | ✓ | ✓ |
| Simple Markdown preview | ✓ | ✓ |
| Import, type and syntax checks | – | ✓ |
| Completion and go to definition | – | ✓ |
| Preview of the real page | – | ✓ |

The plugin is covered by its [End User License Agreement](EULA.md).

## Report a problem

[Open an issue](https://github.com/vkomolaev/mdx-editor/issues/new/choose) and include:

- your IDE, Node.js and plugin versions
- the framework and its version
- a small `.mdx` example that shows the problem

Issues are public, so please remove private code.

---

Also by the same author: [Shader Web for WebStorm](https://github.com/vkomolaev/shader-web)
