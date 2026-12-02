# AGENTS.md

display_width gives the terminal cells (0, 1 or 2 per cluster) that code
points, UTF-8 bytes and text take: Unicode 18.0.0 tables, UAX #29 grapheme
clusters and kitty's algorithm for splitting text into cells. Escape
sequences take no cells. Nothing allocates. `README.md` has the full usage.

## Install and require

```yaml
dependencies:
  display_width:
    github: shpeckman/display_width
```

```crystal
require "display_width"
```

Crystal >= 1.21, no dependencies. Namespace `DisplayWidth`.

## API

| Call                                                     | Returns                                                                 |
|----------------------------------------------------------|-------------------------------------------------------------------------|
| `DisplayWidth.of(codepoint)`                             | cells of one `Char`, `Int32` or `UInt32` on its own                     |
| `DisplayWidth.of(text)`                                  | cells of a `String`, `Bytes` or `Enumerable` of code points             |
| `DisplayWidth.each_cluster(text) { \|offset, size, width\| }` | every cluster; bytes for `String`/`Bytes`, code points otherwise   |
| `DisplayWidth.fit(text, cells)`                          | `{bytes, width}` of the longest start that fits                         |
| `DisplayWidth.truncate(text, cells, tail = "…")`         | `String` cut to `cells`; `IO` overload writes instead                   |
| `DisplayWidth.pad(text, cells, align = :left)`           | `String` padded with spaces; `:left`, `:right`, `:center`; `IO` overload |
| `DisplayWidth.offset_at(text, column)`                   | byte offset of the cluster covering `column`                            |
| `DisplayWidth.column(text, from = 0, tab = 8)`           | column after one line of `text`, tabs expanded                          |
| `DisplayWidth::Stream`                                   | `write`/`advance`/`flush` for text arriving in chunks                   |
| `DisplayWidth::Placer`                                   | `put` one code point at a time, for terminal emulators                  |
| `DisplayWidth.props(codepoint)`, `Policy#cells(props)`   | `Props` and cells of a code point, for fast paths                       |
| `DisplayWidth::UNICODE_VERSION`                          | `"18.0.0"`                                                              |

## Configuration

Every method takes a `DisplayWidth::Policy` as its last argument, default
`Policy.new`:

- `ambiguous: 1` — cells of East Asian Ambiguous code points; `2` for CJK terminals.
- `graphemes: true` — kitty's algorithm (mode 2027); `false` places every code point with a width in its own cell.
- `escapes: true` — escape sequences take no cells; `false` makes ESC a C0 control and the rest text.

## Errors

- `Policy.new` raises `ArgumentError` unless `ambiguous` is 1 or 2.
- `column` raises `ArgumentError` when `tab` < 1.
- Nothing else raises. Ill-formed UTF-8 counts as U+FFFD per maximal subpart.

## Gotchas

- `of`, `fit`, `truncate`, `pad` and `offset_at` count a tab (and every C0
  control) as 0 cells; only `column` expands tabs.
- A code point's width ignores clusters: `of('\u{263A}')` is 1,
  `of("\u{263A}\u{FE0F}")` is 2. Measure sequences, not code points one by one.
- `fit` and `truncate` leave out a wide cluster that does not fit, so the
  result can be one cell short.
- `truncate` and `pad` return `text` itself when it fits.
- `Stream` and `Placer` are structs: a copy (argument, block parameter,
  getter result) carries on apart from the original. Keep them in a local or
  instance variable.
- `Stream#flush` ends the text; without it the last cluster is never yielded
  by `write`.
- `Stream#advance` can return -1: a later code point (VS15) narrowed a cell.
- `Placer` knows nothing of escape sequences or cursor moves: call `reset`
  where the open cell stops being the one before the cursor. A `Start` or
  `Join` with `width` 0 means no cell: drop the code point.
- `Placer#plain!` is valid only while `Placer#plain?` and for a code point
  whose `Props#plain?` holds, is not `Props#invalid?`, and takes 1 or 2 cells.
- Cursor movement caused by escape sequences is not tracked: measure the
  text between cursor moves. Malformed or oversized (> 256 KiB) sequences can
  measure differently in kitty.

## Internal API

The `:nodoc:` items (`Segmenter`, `Break`, `Conjunct`, `Cells`,
`Props.pack`, `Props.new`, `Props#bits`) serve this shard's own specs and
table generator. No other project should use them.
