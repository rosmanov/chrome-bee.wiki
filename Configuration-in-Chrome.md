This section describes how to configure the Chrome browser extension after installation.

**:warning: Please note that the browser extension will not work without the host application being [installed](https://github.com/rosmanov/chrome-bee#host-application).**

## Demo

[Youtube video](https://youtu.be/c525kDIYws0)

## Keyboard Shortcut

Open **Keyboard Shortcuts for Extensions and Apps** window in one of the following ways:
- copy `chrome://extensions/configureCommands` URI, paste it into the address bar, and press <kbd>Enter</kbd>; otherwise,
- open *Settings - More Tools - Extensions* and click on *Keyboard Shortcuts* button at the bottom of the "Extensions" page:

[[https://github.com/rosmanov/chrome-bee/blob/master/img/wiki/chrome-keyboard-shortcuts.png|alt=Keyboard Shortcuts Window]]

Locate the "Browser's external editor" section and click on the input box next to the "Open external editor" label. Type a shortcut, then click on "OK" button.

## Editor Command

Open extensions tab: `chrome://extensions/`. Locate the Bee extension:

[[https://github.com/rosmanov/chrome-bee/blob/master/img/wiki/chrome-extensions-tab.png|alt=Extensions Page]]

Open extension options by clicking on the "Options" button:

[[https://github.com/rosmanov/chrome-bee/blob/master/img/wiki/chrome-options.png|alt=Options]]

Enter a shell command to open the editor, then close the popup window.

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

