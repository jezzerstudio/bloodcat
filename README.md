# bloodcat

A tiny [bat](https://github.com/sharkdp/bat) clone written in
[Blood](https://blood-lang.org/), the pre-alpha systems language from Anomaly
(the OpenCode team). Built on 2026-12-30 against **Blood 0.0.28**. Blood is
early pre-alpha with no backward compatibility, so expect this code to need
changes as the language moves.

## Usage

```
bloodcat [OPTIONS] [FILE...]

  -n              toggle line numbers (default: on)
      --number    line numbers on; --no-number turns them off
  -p, --plain     plain output: no header, numbers, or highlighting
      --color=WHEN  auto (default), always, or never
  -h, --help      this help
  -V, --version   version
```

```sh
bloodcat src/main.rs
bloodcat -n notes.txt          # header, no line numbers
bloodcat --plain file.txt      # byte-exact, like cat
cat file.py | bloodcat         # stdin, header shows <stdin>
```

Each file gets a `── name ──` header and a line-number gutter sized to the
file. With no `FILE` (or `FILE` = `-`) it reads standard input. Multiple
files print back to back, separated by a blank line; a file that cannot be
read is reported on stderr and the rest still print. Exit code is 0 on
success, 1 if any file could not be read, 2 on a usage error.

Note `-n` here *toggles* (numbers are on by default, unlike `cat`), so
`-n -n` turns them back on; `--number` / `--no-number` set them outright.

## Highlighting

Highlighting is real, not hand-rolled: it uses Blood's first-party
**`pkg/syntax`** lexer (pinned in `package.lock`), mapping its tones —
keyword, string, comment, number, type, function, constant, property — to a
fixed ANSI palette. The language is picked by file extension; the lexer
covers Blood, Rust, Swift, Kotlin, TypeScript/JavaScript, Python, Shell,
JSON, C, SQL, YAML/TOML, and Diff. Unknown extensions and stdin fall back to
its `generic` mode (common keywords, quoted strings, `//` and `#` comments);
`.txt`, `.md`, and `.log` stay plain.

Color is on only when stdout is a TTY (`std.sys.ColorMode`), or with
`--color=always`. `--plain` never colors and passes bytes through exactly.

## Build

```sh
# install Blood first: https://blood-lang.org/
blood check
blood test    # 6 tests: gutter, plain passthrough, highlight tones, hints
blood build   # produces ./bloodcat (about 306 KB on Linux x86-64)
```

The first build fetches the `syntax` dependency at the Blood v0.0.28 tag;
after that it is cached.

## Honest limits

This is a mini clone, not a bat replacement:

- No pager, themes, config file, line ranges, or git integration.
- Language detection is extension-only: no shebang or content sniffing, and
  stdin always gets the generic lexer.
- Whole files are read into memory; output is built per file, not streamed.
- Decorated output normalizes line endings (CRLF becomes LF) and adds a
  trailing newline if the file lacks one. `--plain` does neither.
- Binary and non-UTF-8 content is not sanitized or shown as escapes; such
  lines pass through raw and unhighlighted. Don't `bloodcat` a binary into
  your terminal.
- One fixed color palette, no truecolor, no background grid like bat's.

What it does prove: a useful CLI with a real syntax lexer, typed effects,
and tests compiles to a ~306 KB binary with no `unsafe` anywhere (Blood
doesn't have any), in a language that was days old when this was written.

## License

MIT
