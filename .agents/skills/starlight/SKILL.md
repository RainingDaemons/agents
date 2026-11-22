---
name: starlight
description: "Astro Starlight documentation sites — pages and frontmatter, sidebar navigation, built-in components (cards, tabs, asides, file trees), component overrides, route data, i18n, site search, and the plugin API. Use when working on a Starlight site: astro.config.mjs with the starlight() integration, files under src/content/docs, Starlight component overrides, routeMiddleware, or Starlight plugins."
license: MIT
metadata:
  authors: rainingdaemons/agents
  version: "1.0"
  source: Generated from Starlight official docs.
---

# Starlight

Starlight is a full-featured documentation theme built on top of the [Astro](https://astro.build) framework. It is an Astro integration: everything it adds lives in the `starlight()` config, `src/content/docs/`, `src/content.config.ts` and optional override components.

## Scope and hand-off

This skill covers **Starlight-specific** behavior only. Reference files live in [`references/`](references/README.md).

Anything that is **not Starlight-exclusive** belongs to the Astro skill:

| Question | Go to |
|----------|-------|
| `.astro` component syntax, props, slots, `Astro.props`, `Astro.locals` | [`../astro/SKILL.md`](../astro/SKILL.md) and <https://docs.astro.build> |
| Content collections internals, `defineCollection`, loaders, schemas | [`../astro/SKILL.md`](../astro/SKILL.md) |
| Routing, `src/pages`, SSG vs SSR, `prerender`, adapters (`node`, `vercel`, `netlify`, `cloudflare`) | [`../astro/SKILL.md`](../astro/SKILL.md) |
| CLI (`astro dev/build/check/add/sync`), `astro.config.*`, `--config`, deploy | [`../astro/SKILL.md`](../astro/SKILL.md) |
| Images, `<Image />`, `astro:assets`, client-side `<script>`, `client:*` directives | [`../astro/SKILL.md`](../astro/SKILL.md) |
| Starlight config, sidebar, frontmatter, components, overrides, route data, i18n, search, plugins | This skill |

Rule of thumb: if the import comes from `astro` or `astro:*`, use the Astro skill; if it comes from `@astrojs/starlight`, use this one. Always check <https://starlight.astro.build> for the current API — Starlight ships breaking changes between majors.

## References

| Topic | Description | Reference |
|-------|-------------|-----------|
| Getting Started | Project creation, dev server, adding content, upgrades, troubleshooting | [getting-started](references/getting-started.md) |
| Pages | Routing, `.md`/`.mdx`/`.mdoc`, index pages, drafts | [guides/pages](references/guides/pages.md) |
| Authoring Content | Markdown syntax, code blocks, links, images, MDX | [guides/authoring-content](references/guides/authoring-content.md) |
| CSS & Styling | `customCss`, CSS variables, cascade layers, Tailwind, theming | [guides/css-and-tailwind](references/guides/css-and-tailwind.md) |
| Customizing | Logo, social links, edit links, 404 page, fonts, TOC, sitemap | [guides/customization](references/guides/customization.md) |
| Internationalization | `locales`/`defaultLocale`, fallbacks, i18n collection, UI strings | [guides/i18n](references/guides/i18n.md) |
| Overriding Components | Replacing or wrapping Starlight UI with custom Astro components | [guides/overriding-components](references/guides/overriding-components.md) |
| Project Structure | Which files Starlight expects and what they do | [guides/project-structure](references/guides/project-structure.md) |
| Route Data | `Astro.locals.starlightRoute` and `defineRouteMiddleware()` | [guides/route-data](references/guides/route-data.md) |
| Sidebar Navigation | Links, groups, autogeneration, badges, pagination | [guides/sidebar](references/guides/sidebar.md) |
| Site Search | Pagefind default, excluding content, alternative providers | [guides/site-search](references/guides/site-search.md) |
| Using Components | Importing Starlight components in MDX | [components/using-components](references/components/using-components.md) |
| Premade components | Cards, link cards, card grids, asides, badges, code, file tree, icons, link buttons, steps, tabs | [components/](references/components/) |
| Configuration Reference | Every `starlight()` option | [reference/configuration](references/reference/configuration.md) |
| Frontmatter Reference | Every supported frontmatter field | [reference/frontmatter](references/reference/frontmatter.md) |
| Icons Reference | Built-in + file icon names (`StarlightIcon` type) | [reference/icons](references/reference/icons.md) |
| Overrides Reference | All overridable components and their props | [reference/overrides](references/reference/overrides.md) |
| Plugins Reference | `StarlightPlugin` shape, `i18n:setup`, `config:setup` | [reference/plugins](references/reference/plugins.md) |
| Route Data Reference | Full shape of the route data object | [reference/route-data](references/reference/route-data.md) |

## Quick Start

```sh
npm create astro@latest -- --template starlight
npm run dev
npm run build
```

Update Starlight and the other Astro packages with `npx @astrojs/upgrade`.

### Expected files

| Path | Purpose |
|------|---------|
| `astro.config.mjs` | Astro config; holds the `starlight()` integration and all its options |
| `src/content.config.ts` | Content collections config; wires Starlight's frontmatter schema into `docs` |
| `src/content/docs/` | **Content.** Each `.md`, `.mdx` or `.mdoc` file becomes a page (requires the matching Astro integration for MDX/Markdoc) |
| `src/content/i18n/` | Optional UI translation data |
| `src/components/` | Optional component overrides (convention) |
| `src/styles/` | Custom CSS registered via `customCss` (convention) |
| `public/` | Static assets copied as-is |

### Minimal config

```js
// astro.config.mjs
import { defineConfig } from 'astro/config';
import starlight from '@astrojs/starlight';

export default defineConfig({
  integrations: [
    starlight({
      title: 'My Docs',
      social: [{ icon: 'github', label: 'GitHub', href: 'https://github.com/me/repo' }],
      sidebar: [{ label: 'Start', items: [{ autogenerate: { directory: 'guides' } }] }],
      customCss: ['./src/styles/custom.css'],
    }),
  ],
});
```

## Configuration essentials

Key `starlight()` options (full reference in [reference/configuration](references/reference/configuration.md)):

`title` (required), `description`, `logo`, `favicon`, `titleDelimiter`, `tableOfContents`, `editLink`, `sidebar`, `locales`, `defaultLocale`, `social`, `customCss`, `markdown`, `expressiveCode`, `pagefind`, `prerender`, `head`, `lastUpdated`, `pagination`, `disable404Route`, `routeMiddleware`, `components`, `plugins`, `credits`.

Most common shapes:

```js
starlight({
  logo: { src: './src/assets/logo.svg', replacesTitle: true }, // or { light, dark }
  tableOfContents: { minHeadingLevel: 2, maxHeadingLevel: 3 },
  editLink: { baseUrl: 'https://github.com/me/repo/edit/main/' },
  lastUpdated: true,
  pagination: false,
  components: { SocialIcons: './src/components/EmailLink.astro' },
  routeMiddleware: './src/routeData.ts',
})
```

## Frontmatter essentials

Per-page metadata (full reference in [reference/frontmatter](references/reference/frontmatter.md)):

```md
---
title: My page          # required
description: Used for <meta> and previews
template: splash        # use with `hero` for a landing page
hero:
  title: Welcome
  tagline: One-line pitch
  actions:
    - text: Get started
      link: /getting-started/
      icon: right-arrow
sidebar:
  label: Shorter label
  order: 2
  badge: { text: New, variant: tip }
  hidden: false
draft: false
pagefind: false
tableOfContents: false
lastUpdated: false
prev: false
next: false
editUrl: false
banner: { content: 'Draft docs' }
head: []
---
```

## Built-in components

All are imported from `@astrojs/starlight/components` and work in `.mdx` files:

| Component | Use for | Reference |
|-----------|---------|-----------|
| `Aside` | Notes, tips, cautions, dangers (`:::note` also works in Markdown) | [asides](references/components/asides.md) |
| `Badge` | Inline status labels | [badges](references/components/badges.md) |
| `Card` / `CardGrid` | Boxed content, optionally in a responsive grid | [cards](references/components/cards.md), [card-grids](references/components/card-grids.md) |
| `LinkCard` | Prominent link rendered as a card | [link-cards](references/components/link-cards.md) |
| `Code` | Syntax-highlighted code without a Markdown code block | [code](references/components/code.md) |
| `FileTree` | Directory trees with file/folder icons | [file-tree](references/components/file-tree.md) |
| `Icon` | Any built-in or file icon by name | [icons](references/components/icons.md), [icons reference](references/reference/icons.md) |
| `LinkButton` | Visually distinct call-to-action link | [link-buttons](references/components/link-buttons.md) |
| `Steps` | Numbered, styled procedural steps | [steps](references/components/steps.md) |
| `Tabs` / `TabItem` | Equivalent content per package/OS/language | [tabs](references/components/tabs.md) |

```mdx
import { Aside, Tabs, TabItem, CardGrid, LinkCard } from '@astrojs/starlight/components';

<Aside type="tip">Prefer `Aside` over raw HTML.</Aside>
```

Prefer these components over hand-written HTML: they inherit theming, spacing and dark mode.

## Recipes

### Add a page

Create `src/content/docs/guides/intro.md`. The path becomes the URL (`/guides/intro/`), `index.md` becomes the directory root, and `title` is required in frontmatter.

### Configure the sidebar

```js
sidebar: [
  'getting-started',                                  // shorthand internal link
  { slug: 'guides/pages', label: 'Pages' },           // internal link with label
  { label: 'External', link: 'https://example.com' }, // external/non-docs link
  {
    label: 'Guides',
    items: [{ autogenerate: { directory: 'guides' } }],
  },
]
```

Folder order and per-page labels are controlled from frontmatter (`sidebar.order`, `sidebar.label`, `sidebar.badge`, `sidebar.hidden`).

### Override a Starlight component

1. Pick the component from [reference/overrides](references/reference/overrides.md).
2. Create an `.astro` file that renders what you need.
3. Register it in `components`.

```astro
---
// src/components/Title.astro
const { title } = Astro.locals.starlightRoute.entry.data;
---
<h1 id="_top">{title}</h1>
```

To keep the default UI and add to it, import and render the built-in component with a `<slot />`:

```astro
---
import Default from '@astrojs/starlight/components/SocialIcons.astro';
---
<a href="mailto:docs@example.com">E-mail</a>
<Default><slot /></Default>
```

Overrides apply to every page; use `Astro.locals.starlightRoute` to render conditionally.

### Customize route data

```ts
// src/routeData.ts
import { defineRouteMiddleware } from '@astrojs/starlight/route-data';

export const onRequest = defineRouteMiddleware((context) => {
  const { entry } = context.locals.starlightRoute;
  entry.data.title = `${entry.data.title}!`;
});
```

Register it with `routeMiddleware: './src/routeData.ts'` (or an array for multiple middlewares).

### Add i18n

```js
starlight({
  defaultLocale: 'en',
  locales: {
    en: { label: 'English' },
    'zh-cn': { label: '中文', lang: 'zh-CN' },
    ar: { label: 'العربية', dir: 'rtl' },
  },
})
```

Then mirror the structure under `src/content/docs/<locale>/`. UI strings can be overridden through the `i18n` collection in `src/content/i18n/`.

### Write a plugin

```ts
export default {
  name: 'my-plugin',
  hooks: {
    'config:setup'({ updateConfig, addRouteMiddleware, logger }) {
      logger.info('Setting up my-plugin');
      updateConfig({ titleDelimiter: '·' });
    },
    'i18n:setup'({ injectTranslations }) {
      injectTranslations({ en: { 'myPlugin.label': 'Label' } });
    },
  },
};
```

The full hook signature (`config:setup` receives `config`, `updateConfig`, `addIntegration`, `addRouteMiddleware`, `astroConfig`, `command`, `isRestart`, `logger`, `useTranslations`, `absolutePathToLang`) is in [reference/plugins](references/reference/plugins.md).

## Conventions and guardrails

- Content goes in `src/content/docs/`, never in `src/pages/` — Starlight owns routing.
- Configure first, override second, CSS last. Reach for `components` only when config and `customCss` cannot express the change.
- Keep the `docs` collection schema from Starlight in `src/content.config.ts` (`docsLoader()` + `docsSchema()`); add fields through `docsSchema({ extend: z.object({ ... }) })` rather than replacing the schema.
- Every page needs a `title`; `draft: true` pages are excluded from production builds.
- Reuse built-in components and icons instead of hardcoding markup or SVG.
- Search is Pagefind by default; exclude pages or blocks with `pagefind: false` / `data-pagefind-ignore` rather than removing the integration.
- Adding MDX/Markdoc support means installing `@astrojs/mdx` / `@astrojs/markdoc` — that is Astro-side work, see the [Astro skill](../astro/SKILL.md).

## Verify

```sh
npx astro check   # types, frontmatter schema, config errors
npm run build     # catches invalid sidebar slugs, bad overrides, missing content
```

`astro check` and `build` both validate Starlight's frontmatter schema; a red build is usually a malformed sidebar entry or a frontmatter field the schema rejects.
