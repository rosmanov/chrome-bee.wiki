This section describes how to configure the Firefox browser extension after installation.

**:warning: Please note that the browser extension will not work without the host application being [installed](https://github.com/rosmanov/chrome-bee#host-application).**

## Editor Command

Open extensions (add-ons) tab: `about:addons`. Locate the Bee extension:

[[https://github.com/rosmanov/chrome-bee/blob/master/img/wiki/firefox-addons.png|alt=Extensions Page]]

Open extension options by clicking on "Preferences" button:

[[https://github.com/rosmanov/chrome-bee/blob/master/img/wiki/firefox-prefs.png|alt=Preferences]]

Enter a shell command to open the editor, then close preferences.

### No-Fork / Wait Flag

:warning: **The editor command must not fork** (i.e., must not detach and return immediately). Bee waits for the editor process to exit before reading the updated text back into the browser. If the editor forks into the background, Bee reads the file before any edits are saved.

Most GUI editors require an extra flag to stay in the foreground. Terminal editors (Vim, Neovim, Nano, Helix, Micro, etc.) do not fork and work without any extra flag.

| Editor | Command |
|--------|---------|
| GVim | `gvim -f` (or `gvim --nofork`) |
| Neovim Qt           | `nvim-qt --nofork`                                          |
| Sublime Text | `subl --wait` (or `/usr/bin/subl --wait`) |
| VS Code | `code --wait` |
| VSCodium | `codium --wait` |
| Kate | `kate --block` |
| Geany | `geany --new-instance` |
| Emacs (client) | `emacsclient -c` |
| Atom *(deprecated)* | `atom --wait` |
| TextEdit (macOS) | `open -W -a TextEdit` |
| Notepad++ (Windows) | `notepad++` *(waits only when no instance is already open)* |

### Command Examples

- `gvim -f` opens GUI version of the [**Vim**](https://vim.sourceforge.io/) editor (**gVim**).
- `gvim -f -c 'set ft=markdown'` opens **gVim** and sets `markdown` filetype.
- `gedit +` opens **Gedit** and moves cursor to the last line.

## Keyboard Shortcut

On extension's page (`about:addons`), there is a "gear" (settings) button. Click on that button and choose *"Manage extension shortcuts"*:

[[https://github.com/rosmanov/chrome-bee/blob/master/img/wiki/firefox-manage-shortcuts.png|alt=Manage extension shortcuts]]

Then locate the Bee extension in the list and assign a shortcut, e.g. <code>Ctrl + E</code>.
