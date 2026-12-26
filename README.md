# sted — Simple Terminal EDitor

**sted** is a small, modal terminal text editor written in Rust. It started as a
re-implementation of the [`hecto`](https://philippflenker.com/hecto/) tutorial by
[Philipp Flenker](https://github.com/pflenker) — a Rust remake of antirez' *kilo*,
in the spirit of Paige Ruten's C tutorial — and has grown beyond the tutorial with
its own features: live search with match navigation, a save-as prompt, unsaved-change
protection, and a syntax-highlighting layer with per-language rules.

The whole editor is about 12,000 lines of Rust (including tests) and depends on
only three crates: `crossterm`, `unicode-segmentation`, and `unicode-width`.

## Features

- **Editing** — insert characters and tabs, Enter, Backspace, and Delete, with a
  text buffer that is grapheme-cluster aware (unicode-safe)
- **Navigation** — arrow keys, Page Up/Down, Home, and End, with live scrolling
  as the caret moves off screen
- **Save** — `Ctrl-S` writes the file; brand-new documents get a *Save as*
  prompt on the command bar
- **Search** — `Ctrl-F` opens a search prompt that highlights all matches and
  lets you jump between them with the arrow keys (wrapping from the bottom of
  the file back to the top)
- **Quit protection** — `Ctrl-Q` asks for confirmation on the message bar when
  the buffer has unsaved changes
- **Syntax highlighting** — file type is detected from the file extension; Rust
  files get keywords, common std types, numbers (int, float, hex/binary/octal,
  with `_` separators), character and lifetime literals, string literals, and
  single- and multi-line comments
- **Status bar** — shows the detected file type and your position (`line/total`)
- **Message bar** — reports errors and confirmations, and expires on its own

## Running it

You need a Rust toolchain ([rustup](https://rustup.rs)) with edition 2024
support (Rust 1.85+).

```sh
# clone and run
git clone https://github.com/awang9999/sted
cd sted
cargo run

# or build an optimized binary first
cargo build --release
./target/release/sted
```

sted launches into an empty document. Type to insert text, `Ctrl-S` to save
(which prompts for a file name if the document has none), and `Ctrl-Q` to quit.

sted takes no command-line arguments — it starts with an empty document. The
`testdata/` directory includes `styling_demo.rs`, a file you can open to
visually check every syntax-highlighting rule.


## Development

```sh
cargo test          # unit tests for the buffer, styling, prompts, and editor loop
cargo clippy        # the crate is written against clippy::pedantic
```

`testdata/` contains text fixtures (unicode graphemes, whitespace, Rust code
snippets) used by the round-trip and styling tests.

## Credit

This project is based on the **hecto** tutorial, *"Build Your Own Text Editor in
Rust"* by **Philipp Flenker**:

- Tutorial: <https://philippflenker.com/hecto/>
- Tutorial repository: <https://github.com/pflenker/hecto-tutorial>

hecto itself is a Rust re-implementation of antirez' [kilo](https://github.com/antirez/kilo),
which follows Paige Ruten's tutorial for building a text editor in C.

## License

MIT — see [LICENSE](LICENSE).
