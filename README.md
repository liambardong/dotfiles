# Dotfiles

My personal configuration files for neovim and Rex.

## Contents

- `nvim/` - Neovim configuration (LazyVim)
- `rex/` - Rex terminal configuration (`init.lua`: keybindings)
- `.zshrc` - zsh configuration (machine-specific bits go in `~/.zshrc.local`)
- `set-theme` - switches Neovim and Rex to a theme family, e.g. `set-theme tokyonight`

## Rex setup

`install.sh` links `rex/init.lua` to `~/.config/rex/init.lua`. Run
`rex config reload` after editing it (or start a new Rex session).

### Keybindings

Prefix is `ctrl+b` (tmux style); press it twice to send a literal `ctrl+b` to
the terminal.

| Keys | Action |
| --- | --- |
| `ctrl+b` then `h` / `j` / `k` / `l` | Focus pane left / down / up / right (nvim movement) |
| `ctrl+b` then `H` / `J` / `K` / `L` | Move focused pane left / down / up / right |
| `ctrl+b` then `v` | Split right (vertical), like nvim `:vsplit` |
| `ctrl+b` then `-` | Split down (horizontal), like nvim `:split` |
| `ctrl+b` then `%` / `"` | tmux aliases for the two splits |
| `ctrl+b` then `x` / `z` / `=` | Close pane / zoom pane / balance splits |
| `ctrl+b` then `[` / `]` | Copy mode / paste |
| `ctrl+b` then `c` / `n` / `p` | New tab / next tab / previous tab |
| `ctrl+b` then `r` | Resize mode (`h`/`j`/`k`/`l`, `shift` for bigger steps, `esc` to exit) |

Rex's Ghostty-style split defaults remain active: `cmd+d` splits right,
`shift+cmd+d` splits down, and `shift+cmd+left` / `shift+cmd+up` split left / up.

### Appearance

Themes, transparency, and cursor shaders are Rex.app settings (stored in
`com.superlogical.rex`), not `init.lua`:

- **Color scheme**: Auto (follows system light/dark appearance) in Settings > Interface > Appearance.
- **Window transparency**: on in Settings > Interface > Override Window Appearance (replaces Ghostty's `background-opacity = 0.8`).
- **Themes**: choose light/dark palettes in Settings > Themes, or import Ghostty themes (e.g. Atom One Light / Atom One Dark) with Settings > Themes > Import Theme. `set-theme` switches Rex's light/dark palettes when Remote Control is enabled (Settings > General); edit the Rex palette names in `set-theme` after importing themes.
- **Cursor**: shaders enabled with the `Comet` or `Warp` shader in Settings > Terminal > Cursor (replaces Ghostty's `cursor_tail.glsl`; cursor color follows the theme). With Remote Control on, these can also be set from the CLI:
  ```bash
  rex do client.setting.terminal.cursor.shaders value=true
  rex do client.setting.terminal.cursor.shader value=comet
  ```

## Installation

### On a new machine

1. Clone this repository:
   ```bash
   git clone git@github.com:liambardong/dotfiles.git ~/dotfiles
   ```

2. Run the install script:
   ```bash
   cd ~/dotfiles
   chmod +x install.sh
   ./install.sh
   ```

The script will backup any existing configs (adding `.backup` suffix) and create symlinks.

## Syncing changes

### After making changes on one machine:
```bash
cd ~/dotfiles
git add -A
git commit -m "Update configs"
git push
```

### To pull changes on another machine:
```bash
cd ~/dotfiles
git pull
```

Changes take effect immediately since configs are symlinked.
