# Starlight References

Local Markdown copies of the official Starlight documentation at <https://starlight.astro.build/>, kept for offline reference while working on Starlight sites.

These files are the upstream documentation sources from the [`withastro/starlight`](https://github.com/withastro/starlight) repository (MIT licensed), synced from `main` at commit `c1aff48` (2026-11-21). The published pages live under <https://starlight.astro.build/>.

## Getting Started

| File | Docs page |
|------|-----------|
| [`getting-started.md`](getting-started.md) | <https://starlight.astro.build/getting-started/> |

## Guides

| File | Docs page |
|------|-----------|
| [`guides/pages.md`](guides/pages.md) | <https://starlight.astro.build/guides/pages/> |
| [`guides/authoring-content.md`](guides/authoring-content.md) | <https://starlight.astro.build/guides/authoring-content/> |
| [`guides/css-and-tailwind.md`](guides/css-and-tailwind.md) | <https://starlight.astro.build/guides/css-and-tailwind/> |
| [`guides/customization.md`](guides/customization.md) | <https://starlight.astro.build/guides/customization/> |
| [`guides/i18n.md`](guides/i18n.md) | <https://starlight.astro.build/guides/i18n/> |
| [`guides/overriding-components.md`](guides/overriding-components.md) | <https://starlight.astro.build/guides/overriding-components/> |
| [`guides/project-structure.md`](guides/project-structure.md) | <https://starlight.astro.build/guides/project-structure/> |
| [`guides/route-data.md`](guides/route-data.md) | <https://starlight.astro.build/guides/route-data/> |
| [`guides/sidebar.md`](guides/sidebar.md) | <https://starlight.astro.build/guides/sidebar/> |
| [`guides/site-search.md`](guides/site-search.md) | <https://starlight.astro.build/guides/site-search/> |

## Components

| File | Docs page |
|------|-----------|
| [`components/using-components.md`](components/using-components.md) | <https://starlight.astro.build/components/using-components/> |
| [`components/cards.md`](components/cards.md) | <https://starlight.astro.build/components/cards/> |
| [`components/link-cards.md`](components/link-cards.md) | <https://starlight.astro.build/components/link-cards/> |
| [`components/card-grids.md`](components/card-grids.md) | <https://starlight.astro.build/components/card-grids/> |
| [`components/asides.md`](components/asides.md) | <https://starlight.astro.build/components/asides/> |
| [`components/badges.md`](components/badges.md) | <https://starlight.astro.build/components/badges/> |
| [`components/code.md`](components/code.md) | <https://starlight.astro.build/components/code/> |
| [`components/file-tree.md`](components/file-tree.md) | <https://starlight.astro.build/components/file-tree/> |
| [`components/icons.md`](components/icons.md) | <https://starlight.astro.build/components/icons/> |
| [`components/link-buttons.md`](components/link-buttons.md) | <https://starlight.astro.build/components/link-buttons/> |
| [`components/steps.md`](components/steps.md) | <https://starlight.astro.build/components/steps/> |
| [`components/tabs.md`](components/tabs.md) | <https://starlight.astro.build/components/tabs/> |

## Reference

| File | Docs page |
|------|-----------|
| [`reference/configuration.md`](reference/configuration.md) | <https://starlight.astro.build/reference/configuration/> |
| [`reference/frontmatter.md`](reference/frontmatter.md) | <https://starlight.astro.build/reference/frontmatter/> |
| [`reference/icons.md`](reference/icons.md) | <https://starlight.astro.build/reference/icons/> |
| [`reference/overrides.md`](reference/overrides.md) | <https://starlight.astro.build/reference/overrides/> |
| [`reference/plugins.md`](reference/plugins.md) | <https://starlight.astro.build/reference/plugins/> |
| [`reference/route-data.md`](reference/route-data.md) | <https://starlight.astro.build/reference/route-data/> |

## Notes for readers

- These are the docs **sources** (MDX). Imports and component tags such as `<Aside>`, `<Tabs>` or `<Steps>` appear literally, because that is how the pages are authored.
- Content that the website renders from a component was added as a generated appendix so the files stay self-contained:
  - [`reference/icons.md`](reference/icons.md) — full list of built-in and file icon names.
  - [`guides/i18n.md`](guides/i18n.md) — supported language tags and the default English UI strings.
- Pages that embed interactive widgets only (`component-preview.astro`, `theme-designer.astro`, `sidebar-preview.astro`) keep the surrounding text; the widget itself has no Markdown equivalent.
- To refresh, re-download the corresponding file from `docs/src/content/docs/` in the [Starlight repository](https://github.com/withastro/starlight/tree/main/docs/src/content/docs).
