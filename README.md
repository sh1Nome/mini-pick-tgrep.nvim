# mini-pick-tgrep.nvim

Live [tgrep](https://github.com/microsoft/tgrep) search for
[mini.pick](https://github.com/nvim-mini/mini.pick), with refinement and resume.

Requires `mini.pick` and `tgrep`.

## Installation

Install with `vim.pack` or your preferred plugin manager:

```lua
vim.pack.add({
  "https://github.com/nvim-mini/mini.pick",
  "https://github.com/sh1Nome/mini-pick-tgrep.nvim",
})
require("mini.pick").setup()
```

## Usage

Configure the executable and add mappings in your Neovim configuration:

```lua
local tgrep = require("mini-pick-tgrep")
tgrep.setup({ executable = "/path/to/tgrep" })
vim.keymap.set("n", "<leader>f", tgrep.pick)
vim.keymap.set("n", "<leader>r", tgrep.resume)
```

`setup()` requires a path to the tgrep executable. Searches use the
current working directory. The picker reuses a running tgrep server or starts
one if needed. On close it stops the search process and any server it started.
Use `resume()` to restore tgrep searches; other pickers use mini.pick's built-in resume.

See `:help mini-pick-tgrep` for details. Licensed under MIT.
