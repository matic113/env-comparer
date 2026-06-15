# envcmp

Compare two `.env` files by pasting them from your clipboard. No files to
specify, no temp files to create — just paste each one and see a unified
diff of what changed, what's missing, and what's new.

## Why

Diffing `.env` files is awkward: they live in different deploys, different
machines, or different projects, and copying them to disk just to compare is
tedious. `envcmp` skips the filesystem entirely — paste both, get the diff.

## Install

```sh
npm link
```

Then run `envcmp` from anywhere. Or just use it locally:

```sh
./envcmp
```

Requires Node.js >= 14. No dependencies.

## Usage

```sh
envcmp
```

You'll be prompted twice:

```
Paste the first .env (just paste, it auto-detects):
> ...

Paste the second .env (just paste, it auto-detects):
> ...
```

Then the diff is printed:

```
--- env (1)
+++ env (2)
- API_KEY=abc123
+ API_KEY=def456
  DB_HOST=localhost
- OLD_SECRET=xyz
+ NEW_SECRET=zzz
```

### Options

| Flag                | Description                                              |
| ------------------- | -------------------------------------------------------- |
| `--show-unchanged`  | Also list keys whose values are identical (hidden by default). |
| `-h`, `--help`      | Show help.                                               |

### Exit codes

- `0` — the two files are identical
- `1` — differences were found

Useful for scripting and checks.

## How pasting works

`envcmp` enables your terminal's **bracketed paste mode**, so it detects
exactly where a paste begins and ends — just paste once and you're done, no
extra keystrokes.

Supported by virtually all modern terminals (iTerm2, Terminal.app,
gnome-terminal, kitty, Alacritty, Windows Terminal, xterm, Warp ). If your terminal
doesn't support it, `envcmp` falls back to sentinel mode: end each paste with
a line containing only `EOF`.

## Output legend

| Prefix | Meaning                                            | Color |
| ------ | -------------------------------------------------- | ----- |
| `-`    | key present in the first file only, or the old value | red   |
| `+`    | key present in the second file only, or the new value | green |
| `  `   | identical key (only with `--show-unchanged`)       | dim   |

Color is shown when outputting to a terminal. Set the `NO_COLOR` environment
variable to disable it.

## Parsing rules

- Blank lines and full-line `#` comments are ignored.
- The split is on the **first** `=`, so values may contain `=`.
- Matching surrounding quotes (`"` or `'`) are stripped.
- Common escape sequences (`\n`, `\t`, `\"`, `\\`) are interpreted inside
  double quotes; single quotes are literal.
- Inline `#` after a value is kept as part of the value.
- Multiline quoted values are supported.

## License

MIT
