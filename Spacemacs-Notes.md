
## Spacemacs Gotchas

### Vim commands stop working.
Spacemacs toggles to "emacs mode" when `C-z` is pressed. I am used to putting Vim in the background with `Ctrl-z` to run shell commands so I was randomly losing control. Whenever the bottom left corner of the status bar turns blue "emacs mode" is enabled. To switch back to `evil-mode` just pre `C-z`.


## Mnemonic key bindings
Keybindings I commonly use broken in to Mnemonic Namespaces (where possible).

### Buffer
| base                      | `SPC b`       |
| ------------------------- |:-------------:|
| Close buffer              | `SPC b d`     |

### Text
| no base                   |                | Note |
| ------------------------- |:-------------: | ---- |
| Comment out line (toggle) | `SPC c l`      |
| Del trailing whitespace   | `SPC x d w`    | This removes trailing spaces at the end of lines and any empty lines at the end of a buffer.
| Align text                | `SPC x a`      | This brings up a list of characters you can align text based on. For instance to align a markdown table's column pipes you could do `SPC x a |`
| Sort text                 | `SPC x l s`    | If no text selected operates on entire buffer.
| Uniquify text             | `SPC x l s`    | If no text selected operates on entire buffer.
| Move to line w/ avy-line  | `SPC l`        | This adds unique char(s) on each line so you can jump to the line you want by hitting whatever char represents the line you're interested in.
| Search & replace string   | `SPC p R`      | This will search for a string within a project and allow you to replace instances of it interactively.
| Search & replace regex    | `SPC p %`      | This will search for a regex pattern within a project and allow you to replace instances of it interactively.

_**NOTE:** To open list of search and replace buffers use `C-c C-e`_

### Toggle
| base                      | `SPC t`       |
| ------------------------- |:-------------:|
| Wrap text                 | `SPC t l`     |
| Line numbers              | `SPC t n`     |
| Show whitespace chars     | `SPC t w`     |

### File
| base                      | `SPC f`       |
| ------------------------- |:-------------:|
| Save file                 | `SPC f s`     |
| Copy file                 | `SPC f c`     |
| Toggle Neotree            | `SPC f t`     |
_NOTE: Neotree is an emacs clone of Vim's NERD Tree plugin that allows you to visually explore the file-system._

| spacemacs dotfile         | `SPC f e`     |
| ------------------------- |:-------------:|
| Open dotfile              | `SPC f e d`   |
| Reload dotfile            | `SPC f e R`   |

### Window
| base                      | `SPC w`       | Notes |
| ------------------------- |:-------------:| ----- |
| Close current window      | `SPC w c`     |
| Navigate ace-windows      | `SPC w SPC`   | This allows you to move to a window by pressing a single character. This is like the `avy line`
| Move to window on left    | `SPC w h`     | evil-window-left
| Move to window below      | `SPC w j`     | evil-window-down
| Move to window above      | `SPC w k`     | evil-window-up
| Move to window on right   | `SPC w l`     | evil-window-right

### Major Modes
| base                      | `SPC m`       |
| ------------------------- |:-------------:|
| List major mode keybinds  | `SPC m ?`     |
| Helm switch major mode    | `SPC h M`     |

#### Clojure
Clojure major mode is trigger for the following file extensions: `.clj`, `.cljs`, `.cljc`

The official spacemacs clojure docs: [Spacemacs CIDER](https://github.com/syl20bnr/spacemacs/tree/master/layers/%2Blang/clojure)

| cider                       | `SPC m s`     | Notes |
| --------------------------- |:-------------:| ----- |
| cider-jack-in               | `SPC m s i`   | Launch a nREPL server and client from Emacs
| cider-connect               | `SPC m s c`   | Connect to a running nREPL server
| cider-quit                  | `SPC m s q`   | Close current nREPL connection
| cider-switch-to-repl-buffer | `SPC m s s`   | The same `SPC m s s` keybinding from within the repl buffer moves you to the clojure buffer you entered the repl from.
| cider-send-ns-form-to-repl  | `SPC m s n`   | Switch the namespace of the REPL buffer to the namespace of the current buffer. (To gain focus on the repl after afterwards you can capitalize the "n" to `SPC m s N`)
| cider-load-buffer  | `SPC m s b`   | Load (eval) the current buffer. (To gain focus on the repl after afterwards you can capitalize the "b" to `SPC m s B`)
