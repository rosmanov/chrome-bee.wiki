This section describes how to configure the browser extension after installation.

# Chrome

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

# Firefox 57+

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
