# Hermes Gruvbox Skins

Two Gruvbox Dark skins for [Hermes Agent](https://github.com/NousResearch/hermes-agent), using the [Lospec Gruvbox Dark palette](https://lospec.com/palette-list/gruvbox-dark).

## Skins

### `gruvbox-dark`

A TARS-flavored Gruvbox Dark skin with custom branding, prompt glyphs, tool icons, spinner language, banner art, and a compact warm/calm terminal feel.

![Gruvbox Dark actual TUI capture](assets/gruvbox-dark-tui.svg)

### `gruvbox-dark-hermes`

A community-friendly Gruvbox Dark colorway for the original Hermes skin. It intentionally changes **only color tokens** and inherits the default Hermes structure: branding, logo, hero art, prompt symbol, tool prefix, spinner, and tool glyphs.

![Gruvbox Dark Hermes actual TUI capture](assets/gruvbox-dark-hermes-tui.svg)

## Install

Copy the YAML files into your Hermes skins directory:

```bash
mkdir -p ~/.hermes/skins
cp skins/*.yaml ~/.hermes/skins/
```

If you use a Hermes profile, copy them into that profile's skin directory instead:

```bash
mkdir -p ~/.hermes/profiles/<profile-name>/skins
cp skins/*.yaml ~/.hermes/profiles/<profile-name>/skins/
```

## Activate

Inside Hermes:

```text
/skin gruvbox-dark
```

or:

```text
/skin gruvbox-dark-hermes
```

To make one persistent:

```bash
hermes config set display.skin gruvbox-dark
# or
hermes config set display.skin gruvbox-dark-hermes
```

For a profile:

```bash
HERMES_HOME=~/.hermes/profiles/<profile-name> hermes config set display.skin gruvbox-dark-hermes
```

## Files

```text
skins/
  gruvbox-dark.yaml
  gruvbox-dark-hermes.yaml
previews/
  gruvbox-dark-preview.html
  gruvbox-dark-hermes-preview.html
assets/
  gruvbox-dark-tui.svg
  gruvbox-dark-hermes-tui.svg
  gruvbox-dark-tui.cast
  gruvbox-dark-hermes-tui.cast
  gruvbox-dark-preview.svg
  gruvbox-dark-hermes-preview.svg
```

## Preview notes

- `*-tui.svg` files are SVG captures generated from terminal ANSI/asciicast output, using the real Hermes TUI banner/session panel components.
- `*.cast` files are the asciinema-style source captures used to generate those SVGs.
- `*-preview.svg` and `previews/*.html` are static design/browser previews for easier inspection outside a terminal.

## Notes

- `gruvbox-dark` is the more opinionated/TARS-styled variant.
- `gruvbox-dark-hermes` is the safer community variant because it preserves the original Hermes skin structure and changes colors only.

## Palette credit

Gruvbox was originally created by [morhetz](https://github.com/morhetz/gruvbox). Palette values here are taken from the [Lospec Gruvbox Dark palette listing](https://lospec.com/palette-list/gruvbox-dark).

## License

MIT. See [LICENSE](LICENSE).
