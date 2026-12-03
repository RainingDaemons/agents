# Ratatui Concepts — Index

Local mirror of the **Concepts** section of [ratatui.rs](https://ratatui.rs/concepts/), downloaded
2026-12-03 from the [ratatui-website](https://github.com/ratatui/ratatui-website) repo. All pages are
plain Markdown under [`concepts/`](concepts/index.md); internal links have been rewritten to local paths,
and links to sections outside this mirror point to the live site.

> Start here: [Concepts overview](concepts/index.md) — the core ideas behind building terminal UIs
> with Ratatui.

## Application patterns — [`concepts/application-patterns/`](concepts/application-patterns/index.md)

- [Application Patterns](concepts/application-patterns/index.md) — common architectures for structuring Ratatui apps.
- [The Elm Architecture (TEA)](concepts/application-patterns/the-elm-architecture.md) — structuring a Ratatui app with The Elm Architecture.
- [Component Architecture](concepts/application-patterns/component-architecture.md) — organizing a Ratatui app into self-contained components.
- [Flux Architecture](concepts/application-patterns/flux-architecture.md) — using Flux-style one-way data flow in a Ratatui app.

## Backends — [`concepts/backends/`](concepts/backends/index.md)

- [Backends](concepts/backends/index.md) — how Ratatui uses backends to talk to the terminal.
- [Alternate Screen](concepts/backends/alternate-screen.md) — what the alternate screen is and why TUIs use it.
- [Raw Mode](concepts/backends/raw-mode.md) — what raw mode is and why TUIs enable it.
- [Mouse Capture](concepts/backends/mouse-capture.md) — receiving mouse events in a Ratatui app.
- [Comparison of Backends](concepts/backends/comparison.md) — choosing between Ratatui's terminal backends.

## Rendering — [`concepts/rendering/`](concepts/rendering/index.md)

- [Rendering](concepts/rendering/index.md) — how Ratatui's immediate mode rendering works.
- [Rendering under the hood](concepts/rendering/under-the-hood.md) — what happens inside Ratatui when a frame is drawn.

## Core pages (standalone)

- [Layout](concepts/layout.md) — how Ratatui divides the screen into areas with `Layout` and constraints.
- [Event Handling](concepts/event-handling.md) — approaches to handling input events in a Ratatui app.
- [Storing Application State](concepts/storing-state.md) — keeping application state in a single app struct.
- [Introduction to Widgets](concepts/widgets.md) — how widgets work in Ratatui.
- [Builder Lite Pattern](concepts/builder-lite-pattern.md) — the method-chaining pattern Ratatui uses to configure widgets.
- [Using `no_std`](concepts/no-std.md) — running Ratatui without the Rust standard library and authoring `no_std` widgets.
