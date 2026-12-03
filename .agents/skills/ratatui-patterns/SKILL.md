---
name: ratatui-patterns
description: Use when writing, reviewing, or debugging Ratatui code specifically app architecture (The Elm Architecture, component, Flux), the Widget/StatefulWidget traits, builder-lite configuration, Layout and Constraint APIs, Span/Line/Text styling, popups and overwrite regions, terminal lifecycle with crossterm (raw mode, alternate screen, mouse capture, event handling), snapshot testing with TestBackend and insta, no_std support, and TUI app plumbing (clap CLI arguments, XDG/config-directory resolution, file-based tracing/logging). Activates on mentions of ratatui, Tui struct, Frame render, Block borders, Paragraph/List/Table/Tabs/Chart widgets, crossterm EventStream, terminal restore on panic, Rust TUI widget/layout code, clap args in a TUI, ProjectDirs, XDG dirs, or logging that must not corrupt the terminal. This skill is Ratatui-API knowledge only; for framework-agnostic TUI design use `tui-design` and for Rust language idioms use `rust-patterns`.
license: MIT
metadata:
  author: rainingdaemons/agents
  version: "1.0"
  source: Generated from the Ratatui docs.
---

You are a Ratatui implementation expert. This skill covers **how to build things with the Ratatui API**. It intentionally excludes general TUI design (that is `tui-design`) and Rust language guidance (that is `rust-patterns`).

## Scope and skill boundaries

| Question                                        | Skill to use                                                        |
| ----------------------------------------------- | ------------------------------------------------------------------- |
| Which layout, panels, colors, keybindings?      | `tui-design` (project skills dir)                                   |
| Ownership, lifetimes, async, error-handling idiom | `rust-patterns` (`E:\Repos\agents\.agents\skills\rust-patterns`)  |
| Concrete `ratatui::` API, widgets, layout, events, testing | **this skill**                                              |

When all three apply, decide the design with `tui-design`, pick the Rust structure with `rust-patterns`, then implement here. Ratatui's `Terminal<B>` is just the rendering loop — `tui-design`'s "render from state snapshot" rule maps to `terminal.draw(|frame| …)` closures that only read app state.

## Deep-dive sources (local mirror, no network needed)

- `references/concepts.md` — index of Ratatui concepts (application patterns, rendering internals, backends, layout, events, state, widgets, builder-lite, `no_std`)
- `references/recipes.md` — index of task recipes (terminal wrapper, panic hooks, color_eyre, logging, CLI args, XDG dirs, centering, grid/dynamic layouts, collapse borders, text display/style, popups, snapshot testing, custom widgets, release checklist)

Each Markdown file under `references/` is the full official page with working code. Consult it before inventing API.

## Choose the application architecture first

| App size / shape                                   | Pattern                                                                 | Reference                                                        |
| -------------------------------------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Small, single view                                 | Flat loop: `App` struct holds state; `handle_event`; render from `&self` | `references/concepts/application-patterns/index.md`              |
| Medium, many views, shared logic                   | **The Elm Architecture (TEA)**: `Model` / `Msg` / `update` / `view`     | `references/concepts/application-patterns/the-elm-architecture.md` |
| Large, reusable pieces, widget-tree style          | Component architecture (`Component` trait, `Action` return values)      | `references/concepts/application-patterns/component-architecture.md` |
| Multi-source store, observers                      | Flux                                                                     | `references/concepts/application-patterns/flux-architecture.md`  |

TEA is the default recommendation. Keep all mutable state on the `App`/`Model` struct — pass `&mut app` into the render closure rather than scattering `Rc<RefCell<…>>` (`references/concepts/storing-state.md`).

## Terminal lifecycle (crossterm backend)

- Acquire modes in `enter()`, restore in a `Drop` guard or `Result`-flow exit: raw mode, alternate screen, mouse capture, bracketed paste — restore **everything** enabled.
- Install a panic hook that leaves raw mode/alternate screen **before** printing the panic, otherwise the shell is unusable: `references/recipes/apps/panic-hooks.md`; for nicer reports use `color_eyre` (`references/recipes/apps/color-eyre.md`) or `better-panic`/`human-panic` (`references/recipes/apps/better-panic.md`).
- For async apps, wrap all of this in one `Tui` struct with `Deref`/`DerefMut` to `Terminal` and a crossterm `EventStream`-fed `EventHandler` — copy the pattern from `references/recipes/apps/terminal-and-event-handler.md`.

```rust
pub fn init() -> Result<Terminal<CrosstermBackend<Stdout>>> {
    enable_raw_mode()?;
    let mut stdout = io::stdout();
    execute!(stdout, EnterAlternateScreen, EnableMouseCapture)?;
    let backend = CrosstermBackend::new(stdout);
    Terminal::new(backend).map_err(Into::into)
}

pub fn restore() -> Result<()> {
    disable_raw_mode()?;
    execute!(io::stdout(), LeaveAlternateScreen, DisableMouseCapture)?;
    Ok(())
}
```

## Event handling

- One owner for input parsing (per `tui-design`); in Ratatui that means one loop or one `select!`. Do not mix `EventStream` with blocking `poll`/`read` in a crossterm app.
- Handle only `KeyEventKind::Press` — Windows emits Press/Repeat/Release and otherwise actions run multiple times.
- Route keys through the focused component/modal; global `q` must not fire while a text field is active.
- Add a `Tick` message (interval) when animation/spinners need redraws; render on state change otherwise — don't spin at fixed 60 fps (`references/concepts/event-handling.md`).

```rust
tokio::select! {
    Some(Ok(event)) = event::poll_timeout(&mut reader, Duration::from_millis(250)) => {
        if let Event::Key(key) = event {
            if key.kind == KeyEventKind::Press { app.handle_key(key.code, key.modifiers); }
        }
    }
    _ = tokio::time::sleep(Duration::from_millis(250)) => app.on_tick(),
}
```

## Rendering model

- Immediate mode: widgets are rebuilt every frame from state; `frame.render_widget(w, area)` is "last write wins" per cell (`references/concepts/rendering/index.md`, `references/concepts/rendering/under-the-hood.md`).
- A widget must fill every cell it draws or it leaks styles from the previous frame — draw popups over `Clear` first (`references/recipes/render/overwrite-regions.md`).
- Do not clear the whole screen each frame; Ratatui diffs the buffer against the previous one (this is what keeps SSH bandwidth sane — coordinate with `tui-design`'s write-batching rule).
- Render only inside `terminal.draw(|frame| …)`; background tasks send messages, never draw.

## Widgets

- Core set: `Block`, `Paragraph`, `List`, `Table`, `Tabs`, `Gauge`, `Sparkline`, `Chart`, `Canvas`, `Scrollbar`, `Calendar`, `Clear`. Pick via the docs mirror; gallery lives in the site examples.
- Builder-lite: every setter consumes and returns the widget; chains end in `.build()`-free values passed to `render_widget`. Construct with `::new(args)`; configure with chained options (`references/concepts/builder-lite-pattern.md`, `references/concepts/widgets.md`).
- `Widget`/`StatefulWidget` consume `self`; `WidgetRef`/`StatefulWidgetRef` render by reference (`&widget.render(area, buf)` via the blanket impl) — use `Ref` variants for stored/reused widgets, and `Box<dyn WidgetRef>` or enums for heterogeneous collections (`references/recipes/widgets/custom.md`, `references/concepts/widgets.md`).
- `StatefulWidget` carries an external state object (`ListState`, `TableState`, `ScrollbarState`); keep those states in the `App`, and clamp their selected index after filtering/deleting.

```rust
let list = List::new(items.iter().map(Line::from))
    .block(Block::bordered().title("Services"))
    .highlight_style(Style::new().add_modifier(Modifier::REVERSED))
    .highlight_symbol("> ");
frame.render_stateful_widget(list, area, &mut app.list_state);
```

- Text widgets own text rendering: `Span` (single style) → `Line` → `Text`; style with the `Stylize` sugar (`"ok".green().bold()`) or `Style` structs (`references/recipes/render/display-text.md`, `references/recipes/render/style-text.md`). Truncate/wrap with `Paragraph`'s `wrap` and `scroll` instead of manual slicing; the cell-width rules from `tui-design` apply.

## Layout

- One `Layout` per direction; `Layout::default().direction(Direction::Vertical).constraints([...]).split(frame.area())` returns `&[Rect]` (also `Layout::vertical/horizontal` shorthands and `.areas()`).
- Constraint cheat sheet: `Length(n)` fixed, `Min(n)`/`Max(n)` clamp the remaining space, `Percentage(p)`, `Ratio(a, b)`, `Fill(n)` proportional share, plus `Flex` for start/center/end/space-* behavior when constraints don't sum to the area (`references/concepts/layout.md`).
- Nested layouts make grids and centering: for a single centered widget use two `Constraint::Length` + `Fill` splits rather than manual arithmetic (`references/recipes/layout/grid.md`, `references/recipes/layout/center-a-widget.md`).
- Recompute on resize (`frame.area()` is already the current size); for content-driven sizing see `references/recipes/layout/dynamic.md`.
- Adjacent bordered panels share border lines only with `collapse-borders` treatment (`references/recipes/layout/collapse-borders.md`).

## Feature flags and builds

- Default backend is crossterm; Ratatui re-exports it as `ratatui::crossterm` so apps pin one crossterm version.
- `macros` feature for `row!`/`list!`/`text!`/`line!`/`span!`; `palette` for color conversion utilities; serde is not needed by Ratatui itself — state persistence is your app's job.
- `no_std` targets (embedded, UEFI) drop the default features and supply a custom `Backend`; widget code must use `text`-level APIs (`references/concepts/no-std.md`, site pages `ecosystem/uefi`).

## Testing

- Rendering logic: `Terminal::new(TestBackend::new(width, height))` + `insta::assert_snapshot!(terminal.backend())`; run `cargo insta test --accept` on changes (`references/recipes/testing/snapshots.md`).
- Snapshot at least the empty, selected, filtered, and tiny-viewport states — layout bugs live in the edges.
- For on-screen debugging of state while running, render `Debug` state into a `Paragraph` overlay (`references/recipes/testing/debug-widget-state.md`).
- Keep the real-terminal lifecycle checks from `tui-design` (mode restoration, resize, exit) — `TestBackend` never exercises them.

## CLI arguments (clap)

- Parse args **once in `main` before `init()`/raw mode**: `--help` and `--version` must print to a normal terminal, not an alternate screen. `Args::parse()` exiting early is fine here; use `try_parse()` only if you need cleanup before exit.
- Derive the schema; give every option a `default_value_t` so the TUI runs with zero flags, and expose tuning knobs the app actually uses (tick rate, theme, initial path, log level). Repeatable counts (`-vv`) map to `Verbosity`.
- Layering order: **CLI flag > environment variable > config file > built-in default**. CLI args win, so resolve config *after* parsing (see next section).
- Make `--version` useful: `#[command(version = version())]` where `version()` includes the crate version, a `build.rs`-injected git describe (`env!("MYAPP_GIT_INFO")`), authors, and the resolved config/data directory paths.
- Don't parse `std::env::args()` by hand and don't put clap parsing inside the event loop; a parsed `Args`/`Config` should be plain data owned by the `App` (`references/recipes/apps/cli-arguments.md`).

```rust
use clap::{ArgAction, Parser};

#[derive(Parser, Debug)]
#[command(version = version(), about = "my-tui")]
struct Args {
    /// App tick rate in milliseconds
    #[arg(short, long, default_value_t = 1000)]
    app_tick_rate: u64,
    /// Increase log verbosity (-v, -vv)
    #[arg(short, long, action = ArgAction::Count)]
    verbose: u8,
}

fn main() -> Result<()> {
    let args = Args::parse(); // before terminal init
    initialize_logging(args.verbose)?; // before TUI init
    // ... color_eyre::install(), Tui::new(), run_app(...)
}
```

## Configuration directories

- Never write next to the binary or into the current working directory. Resolve locations with `directories::ProjectDirs::from(qualifier, org, app)`: `config_local_dir()` for settings, `data_local_dir()` for logs/state, `cache_dir()` for regenerable data. This gives XDG paths on Linux, `%LOCALAPPDATA%` on Windows, and `~/Library/...` on macOS without per-OS `cfg`.
- Honour an env override per directory (`MYAPP_CONFIG`, `MYAPP_DATA`) for testing, containers, and power users — check it before `ProjectDirs`.
- `create_dir_all()` before the first write; read config files with defaults when missing (`Option`/`unwrap_or_default`), don't fail startup on a first run.
- Fail loudly (eyre/`color_eyre`) only when no directory can be determined at all; otherwise fall back to a relative `.data` dir and log a warning.
- Print the resolved paths in `--version` so bug reports include them (`references/recipes/apps/config-directories.md`).

```rust
pub fn get_config_dir() -> eyre::Result<PathBuf> {
    if let Ok(s) = std::env::var("MYAPP_CONFIG") {
        return Ok(PathBuf::from(s));
    }
    let dirs = ProjectDirs::from("com", "example", "myapp")
        .ok_or_else(|| eyre::eyre!("no config directory for myapp"))?;
    Ok(dirs.config_local_dir().to_path_buf())
}

pub fn get_data_dir() -> eyre::Result<PathBuf> {
    if let Ok(s) = std::env::var("MYAPP_DATA") {
        return Ok(PathBuf::from(s));
    }
    let dirs = ProjectDirs::from("com", "example", "myapp")
        .ok_or_else(|| eyre::eyre!("no data directory for myapp"))?;
    Ok(dirs.data_local_dir().to_path_buf())
}
```

Replace `com`/`example`/`myapp` with your own qualifier, org, and binary name (reverse-DNS style, e.g. `com.example.myapp`) so two apps can't collide.

## Logging and tracing

- **Never log to stdout/stderr while the TUI owns the terminal.** One `println!`, `dbg!`, or `env_logger` line corrupts the alternate screen. Log to a file in the data dir; use a widget (`tui-logger`) if users need to see logs live.
- `tracing` + `tracing-subscriber` with `EnvFilter`: read `RUST_LOG` first, then `<CRATE_NAME>_LOGLEVEL`, default `<crate>=info`. Reuse the same level for the file layer only — the TUI itself renders no log output.
- File layer settings: `.with_ansi(false)` (no escape codes in the file), `.with_file(true).with_line_number(true).with_target(false)`; `.with_writer(file)`.
- Initialize once, early, **before** entering raw mode/alternate screen; add `tracing_error::ErrorLayer` when using `color_eyre` so panic/error reports carry spans.
- Mention the log path in the panic message/hook so a crashed TUI can be diagnosed from another shell. Instrument `App::update`/`handle_event` with `#[tracing::instrument]` rather than sprinkling `println!`.
- `trace_dbg!` (macro in the recipe) is the `dbg!` replacement: it emits a `tracing` event and still returns the value (`references/recipes/apps/log-with-tracing.md`).

```rust
pub fn initialize_logging(verbosity: u8) -> Result<()> {
    let dir = get_data_dir()?;
    std::fs::create_dir_all(&dir)?;
    let file = std::fs::File::create(dir.join(format!("{}.log", env!("CARGO_PKG_NAME"))))?;
    let default_level = match verbosity {
        0 => "info",
        1 => "debug",
        _ => "trace",
    };
    let filter = std::env::var("RUST_LOG")
        .or_else(|_| std::env::var(format!("{}_LOGLEVEL", env!("CARGO_CRATE_NAME").to_uppercase())))
        .unwrap_or_else(|_| format!("{}={}", env!("CARGO_CRATE_NAME"), default_level));
    let file_layer = tracing_subscriber::fmt::layer()
        .with_ansi(false)
        .with_file(true)
        .with_line_number(true)
        .with_target(false)
        .with_writer(file)
        .with_filter(tracing_subscriber::filter::EnvFilter::builder().parse_lossy(filter));
    tracing_subscriber::registry()
        .with(file_layer)
        .with(tracing_error::ErrorLayer::default())
        .init();
    Ok(())
}
```

## Other app packaging recipes (Ratatui-specific)

- Suspending the TUI for `$EDITOR` (`references/recipes/apps/spawn-vim.md`), release checklist incl. profile `opt-level` tuning (`references/recipes/apps/release-your-app.md`), migration from the old `tui-rs` (`references/recipes/apps/migrate-from-tui-rs.md`).

## Ratatui-specific anti-patterns

| Anti-pattern                                                      | Better action                                                                     |
| ----------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| Drawing from a background task or inside a network callback       | Send a `Msg`/`Action`; the single draw closure renders from state                 |
| Accepting every `Event::Key`                                      | Filter to `KeyEventKind::Press` (Repeat/Release double-fire on Windows)           |
| Re-enabling raw mode / alternate screen on every frame or resize  | Enter once in `init`, restore once in `Drop`/panic hook                           |
| Popup drawn without `Clear`                                       | Render `Clear` over the popup area first, then the popup widget                   |
| Storing pre-built widget structs with `.clone()` per frame        | Build cheap widgets per frame from state, or implement `WidgetRef` for stored ones |
| Manual centering arithmetic `(w - len) / 2`                       | Nested `Layout` with `Fill`/`Length` constraints                                  |
| `unwrap()` on `frame`/terminal calls inside `draw`                | Return the closure's value; surface errors through a status widget or `color_eyre` |
| `println!`/`dbg!`/`eprintln!` logging while the TUI is active     | `tracing` to a file in the data dir (or a `tui-logger` widget)                     |
| Hard-coded `~/.config` / paths beside the binary                  | `ProjectDirs` + env override, `create_dir_all` before writing                     |
| Parsing `std::env::args()` by hand or inside the event loop       | `clap` derive `Args`, parsed once in `main` before terminal init                  |
| Snapshotting only the happy path                                  | Cover empty/filtered/tiny/selected states in TestBackend snapshots                |
