## Introduciton
Fastfetch is a high-performance, open-source command-line tool used to display system and hardware information in a visually clean layout—typically alongside an ASCII or image logo of your operating system. It serves as the primary modern successor to Neofetch.

![asset](../Assets/Fastfetch.png)

## Installation

* [scoop](https://scoop.sh/#/apps?q=fastfetch): `scoop install fastfetch`
* [Chocolatey](https://community.chocolatey.org/packages/fastfetch): `choco install fastfetch`
* [winget](https://github.com/microsoft/winget-pkgs/tree/master/manifests/f/Fastfetch-cli/Fastfetch): `winget install fastfetch`

## Setup

* Drop in the [config.jsonc](config.jsonc) in `~/.config/fastfetch` (create a folder if it doesn't exists yet).
* at line 4 & 5 of the config:

```jsonc
    "type": "iterm",
    "source": "~/.config/fastfetch/logo/catppuccin_logo.png",
  ```

point fastfetch to your source image/ascii art with the `source` key. You have to change the type to:

### Image Protocol Types (Real Images)

>These types display actual image files (PNG, JPG, etc.) using specific terminal graphics protocols.

* sixel: Uses the Sixel graphics protocol; offers the widest terminal support (Windows Terminal, foot, WezTerm, mintty, xterm).
*kitty: Uses the Kitty graphics protocol; the only type that supports GIF/APNG animation (kitty, Ghostty, WezTerm).
* kitty-direct: Uses the Kitty protocol but passes the file path directly to the terminal; this is the fastest option (WezTerm, Warp, kitty, Ghostty).
* kitty-icat: Runs the kitten icat utility (requires the kitten binary in PATH; kitty only).
* iterm: Uses the iTerm2 inline image protocol (iTerm2, WezTerm, Konsole).
* chafa: Converts the image to ASCII/Unicode block art using libchafa; works in any terminal (requires build with chafa support).

### File/Text Types (ASCII Art)

> These types load pre-existing text files containing ASCII art.

* file: Loads a .txt file as ASCII art; allows color replacement using index placeholders (e.g., $1).
* file-raw: Loads a binary or pre-converted file as is, without post-processing.
* raw: Prints a pre-converted binary file exactly as stored.

## [FAQ](https://github.com/fastfetch-cli/fastfetch#FAQ)
