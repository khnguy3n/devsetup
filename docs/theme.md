# Using a Terminal.app Theme in Neovim

This guide explains how to make Terminal.app own Neovim's displayed colors,
including colors used by Tree-sitter highlighting. The goal is to maintain RGB
values in the Terminal.app profile instead of duplicating those values in a
Neovim colorscheme.

## Recommended Architecture

```text
Terminal.app .terminal profile
  -> defines default text/background and ANSI colors 0-15
  -> Terminal.app renders ANSI escape sequences with those colors

Neovim
  -> disables termguicolors
  -> assigns semantic highlight groups to ANSI indices 0-15
  -> never stores the terminal profile's RGB values

Tree-sitter
  -> identifies syntax as captures such as @keyword and @function
  -> Neovim links those captures to ANSI-based highlight groups
```

This is the only approach in which Terminal.app remains the source of truth for
the actual colors. Neovim still needs a small semantic mapping that says, for
example, "keywords use ANSI magenta," but it does not need to know which RGB
value Terminal.app assigned to magenta.

## Important Limitation

A `.terminal` file is a Terminal.app profile, not a Neovim colorscheme. Neovim
cannot ask Terminal.app for arbitrary named colors such as "surface," "mauve,"
or "overlay." A terminal exposes colors to command-line applications through:

- The terminal's default foreground and background
- Eight standard ANSI colors, indices `0-7`
- Eight bright ANSI colors, indices `8-15`
- Optional fixed 256-color and direct RGB modes

To inherit the `.terminal` profile, Neovim must use the first 16 ANSI indices.
Using direct RGB colors or most indices from `16-255` bypasses the profile's
configurable ANSI palette.

## Current Terminal Profile

The profile in this workspace is:

```text
~/.config/terminal/catppuccin-mocha.terminal
```

Its profile name is `catppuccin-mocha`. It defines:

- `TextColor`
- `BackgroundColor`
- `BoldTextColor`
- `CursorColor`
- `SelectionColor`
- Standard ANSI colors
- Bright ANSI colors

The colors are serialized as archived macOS `NSColor` values inside the plist.
Neovim does not need to decode them when using the ANSI approach.

Several standard and bright slots in this profile have the same RGB value. For
example, standard blue and bright blue are currently identical. Neovim can map
captures to both slots, but Terminal.app will display the same color until the
profile assigns different values to them.

## ANSI Color Indices

| Index | Terminal.app profile key | Conventional role |
| --- | --- | --- |
| `0` | `ANSIBlackColor` | Black |
| `1` | `ANSIRedColor` | Red |
| `2` | `ANSIGreenColor` | Green |
| `3` | `ANSIYellowColor` | Yellow |
| `4` | `ANSIBlueColor` | Blue |
| `5` | `ANSIMagentaColor` | Magenta |
| `6` | `ANSICyanColor` | Cyan |
| `7` | `ANSIWhiteColor` | White |
| `8` | `ANSIBrightBlackColor` | Bright black |
| `9` | `ANSIBrightRedColor` | Bright red |
| `10` | `ANSIBrightGreenColor` | Bright green |
| `11` | `ANSIBrightYellowColor` | Bright yellow |
| `12` | `ANSIBrightBlueColor` | Bright blue |
| `13` | `ANSIBrightMagentaColor` | Bright magenta |
| `14` | `ANSIBrightCyanColor` | Bright cyan |
| `15` | `ANSIBrightWhiteColor` | Bright white |

The names are conventions only. The `.terminal` profile controls what each
index looks like.

## Step 1: Install and Select the Terminal Profile

Import the profile into Terminal.app if it has not already been imported:

1. Open Terminal.app.
2. Open **Terminal > Settings > Profiles**.
3. Use the profile action menu and select **Import**.
4. Select `~/.config/terminal/catppuccin-mocha.terminal`.
5. Select `catppuccin-mocha` for the current window or make it the default.
6. Open a new Terminal.app window before testing Neovim.

Terminal.app applies profiles per terminal window. Changing the default profile
does not necessarily restyle windows that are already open.

## Step 2: Disable Neovim True Color

Neovim's `termguicolors` option enables direct 24-bit RGB output. Direct RGB
values are rendered literally and do not use Terminal.app's ANSI palette.

In `lua/options.lua`, replace:

```lua
vim.cmd.colorscheme("catppuccin")
```

with:

```lua
vim.opt.termguicolors = false
require("terminal_colors")
```

The order matters: disable `termguicolors` before applying ANSI highlight
groups.

Do not load the current `catppuccin` Neovim colorscheme afterward. Its terminal
definitions use many 256-color indices such as `111`, `183`, and `233`, so it
does not restrict itself to the Terminal.app profile's 16 configurable ANSI
slots.

## Step 3: Create the ANSI Highlight Module

Create `lua/terminal_colors.lua` with the following starting point:

```lua
vim.cmd("highlight clear")

if vim.fn.exists("syntax_on") == 1 then
  vim.cmd("syntax reset")
end

vim.g.colors_name = "terminal"

local function hi(name, definition)
  vim.api.nvim_set_hl(0, name, definition)
end

local function link(name, target)
  hi(name, { link = target })
end

-- Leave Normal unset so Terminal.app supplies TextColor and BackgroundColor.
hi("Normal", {})
hi("NormalFloat", {})

-- Core syntax roles. Only ANSI indices 0-15 are used.
hi("Comment", { ctermfg = 8, italic = true })
hi("Constant", { ctermfg = 11 })
hi("String", { ctermfg = 2 })
hi("Character", { ctermfg = 10 })
hi("Number", { ctermfg = 11 })
hi("Boolean", { ctermfg = 11, bold = true })
hi("Identifier", { ctermfg = 7 })
hi("Function", { ctermfg = 4 })
hi("Statement", { ctermfg = 5 })
hi("Keyword", { ctermfg = 5 })
hi("Operator", { ctermfg = 6 })
hi("PreProc", { ctermfg = 13 })
hi("Type", { ctermfg = 6 })
hi("Special", { ctermfg = 14 })
hi("Delimiter", { ctermfg = 8 })

-- Editor interface.
hi("LineNr", { ctermfg = 8 })
hi("CursorLineNr", { ctermfg = 11, bold = true })
hi("CursorLine", { ctermbg = 0 })
hi("ColorColumn", { ctermbg = 0 })
hi("Visual", { ctermbg = 8 })
hi("Search", { ctermfg = 0, ctermbg = 11 })
hi("IncSearch", { ctermfg = 0, ctermbg = 9 })
hi("MatchParen", { ctermfg = 14, bold = true })
hi("Directory", { ctermfg = 4 })
hi("Pmenu", { ctermfg = 7, ctermbg = 0 })
hi("PmenuSel", { ctermfg = 0, ctermbg = 12, bold = true })
hi("StatusLine", { ctermfg = 7, ctermbg = 0 })
hi("StatusLineNC", { ctermfg = 8, ctermbg = 0 })

-- Diagnostics and diffs.
hi("DiagnosticError", { ctermfg = 1 })
hi("DiagnosticWarn", { ctermfg = 3 })
hi("DiagnosticInfo", { ctermfg = 4 })
hi("DiagnosticHint", { ctermfg = 6 })
hi("DiffAdd", { ctermfg = 2 })
hi("DiffDelete", { ctermfg = 1 })
hi("DiffChange", { ctermfg = 3 })
hi("DiffText", { ctermfg = 11, bold = true })

-- Common aliases used by legacy syntax and Tree-sitter defaults.
link("Conditional", "Keyword")
link("Repeat", "Keyword")
link("Label", "Keyword")
link("Exception", "Keyword")
link("Include", "PreProc")
link("Define", "PreProc")
link("Macro", "PreProc")
link("StorageClass", "Type")
link("Structure", "Type")
link("Typedef", "Type")
link("SpecialChar", "Special")
```

This module contains semantic assignments but no RGB color values. Changing the
Terminal.app profile changes the rendered colors without changing this file.

## Step 4: Map Tree-sitter Captures

Tree-sitter identifies syntax but does not own the final colors. Its highlight
queries produce capture names such as `@comment`, `@keyword`, and `@function`.
Neovim highlight groups with those names determine how captures are displayed.

Append the following links to `lua/terminal_colors.lua`:

```lua
-- Tree-sitter semantic captures.
link("@comment", "Comment")
link("@comment.documentation", "Comment")
link("@comment.todo", "DiagnosticInfo")
link("@comment.warning", "DiagnosticWarn")
link("@comment.error", "DiagnosticError")

link("@variable", "Identifier")
link("@variable.builtin", "Special")
link("@variable.parameter", "Identifier")
link("@variable.member", "Identifier")
link("@constant", "Constant")
link("@constant.builtin", "Special")
link("@module", "Identifier")
link("@property", "Identifier")
link("@attribute", "PreProc")

link("@string", "String")
link("@string.documentation", "String")
link("@string.escape", "SpecialChar")
link("@character", "Character")
link("@boolean", "Boolean")
link("@number", "Number")
link("@number.float", "Number")

link("@function", "Function")
link("@function.builtin", "Special")
link("@function.call", "Function")
link("@function.method", "Function")
link("@function.method.call", "Function")
link("@constructor", "Type")

link("@keyword", "Keyword")
link("@keyword.function", "Keyword")
link("@keyword.operator", "Operator")
link("@keyword.return", "Keyword")
link("@keyword.import", "PreProc")
link("@operator", "Operator")

link("@type", "Type")
link("@type.builtin", "Special")
link("@type.definition", "Type")

link("@punctuation.delimiter", "Delimiter")
link("@punctuation.bracket", "Delimiter")
link("@punctuation.special", "Special")

link("@markup.heading", "Title")
link("@markup.strong", "Bold")
link("@markup.italic", "Italic")
link("@markup.link", "Underlined")
link("@markup.raw", "String")
link("@markup.list", "Special")

link("@diff.plus", "DiffAdd")
link("@diff.minus", "DiffDelete")
link("@diff.delta", "DiffChange")
```

Add the supporting style-only groups before the Tree-sitter links:

```lua
hi("Title", { ctermfg = 12, bold = true })
hi("Bold", { bold = true })
hi("Italic", { italic = true })
hi("Underlined", { ctermfg = 4, underline = true })
```

Language-specific captures inherit from a less-specific capture when Neovim has
no exact definition. For example, `@function.call.lua` can inherit from
`@function.call`. Add language-specific mappings only when a language genuinely
needs different semantics.

## Step 5: Enable Tree-sitter Highlighting

This configuration currently has no `nvim-treesitter` plugin declaration. The
installed Neovim runtime includes parsers for a small core set, including Lua,
C, Vim, Vimdoc, Markdown, and query files. Parser installation and highlighting
are separate from theming.

If a parser is available, native Tree-sitter highlighting can be started with:

```lua
vim.api.nvim_create_autocmd("FileType", {
  callback = function(args)
    pcall(vim.treesitter.start, args.buf)
  end,
})
```

This can be placed in `lua/autocmd.lua`. The protected call allows filetypes
without an installed parser to continue using normal syntax highlighting.

If `nvim-treesitter` is installed later, use it to install and maintain parsers.
The ANSI highlight mappings remain valid because the plugin and Neovim use the
same `@capture` highlight-group model.

The responsibilities remain separate:

| Component | Responsibility |
| --- | --- |
| Terminal.app profile | Actual RGB appearance of ANSI indices `0-15` |
| Tree-sitter parser | Parses a language into a syntax tree |
| Tree-sitter query | Assigns semantic capture names to syntax nodes |
| Neovim highlight mapping | Maps capture names to ANSI indices and styles |

## Step 6: Update the Custom Statusline

`lua/statusline.lua` currently reads RGB-oriented `fg` and `bg` fields from
`PmenuSel`, `Directory`, and `Visual`, then uses those values to create
`StlMode` and `StlGit`. That derivation should not be used with an ANSI-only
theme.

Replace the highlight setup near the beginning of `lua/statusline.lua` with
direct ANSI definitions:

```lua
vim.api.nvim_set_hl(0, "StlMode", {
  ctermfg = 7,
  ctermbg = 8,
  bold = true,
})

vim.api.nvim_set_hl(0, "StlGit", {
  ctermfg = 4,
  ctermbg = 0,
})
```

Alternatively, define these groups in `lua/terminal_colors.lua` and remove the
`StlMode` and `StlGit` definitions from `lua/statusline.lua`. Keeping all color
assignments in `terminal_colors.lua` provides a clearer separation of concerns.

## Step 7: Verify the Result

Open Neovim in a new Terminal.app window using the intended profile, then run:

```vim
:set termguicolors?
```

Expected result:

```text
notermguicolors
```

Inspect representative highlight groups:

```vim
:highlight Normal
:highlight Keyword
:highlight @keyword
:highlight @function
```

Tree-sitter capture groups should link to the ANSI-based groups from
`terminal_colors.lua`.

Check whether Tree-sitter highlighting is active in the current buffer:

```vim
:lua =vim.treesitter.highlighter.active[vim.api.nvim_get_current_buf()] ~= nil
```

To inspect the capture under the cursor, use:

```vim
:Inspect
```

The output should include capture names such as `@keyword`, `@function`, or
`@variable` when Tree-sitter highlighting is active.

## Testing the Terminal Palette Directly

Run this command in Terminal.app, outside Neovim, to display indices `0-15`:

```sh
for i in {0..15}; do printf '\033[48;5;%sm %2s \033[0m' "$i" "$i"; done; printf '\n'
```

If these colors do not match the intended profile, fix the Terminal.app profile
before changing Neovim. Neovim cannot correct a terminal palette while also
treating that palette as the source of truth.

## Maintenance Rules

Follow these rules to preserve terminal-controlled theming:

1. Keep `termguicolors` disabled.
2. Use only `ctermfg` and `ctermbg` indices `0-15` for explicit colors.
3. Do not put `fg = "#rrggbb"` or `bg = "#rrggbb"` in highlight definitions.
4. Do not load another colorscheme after `terminal_colors.lua`.
5. Change actual color values in the `.terminal` profile.
6. Change semantic assignments in `terminal_colors.lua`.
7. Link Tree-sitter captures instead of assigning duplicate colors to each one.
8. Reapply terminal highlights after any plugin that overwrites them.

## Tradeoffs

### Benefits

- Terminal.app is the single source of truth for RGB colors.
- Shell tools and Neovim share the same palette.
- Switching Terminal.app profiles restyles Neovim without editing RGB values.
- Tree-sitter semantics still provide detailed syntax classification.

### Costs

- Neovim is limited to the terminal's 16 configurable ANSI colors.
- Some standard and bright slots may be identical in the selected profile.
- Subtle UI surfaces are harder to represent than with a full RGB colorscheme.
- Undercurl color and other true-color-specific details may be unavailable.
- A small Neovim mapping is still required because Terminal.app does not know
  what a Tree-sitter keyword, function, or type is.

## Alternative: Generate a True-Color Neovim Theme

It is possible to decode RGB values from the `.terminal` plist and generate
Neovim `fg` and `bg` definitions. That approach supports richer highlighting,
but it copies colors into Neovim and enables `termguicolors`. Terminal.app no
longer controls the rendered RGB values at runtime.

Use that approach only if full RGB fidelity is more important than making the
terminal profile the live source of truth. For the stated goal, the ANSI
`0-15` approach is the appropriate design.
