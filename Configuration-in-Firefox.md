This section describes how to configure the Firefox browser extension after installation.

**:warning: Please note that the browser extension will not work without the host application being [installed](https://github.com/rosmanov/chrome-bee#host-application).**

## Editor Command

Open extensions (add-ons) tab: `about:addons`. Locate the Bee extension:

[[https://github.com/rosmanov/chrome-bee/blob/master/img/wiki/firefox-addons.png|alt=Extensions Page]]

Open extension options by clicking on "Preferences" button:

[[https://github.com/rosmanov/chrome-bee/blob/master/img/wiki/firefox-prefs.png|alt=Preferences]]

Enter a shell command to open the editor, then close preferences.

### Command Examples

- `gvim -f` opens GUI version of the [**Vim**](https://vim.sourceforge.io/) editor (**gVim**).
- `gvim -f -c 'set ft=markdown'` opens **gVim** and sets `markdown` filetype.
- `gedit +` opens **Gedit** and moves cursor to the last line.

## Keyboard Shortcut

On extension's page (`about:addons`), there is a "gear" (settings) button. Click on that button and choose *"Manage extension shortcuts"*:

[[https://github.com/rosmanov/chrome-bee/blob/master/img/wiki/firefox-manage-shortcuts.png|alt=Manage extension shortcuts]]

Then locate the Bee extension in the list and assign a shortcut, e.g. <code>Ctrl + E</code>.
