# Neovim Configuration Setup

This document describes the Neovim configuration in this directory, including
its architecture, dependencies, built-in features, custom Lua modules, and key
mappings.

## Configuration Summary

| Property | Value |
| --- | --- |
| Configuration root | `~/.config/nvim` |
| Entry point | `init.lua` |
| Neovim version observed | `0.12.4` |
| Plugin manager | None |
| Third-party Neovim plugins | None |
| Leader key | Space |
| Colorscheme | `catppuccin` from the Neovim runtime |
| File explorer | Built-in Netrw |
| File picker | Custom Lua implementation |
| LSP client | Native `vim.lsp` |
| Completion | Native `vim.lsp.completion` |
| Diagnostics | Native `vim.diagnostic` |
| Statusline | Custom Lua implementation |
| Formatting | Custom save autocmd using external commands or LSP |

## Plugins

This configuration does not use a plugin manager or any third-party Neovim
plugins. There is no Lazy, Packer, Mason, Telescope, Oil, Lualine, completion
plugin, or formatting plugin configuration.

Features that are commonly provided by plugins are instead built from:

- Neovim's built-in Lua APIs
- Neovim's native LSP, completion, and diagnostic clients
- Built-in Netrw
- Custom Lua modules
- External command-line tools

### Important Naming Clarification

`lua/oil.lua` is not the `stevearc/oil.nvim` plugin. It is a custom file picker
implemented directly with Neovim buffers, floating windows, keymaps, and
autocmds.

`lua/backupoil` is an older custom picker implementation. It is not loaded by
`init.lua` and therefore is not active.

## Startup Flow

Neovim starts with `init.lua`. It sets Space as the leader key and loads the
configuration modules in this order:

```lua
vim.g.mapleader = " "

require("autocmd")
require("options")
require("keymaps")
require("oil")
require("lsp")
require("netrw")
require("statusline")
require("format")
```

Lua modules requested with `require("name")` are loaded from
`lua/name.lua`.

## File Layout

| File | Purpose |
| --- | --- |
| `init.lua` | Sets the leader key and loads all active modules |
| `lua/options.lua` | General editor options and colorscheme |
| `lua/keymaps.lua` | Global editing, buffer, and window mappings |
| `lua/autocmd.lua` | Automatic behavior for saves, yanks, resizing, and filetypes |
| `lua/oil.lua` | Custom picker for files, recent files, buffers, and search |
| `lua/lsp.lua` | Enables LSP servers, completion, diagnostics, and LSP mappings |
| `lua/netrw.lua` | Configures and toggles the built-in file explorer |
| `lua/statusline.lua` | Builds the active and inactive statuslines |
| `lua/format.lua` | Runs formatters before files are saved |
| `lsp/lua_ls.lua` | Native LSP configuration for Lua |
| `lsp/tsgo.lua` | Native LSP configuration for JavaScript and TypeScript |
| `lua/backupoil` | Inactive older picker implementation |

## Built-In and Custom Components

| Feature | Type | Implementation |
| --- | --- | --- |
| Colorscheme | Neovim runtime | `catppuccin` |
| File explorer | Built-in | Netrw |
| File picker | Custom Lua | Floating windows and `fd` |
| Text search | Custom Lua and CLI | Quickfix list and `rg` |
| Language servers | Native Neovim and CLI | `vim.lsp`, `lua-language-server`, and `tsgo` |
| Completion | Native Neovim | `vim.lsp.completion` |
| Diagnostics | Native Neovim | `vim.diagnostic` |
| Statusline | Custom Lua | Statusline expressions and autocmds |
| Formatting | Custom Lua and CLI | `stylua`, `oxfmt`, or LSP fallback |
| Git information | Custom Lua and CLI | Buffer-local values populated with `git` |

## Editor Options

`lua/options.lua` defines the core editing behavior.

Notable settings include:

- Absolute and relative line numbers
- Cursor-line highlighting
- No visual line wrapping by default
- Ten lines or columns of scroll context
- Two-space indentation with spaces instead of tabs
- Smart case-sensitive searching
- Permanent sign column
- A column guide at 100 characters
- System clipboard integration through `unnamedplus`
- Horizontal splits below and vertical splits to the right
- No swap, backup, write-backup, or persistent undo files
- Popup completion with no item selected automatically
- The `catppuccin` colorscheme

The colorscheme is supplied by the installed Neovim runtime at:

```text
/opt/homebrew/share/nvim/runtime/colors/catppuccin.vim
```

It is not installed as the `catppuccin/nvim` plugin.

## General Key Mappings

The global leader and local leader are both Space.

### Navigation and Editing

| Mapping | Mode | Action |
| --- | --- | --- |
| `n` | Normal | Go to the next search result and center it |
| `N` | Normal | Go to the previous search result and center it |
| `Ctrl-d` | Normal | Move half a page down and center the cursor |
| `Ctrl-u` | Normal | Move half a page up and center the cursor |
| `x` | Normal/Visual | Delete without overwriting the default register |
| `p` | Visual | Paste without replacing the yank register |
| `J` | Visual | Move selected text down |
| `K` | Visual | Move selected text up |
| `<` | Visual | Indent left and preserve the selection |
| `>` | Visual | Indent right and preserve the selection |

### Buffers and Windows

| Mapping | Action |
| --- | --- |
| `Tab` | Open the next buffer |
| `Shift-Tab` | Open the previous buffer |
| `<leader>x` | Force-delete the current buffer |
| `<leader>b` | Create an empty buffer |
| `sh` | Create a horizontal split |
| `sv` | Create a vertical split |
| `Ctrl-h` | Focus the window to the left |
| `Ctrl-j` | Focus the window below |
| `Ctrl-k` | Focus the window above |
| `Ctrl-l` | Focus the window to the right |

## Custom File Picker

`lua/oil.lua` implements a picker with three floating windows:

- A search input
- A selectable results list
- A text preview

The picker uses `vim.fn.matchfuzzy()` for in-memory filtering. It previews up
to 500 lines, detects binary files, assigns a filetype for syntax highlighting,
and recognizes extensionless shell scripts from their shebang.

### Picker Mappings

| Mapping | Action |
| --- | --- |
| `ff` | Find files beneath the current directory |
| `fF` | Find files across selected directories under `$HOME` |
| `fr` | Open a recent file |
| `fb` | Select an open buffer |
| `fg` | Search file contents with Ripgrep |

While using the picker:

| Mapping | Context | Action |
| --- | --- | --- |
| `Enter` | Search input | Move focus to the results |
| `Escape` | Search input | Move focus to the results |
| `Down` | Search input | Move to the results and advance one item |
| `/` | Results | Return to the search input |
| `Enter` | Results | Open the selected file or buffer |
| `Escape` or `q` | Results | Close the picker |
| `Ctrl-d` | Search/results | Scroll the preview down |
| `Ctrl-u` | Search/results | Scroll the preview up |

### Local File Search

`ff` runs `fd` beneath the current working directory. It includes hidden files
and excludes:

```text
.git
node_modules
.cache
build
```

### Global File Search

`fF` searches the following directories when they exist:

```text
~/Downloads
~/.config
~/bin
~/Documents
~/scripts
~/dotfiles
```

Duplicate absolute paths are removed before the picker opens.

### Text Search

`fg` asks for a search string and runs `rg --vimgrep` in the current directory.
Results are parsed into Neovim's quickfix list and displayed with `copen`.

## Netrw File Explorer

`lua/netrw.lua` configures Neovim's built-in Netrw explorer:

- Tree-style listing
- Hidden banner
- Width of 25 columns
- Files open in the previous editing window
- Alternate-file tracking remains correct

The explorer mapping is:

| Mapping | Action |
| --- | --- |
| `<leader>fe` | Toggle a 25-column vertical Netrw window on the right |

Inside Netrw, `%` is overridden to create a file or directory in the current
Netrw directory and open a new file in the previous editing window.

## Language Server Protocol

`lua/lsp.lua` enables two servers with Neovim's native LSP configuration API:

```lua
vim.lsp.enable({ "lua_ls", "tsgo" })
```

Neovim discovers each server's configuration from `lsp/<server>.lua` on the
runtime path.

Diagnostics are displayed as virtual text. When an attached server supports
`textDocument/completion`, native completion is enabled with automatic
triggering:

```lua
vim.lsp.completion.enable(true, client.id, ev.buf, {
  autotrigger = true,
})
```

### Lua Language Server

`lsp/lua_ls.lua`:

- Runs `lua-language-server`
- Attaches to Lua files
- Uses LuaJIT because Neovim embeds LuaJIT
- Adds Neovim's runtime files to the server workspace
- Disables third-party library prompts

### TypeScript Go Language Server

`lsp/tsgo.lua`:

- Runs the experimental TypeScript native-preview language server
- Attaches to JavaScript, JSX, TypeScript, and TSX files
- Prefers a project-local `node_modules/.bin/tsgo`
- Falls back to the `tsgo` executable on `$PATH`
- Detects project roots from package-manager lockfiles or Git
- Avoids attaching when a nearer Deno configuration applies
- Enables TypeScript parameter, type, variable, property, return-type, and enum
  inlay-hint settings

### LSP Key Mappings

These mappings are buffer-local and are created when an LSP client attaches:

| Mapping | Action |
| --- | --- |
| `gt` | Go to type definition |
| `gd` | Go to definition |
| `gD` | Go to declaration |
| `gr` | Show references |
| `gi` | Go to implementation |
| `K` | Show hover documentation |
| `<leader>rn` | Rename a symbol |
| `<leader>ca` | Show code actions |
| `<leader>d` | Open diagnostics in a floating window |
| `ss` | Show document symbols |
| `<leader>sS` | Prompt for and search workspace symbols |

## Formatting

`lua/format.lua` formats buffers synchronously during `BufWritePre`, before the
file is written.

### External Formatter Mapping

| Filetype | Command |
| --- | --- |
| Lua | `stylua -` |
| JavaScript/JSX | `oxfmt --stdin-filepath <buffer-path>` |
| TypeScript/TSX | `oxfmt --stdin-filepath <buffer-path>` |
| JSON/JSONC | `oxfmt --stdin-filepath <buffer-path>` |
| HTML | `oxfmt --stdin-filepath <buffer-path>` |
| CSS/SCSS | `oxfmt --stdin-filepath <buffer-path>` |
| Markdown | `oxfmt --stdin-filepath <buffer-path>` |
| YAML | `oxfmt --stdin-filepath <buffer-path>` |
| TOML | `oxfmt --stdin-filepath <buffer-path>` |

For mapped filetypes, the buffer is sent to the formatter over standard input.
When the formatter exits successfully, its standard output replaces the buffer.

For an unmapped filetype, the configuration asks attached LSP clients whether
they support `textDocument/formatting` and uses the first client that does.

## Autocommands

`lua/autocmd.lua` provides the following automatic behavior:

| Event | Behavior |
| --- | --- |
| `BufEnter` | Prevent automatic comment continuation with `r` and `o` |
| `BufWritePre` | Remove trailing whitespace |
| `BufWritePre` | Create missing parent directories before saving |
| `TextYankPost` | Briefly highlight yanked text |
| `VimResized` | Rebalance split sizes |
| Selected utility filetypes | Map `q` to close the window |
| Markdown, text, and Git commits | Enable wrapping, line breaks, and spelling |

The utility filetypes closed with `q` are `help`, `man`, `lspinfo`, and
`checkhealth`.

## Statusline

`lua/statusline.lua` implements separate active and inactive statuslines.

The active statusline displays:

- Current mode
- Git branch, when available
- File path relative to the Git repository root
- LSP diagnostic counts by severity
- Filetype
- Current line, total lines, and column

The inactive statusline displays a quieter subset containing the file path,
filetype, line count, and column.

Git branch and path information are stored per buffer, allowing buffers from
different repositories to show independent values. The values refresh on
`BufEnter`, `FocusGained`, and `DirChanged`. Diagnostic changes trigger a
statusline redraw.

The diagnostic labels use icon glyphs. A Nerd Font or another font containing
those glyphs is recommended for correct display, but it is not a Neovim plugin.

## External Dependencies

The configuration expects these command-line programs:

| Command | Required For | Required or Conditional |
| --- | --- | --- |
| `nvim` | Running the configuration | Required |
| `fd` | Local and global file picking | Required for picker file searches |
| `rg` | Searching file contents | Required for `fg` |
| `git` | Branch and repository-relative paths | Conditional on Git repositories |
| `stylua` | Formatting Lua | Required for Lua format-on-save |
| `oxfmt` | Formatting web and data formats | Required for mapped filetypes |
| `lua-language-server` | Lua language intelligence | Required for `lua_ls` |
| `tsgo` | JavaScript and TypeScript language intelligence | Required unless installed locally in a project |

At the time this document was generated, all commands were available under
`/opt/homebrew/bin`.

## Version Requirements

This setup relies on recent native Neovim APIs, particularly:

- `vim.lsp.enable()`
- `vim.lsp.completion.enable()`
- LSP configuration files under `lsp/`
- `vim.diagnostic.count()`
- `vim.uv`

The observed installation is Neovim `0.12.4`. Running this configuration on an
older Neovim release may fail even when all external commands are installed.

## AI-Oriented Architecture Reference

The following compact model summarizes ownership and data flow:

```text
init.lua
  -> lua/autocmd.lua       automatic editor behavior
  -> lua/options.lua       global editor options and colorscheme
  -> lua/keymaps.lua       global editing and navigation mappings
  -> lua/oil.lua           custom picker -> fd / rg -> edit / quickfix
  -> lua/lsp.lua           native LSP -> lsp/lua_ls.lua / lsp/tsgo.lua
  -> lua/netrw.lua         built-in file explorer configuration
  -> lua/statusline.lua    mode / git / diagnostics / path display
  -> lua/format.lua        BufWritePre -> stylua / oxfmt / LSP formatting
```

Classification rules for future maintenance:

- Files under `lua/` are custom configuration modules, not plugins.
- Files under `lsp/` are native Neovim LSP server definitions.
- `require()` calls in `init.lua` identify active custom modules.
- Features invoking `vim.fn.system()` or `vim.fn.systemlist()` depend on external
  commands.
- `lua/backupoil` is currently inactive because nothing requires it.
- There is no declarative plugin list or plugin lockfile in this configuration.
