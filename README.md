# hyprland-ascii

The Hyprland logo as spinning 3D ASCII art in your terminal. One Python file, no dependencies.

```text
                              #x
                            $OO,  O$,
                         #OOOo,   xOO
                      $OOOO,      o$OO
                    #OOOi,         o@OO
                 #OOOx,             o#OO
                #OOo,                o@Ox
              O$OO,                  oo@Ox
              @OO,                    oo#Ox
             x$Ox                      ooOO,
             $OOo                       x@Ox
             x$OO                       x#OO
             o@OO;                      O@Ox
              o$OO,                    OOOOi
               c#OOo                   O$Ox
                i$OOOc               x@OOo
                  i$OOOOc         o$$OOO,
                    :oOOOOOOOOOOOOOOOx,
                        ,,ioxxOxxc,
```

## Requirements

- Linux (macOS should work too, but is untested)
- Python 3
- A terminal with true color support (or run it with `--no-color`)

## Install

```bash
git clone https://github.com/Shout19/hyprland-ascii.git
cd hyprland-ascii
./hyprland-ascii
```

To run it from anywhere, copy it to a folder in your `PATH`:

```bash
mkdir -p ~/.local/bin
cp hyprland-ascii ~/.local/bin/
```

## Controls

The screen shows only the logo, so here are the keys:

| Key | Action |
| --- | --- |
| `q` / `Esc` | Quit |
| `Space` | Pause and resume |
| `+` / `-` | Spin faster or slower |
| `c` / `C` | Next or previous color theme |
| `1` to `9` | Pick a color theme directly |
| `r` | Switch the character ramp |

## Options

| Option | Description |
| --- | --- |
| `-s`, `--speed SPEED` | Spin speed (default `1.0`) |
| `-t`, `--theme THEME` | Color theme (default `hyprland`) |
| `--no-color` | Characters only, same as `--theme off` |
| `-r`, `--ramp RAMP` | `safe` (default) avoids character pairs that ligature fonts merge, `classic` uses the characters from donut.c |
| `--fps FPS` | Frame rate (default `30`) |
| `--once ANGLE` | Print a single frame at the given angle in degrees and exit |

Example:

```bash
hyprland-ascii --theme border --speed 1.5
```

## Themes

`hyprland`, `border`, `ember`, `ocean`, `matrix`, `synthwave`, `gold`, `ice`, `rainbow`, `off`

The number keys follow this order.

`hyprland` follows the blue to teal gradient of the logo, `border` uses the colors of Hyprland's default window border.

## How it works

The technique is inspired by [donut.c](https://www.a1k0n.net/2011/07/20/donut-math.html) by Andy Sloane. For every terminal character, one ray is cast into the scene. The logo is a 2D distance field (the outline of a drop with a slot at the top) extruded into a flat 3D shape. The light on the surface decides which character and color you see.

## See also

[claude-ascii](https://github.com/Shout19/claude-ascii), the same thing with the Claude logo.

## License

[MIT](LICENSE)

This is an unofficial fan project. It is not affiliated with or endorsed by the Hyprland project. The Hyprland name and logo belong to their respective owners.
