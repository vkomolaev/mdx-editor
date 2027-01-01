# MDX Editor for JetBrains IDEs

MDX editing for WebStorm, IntelliJ IDEA and other JetBrains IDEs with accurate checks and a preview of the real page.

Highlighting, formatting and a simple Markdown preview are free. Checks, completion and the real page preview require a paid license.

**[Install from JetBrains Marketplace](https://plugins.jetbrains.com/plugin/37753-mdx-editor)**

![The real site page next to the MDX code](screenshots/2-preview.png)

## What's new in 1.0.3

Preview Next.js and Astro pages with `[locale]` and `[slug]`: type the real address and see the page.

![Typing a page address and switching the language of the page](screenshots/page-address.gif)

Also new: docs next to your Docusaurus site, checks inside quotes, and tested on Windows. **[See all changes with screenshots](WHATS_NEW.md)**

> [!NOTE]
> This repository is for documentation and bug reports. It does not contain the plugin's source code. Found a bug or have an idea? [Open an issue](https://github.com/vkomolaev/mdx-editor/issues/new/choose).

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

- WebStorm 2026.3 or newer, or another JetBrains IDE 2026.3+ with the JavaScript and Node.js plugins (except Rider). Tested in WebStorm and IntelliJ IDEA on macOS, and in WebStorm on Windows. On Linux, only automated tests were run.
- Node.js 22 or newer, installed locally. Node.js in WSL or Docker is not supported.

> [!IMPORTANT]
> Disable JetBrains' official MDX plugin first: the two cannot run together.

## Getting started

1. Install [MDX Editor](https://plugins.jetbrains.com/plugin/37753-mdx-editor) from the **Marketplace** tab. If you have JetBrains' official MDX plugin, disable it in **Settings | Plugins**. Restart the IDE.
2. Open an `.mdx` file and trust the project when asked. If you see **Activate…** above the editor, click it to start the 7-day free trial of import and type checks, completion, go to definition and the real page preview.
3. Choose **Editor and Preview** in the top-right corner of the editor to see your real Docusaurus, Next.js or Astro page. The plugin uses your running dev server or starts one. Save the file to update the page.

**Custom server address or start command:** **Settings | Languages & Frameworks | MDX**.

### "Plugin error" after installation

If the official plugin is still enabled, MDX Editor does not start, and the IDE shows this message in **Notifications**:

> Plugin 'MDX Editor' is not compatible with the IDE because the IDE contains plugin 'mdx.js' which conflicts with the plugin

`mdx.js` is JetBrains' official **MDX** plugin. To fix it:

1. Click **Open plugin manager** in the message. Do not click **Disable MDX Editor**: it turns off this plugin, not the official one.
2. The list shows only MDX Editor because the search field contains `/invalid`. Replace it with `mdx`.
3. Under **Installed**, turn off **MDX** by JetBrains and leave **MDX Editor** on.
4. Click **OK** and restart the IDE.

## FAQ

### The checks do not work

Look at the message above the editor. It appears when the project is not trusted, or when Node.js is missing or older than version 22. Use its **Configure Node.js…** link to choose another version.

### Are Astro components checked?

Only the import path of an `.astro` file is checked. The props of Astro components are not.

### The preview shows plain Markdown instead of my page

The project must be trusted, and the file must be a page of the site:

- **Docusaurus:** docs, blog and pages
- **Next.js:** `app/**/page.mdx` and `pages/**`, with or without `src/`
- **Astro:** `src/pages/**`, and `src/content/docs/**` for Starlight

The plugin looks for the site in the file's folder and the folders above it. A Docusaurus site next to your `docs/` folder is found too, if its config contains the path as a string: `path: '../docs'` or `path: path.resolve(__dirname, '../docs')`. If your config builds the path in another way, set **Server address** to open the site itself in the preview and go to the page from there.

### The preview asks for a page address

A Next.js or Astro page with parameters, such as `app/[locale]/about/page.mdx`, has no single address. Type the real one, for example `/en/about`, without the base path, and press Enter. The plugin remembers it for the project. You can change it at any time in the field above the page.

### The preview fails to start or opens the wrong server

Open **Settings | Languages & Frameworks | MDX**. Set **Server address** to use a specific server, or **Start command** if your site needs its own command, such as `yarn dev`.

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

## Report a problem or suggest an idea

[Open an issue](https://github.com/vkomolaev/mdx-editor/issues/new/choose). For a bug, include:

- your IDE, Node.js and plugin versions
- the framework and its version
- a small `.mdx` example that shows the problem

Issues are public, so please remove private code.

## More plugins

Working with shaders too? See the other plugins by the same author:

- **[Shader Web](https://github.com/vkomolaev/shader-web)**: GLSL for WebGL, three.js and React Three Fiber
- **[WGSL Lab](https://github.com/vkomolaev/wgsl-lab)**: WGSL fragment and compute shaders for WebGPU
- **[SkSL Lab](https://github.com/vkomolaev/sksl-lab)**: AGSL and SkSL for Jetpack Compose and React Native Skia
