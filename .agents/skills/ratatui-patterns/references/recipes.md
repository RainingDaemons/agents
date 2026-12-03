# Ratatui Recipes — Index

Local mirror of the **Recipes** section of [ratatui.rs](https://ratatui.rs/recipes/), downloaded
2026-12-03 from the [ratatui-website](https://github.com/ratatui/ratatui-website) repo. All pages are
plain Markdown under [`recipes/`](recipes/index.md); internal links have been rewritten to local paths,
and links to sections outside this mirror point to the live site.

> Start here: [Recipes overview](recipes/index.md) — task-focused recipes for Ratatui.

## App development — [`recipes/apps/`](recipes/apps/index.md)

- [Develop Applications](recipes/apps/index.md) — recipes for building and shipping Ratatui apps.
- [Setup Panic Hooks](recipes/apps/panic-hooks.md) — restoring the terminal before a panic message prints.
- [Better Panic Hooks](recipes/apps/better-panic.md) — readable panic reports with better-panic and human-panic.
- [Use `color_eyre` with Ratatui](recipes/apps/color-eyre.md) — error and panic reporting with color-eyre.
- [Setup Logging with tracing](recipes/apps/log-with-tracing.md) — logging to a file with tracing.
- [Tui with Terminal and EventHandler](recipes/apps/terminal-and-event-handler.md) — a reusable terminal wrapper with an async event handler.
- [Handle CLI arguments](recipes/apps/cli-arguments.md) — handling command line arguments with clap.
- [Handle XDG Directories](recipes/apps/config-directories.md) — finding config and data directories for your app.
- [Spawn External Editor (Vim)](recipes/apps/spawn-vim.md) — suspending the TUI to run an external editor.
- [Migrate from tui-rs](recipes/apps/migrate-from-tui-rs.md) — migrating from tui-rs to Ratatui.
- [Releasing Your App](recipes/apps/release-your-app.md) — a checklist for releasing a Ratatui app.
- [Submitting to the Showcase](recipes/apps/submitting-to-the-showcase.md) — what the showcase accepts and how to submit.

## UI layout — [`recipes/layout/`](recipes/layout/index.md)

- [Recipes: UI Layout](recipes/layout/index.md) — recipes for arranging widgets on screen.
- [How to Center Widgets](recipes/layout/center-a-widget.md) — centering a widget or popup.
- [Collapse borders in a layout](recipes/layout/collapse-borders.md) — merging adjacent borders into shared lines.
- [Create Dynamic layouts](recipes/layout/dynamic.md) — building layouts that adapt to content at runtime.
- [Grid Layout](recipes/layout/grid.md) — building a grid of cells with nested layouts.

## Rendering — [`recipes/render/`](recipes/render/index.md)

- [Render UIs](recipes/render/index.md) — recipes for rendering and styling text.
- [Displaying Text](recipes/render/display-text.md) — rendering text with `Span`, `Line`, and `Text`.
- [Styling Text](recipes/render/style-text.md) — styling text with colors and modifiers.
- [Popups (overwrite regions)](recipes/render/overwrite-regions.md) — clearing an area before drawing a popup.

## Testing — [`recipes/testing/`](recipes/testing/index.md)

- [Testing Apps](recipes/testing/index.md) — recipes for testing Ratatui apps.
- [Testing with insta snapshots](recipes/testing/snapshots.md) — snapshot testing a Ratatui UI with insta.
- [Debugging Widget State](recipes/testing/debug-widget-state.md) — viewing widget state on screen while debugging.

## Widgets — [`recipes/widgets/`](recipes/widgets/index.md)

- [Use Widgets](recipes/widgets/index.md) — recipes for using and writing widgets.
- [Block](recipes/widgets/block.md) — drawing borders and titles with the `Block` widget.
- [Paragraph](recipes/widgets/paragraph.md) — displaying text with the `Paragraph` widget.
- [Create custom widgets](recipes/widgets/custom.md) — writing your own widgets.
