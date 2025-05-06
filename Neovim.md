Neovim configured to be beautiful with feature-rich plugins and a focus on usability. This setup is designed to be beginner-friendly while still providing advanced features for experienced users. 

Right off the bat, this setup doesnt use any dynamic package managers to install packages but rather `nixpkgs` and [NUR](https://github.com/adhityaravi/nur-packages). Maybe this is already clear from the philosophy behind `flakes` - This is to make sure the config is entirely declarative, reproducible and **pure** according to `nix`. So similar to other modern Neovim configs, you can update the upstream to update all the plugins but unsimilar to others, you have to do it via Nix Home-Manager.

That said, I plan to use the `import` functionality of [`lazy.nvim`](https://github.com/folke/lazy.nvim) to lazy load the plugins. So `lazy.nvim` can be used to add your own flavors without having to wait for upstream changes. This, ofcourse, means you main these and not `fire-flake`. And it will tarnish your Neovim setup from being nix pure. 

Some cool and well-maintained Neovim configs that inspire me - 

- [NvChad](https://nvchad.com/)
- [LazyVim](https://www.lazyvim.org/)
- [AstroNvim](https://astronvim.com/)
- [LunarVim](https://www.lunarvim.org/)


I plan to add some specalized plugins for my work (TBD) with an opt-out option. 

Also, I am relatively new to lua and neovim, (and actually the nix ecosystem) so I am still learning the ropes. I am learning by doing, so I cant claim (yet) that the plugis or how its implemented is performant. But that's the plan.

---

## 🧩 Design Decisions

* Lazy  load plugins where possible to reduce startup time. (WIP)
* Expose plugins and configurations in the `home.nix` file for user customization.
* Start big and trim down later. So while it might seem bloated, I plan to remove plugins that are not useful or are too heavy.
* Some plugins intentionally overlap in functionality (e.g., Spectre vs. Telescope's grep) to allow flexibility and tool specialization.
* Initially considered [Codeium](https://github.com/Exafunction/codeium.vim) and [Windsurf](https://github.com/nicholasbishop/windsurf.vim) for AI features but they were less stable or cumbersome to configure — defaulted to Copilot for now.
* [which-key.nvim](https://github.com/folke/which-key.nvim) is preferred over [mini.clue](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-clue.md) due to its beginner-friendly interface, although many recommend mini.clue for performance and minimalism. Both are available but only which-key is exposed in the profile for now.

---

## 🧩 Nix Configuration

`home.nix` user profile allows customization of the default neovim setup:

```nix
# Neovim
custom.neovim = {
  enable = true;

  # Example: Add extra plugins
  extraPlugins = with pkgs.vimPlugins; [
   catppuccin-nvim
  ];

  # Example: Add extra Lua config
  extraLuaConfig = ''
   vim.cmd("colorscheme catppuccin")
   require("catppuccin").setup({})
  '';
};
```

The module can be imported and configured in the `home.nix` under the profile directory in the user profile path [`/profile/user/`](https://github.com/adhityaravi/fire-flake/tree/main/fire-flake/profiles/users)

While this is a flexibility I want to have, I only intend to use it for enabling or disabling plugins provided by the fire-flake flavored neovim setup. So that, the same module can be used with different setups for different profiles. 

But, it still allows entire neovim configurations from home.nix. But no one sane will do it, rather use a package manager like `lazy.nvim` (comes with fire-flake) to do it if you need personilizations that upstream doesnt provide.

---

## ✨ Plugin Groups

### 🔋 Core Dependencies

* [plenary.nvim](https://github.com/nvim-lua/plenary.nvim)
* [nvim-web-devicons](https://github.com/nvim-tree/nvim-web-devicons)
* [mini.nvim](https://github.com/echasnovski/mini.nvim)

### 🧠 UX Enhancements

* [which-key.nvim](https://github.com/folke/which-key.nvim)
* [noice.nvim](https://github.com/folke/noice.nvim)
* [hydra.nvim](https://github.com/anuvyklack/hydra.nvim)
* [auto-save.nvim](https://github.com/okuuva/auto-save.nvim)

### 🎨 UI Components

* [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim)
* [toggleterm.nvim](https://github.com/akinsho/toggleterm.nvim)
* [alpha-nvim](https://github.com/goolord/alpha-nvim)
* [persistence.nvim](https://github.com/folke/persistence.nvim)
* [bufferline.nvim](https://github.com/akinsho/bufferline.nvim)
* [smart-splits.nvim](https://github.com/mrjones2014/smart-splits.nvim)
* [leap.nvim](https://github.com/ggandor/leap.nvim)

### 🎨 Themes

* [catppuccin](https://github.com/catppuccin/nvim)
* [rose-pine](https://github.com/rose-pine/neovim)
* [tokyonight.nvim](https://github.com/folke/tokyonight.nvim)
* [kanagawa.nvim](https://github.com/rebelot/kanagawa.nvim)
* [oxocarbon.nvim](https://github.com/nyoom-engineering/oxocarbon.nvim)
* [everforest](https://github.com/sainnhe/everforest)
* [gruvbox.nvim](https://github.com/ellisonleao/gruvbox.nvim)
* [nightfox.nvim](https://github.com/EdenEast/nightfox.nvim)
* [edge](https://github.com/sainnhe/edge)
* [onedarkpro.nvim](https://github.com/olimorris/onedarkpro.nvim)
* [dracula.nvim](https://github.com/Mofiqul/dracula.nvim)
* [monokai-pro.nvim](https://github.com/loctvl842/monokai-pro.nvim)
* [cyberdream.nvim](https://github.com/scottmckendry/cyberdream.nvim)

### 🌈 Syntax Highlighting

* [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)

Language support enabled for: `bash`, `go`, `python`, `terraform`, `nix`, `lua`, `json`, `yaml`, `markdown`.

### 🧠 LSP Support

* [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)
* [mason.nvim](https://github.com/williamboman/mason.nvim)
* [mason-lspconfig.nvim](https://github.com/williamboman/mason-lspconfig.nvim)
* [lspkind.nvim](https://github.com/onsails/lspkind.nvim)

### ⚡ Autocompletion

* [nvim-cmp](https://github.com/hrsh7th/nvim-cmp)
* [cmp-nvim-lsp](https://github.com/hrsh7th/cmp-nvim-lsp)
* [cmp-buffer](https://github.com/hrsh7th/cmp-buffer)
* [cmp-path](https://github.com/hrsh7th/cmp-path)
* [cmp-cmdline](https://github.com/hrsh7th/cmp-cmdline)
* [copilot.lua](https://github.com/zbirenbaum/copilot.lua)

Provides AI-assisted suggestions and standard autocomplete.

### 🔍 Search & Navigation

* [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)
* [telescope-project.nvim](https://github.com/nvim-telescope/telescope-project.nvim)
* [telescope-file-browser.nvim](https://github.com/nvim-telescope/telescope-file-browser.nvim)
* [nvim-spectre](https://github.com/nvim-pack/nvim-spectre)
* [grapple.nvim](https://github.com/cbochs/grapple.nvim)

### 🗂️ File Explorer

* [nvim-tree.lua](https://github.com/nvim-tree/nvim-tree.lua)

### 🧪 Debugging & Testing

* [nvim-dap](https://github.com/mfussenegger/nvim-dap)
* [nvim-dap-ui](https://github.com/rcarriga/nvim-dap-ui)
* [nvim-dap-python](https://github.com/mfussenegger/nvim-dap-python)
* [nvim-dap-go](https://github.com/leoluz/nvim-dap-go)
* [neotest](https://github.com/nvim-neotest/neotest)
* [neotest-go](https://github.com/nvim-neotest/neotest-go)
* [neotest-python](https://github.com/nvim-neotest/neotest-python)
* [neotest-plenary](https://github.com/nvim-neotest/neotest-plenary)
* [nvim-bqf](https://github.com/kevinhwang91/nvim-bqf)

### 🧬 Git Integration

* [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)
* [lazygit.nvim](https://github.com/kdheepak/lazygit.nvim)
* [octo.nvim](https://github.com/pwntester/octo.nvim)

---

## 🧾 Keymaps

### Global

```lua
vim.g.mapleader = " "
vim.g.maplocalleader = " "
```

### 🧩 which-key Groups

| Key          | Group        | Icon |
| ------------ | ------------ | ---- |
| `<leader>h`  | hydras       | 󰕚   |
| `<leader>g`  | git          | 󰊢   |
| `<leader>gh` | github       |     |
| `<leader>b`  | buffers      | 󰈚   |
| `<leader>l`  | lsp          | 󰒕   |
| `<leader>f`  | fuzzy-find   | 󰭎   |
| `<leader>a`  | ai-assist    |     |
| `<leader>t`  | toggles      |     |
| `<leader>d`  | debug        |     |
| `<leader>r`  | find-replace |     |
| `<leader>p`  | grapple      | 󰄛   |
| `<leader>q`  | quick-fix    |     |

### 📦 Notable Keymaps (Grouped by Function)

#### 🗂 Buffers

| Key               | Action             |
| ----------------- | ------------------ |
| `<S-l>` / `<S-h>` | Next / Prev buffer |
| `<leader>bd`      | Close buffer       |
| `<leader>bp`      | Pick buffer        |
| `<leader>bo`      | Close others       |
| `<leader>bl`      | Move buffer right  |
| `<leader>bh`      | Move buffer left   |

#### 🤖 AI Assistant

| Key          | Action          |
| ------------ | --------------- |
| `<leader>ae` | Copilot Enable  |
| `<leader>ad` | Copilot Disable |
| `<leader>as` | Copilot Status  |

#### 🧬 Git

| Key           | Action                  |
| ------------- | ----------------------- |
| `<leader>gg`  | Open LazyGit            |
| `<leader>gS`  | Git status (Telescope)  |
| `<leader>gc`  | Git commits (Telescope) |
| `<leader>ghi` | List GitHub Issues      |
| `<leader>ghp` | List GitHub PRs         |
| `<leader>ghP` | Create PR               |
| `<leader>ghc` | Checkout PR             |
| `<leader>ghs` | Start Review            |
| `<leader>gha` | Approve PR              |
| `<leader>ghr` | Request Changes         |
| `<leader>ghm` | Add Review Comment      |
| `<leader>ghS` | Submit Review           |
| `<leader>ghl` | Add Label               |
| `<leader>ghu` | Add Reviewer            |
| `<leader>ghg` | Add Assignee            |
| `<leader>ghh` | Add 👍 Reaction         |

#### 🪟 Smart Splits

| Key           | Action              |
| ------------- | ------------------- |
| `<A-h/l/k/j>` | Resize splits       |
| `<C-h/l/k/j>` | Move between splits |
| `<leader>bh`  | Move buffer left    |
| `<leader>bl`  | Move buffer right   |
| `<leader>bk`  | Move buffer up      |
| `<leader>bj`  | Move buffer down    |

#### 🔭 Fuzzy Finder

| Key          | Action                 |
| ------------ | ---------------------- |
| `<leader>ff` | Find files             |
| `<leader>fr` | Recent files           |
| `<leader>fg` | Live grep              |
| `<leader>fb` | Open buffers           |
| `<leader>fh` | Help tags              |
| `<leader>fc` | Find in current buffer |
| `<leader>fd` | Diagnostics            |
| `<leader>fm` | Jump to mark           |
| `<leader>fp` | Projects               |
| `<leader>fs` | Grapple tags           |
| `<leader>fz` | Colorschemes           |
| `<leader>ft` | Symbols (Treesitter)   |

#### 🧠 LSP

| Key          | Action              |
| ------------ | ------------------- |
| `<leader>ld` | LSP Definitions     |
| `<leader>lr` | LSP References      |
| `<leader>li` | LSP Implementations |
| `<leader>ls` | Document Symbols    |

#### 🔀 Toggles

| Key               | Action               |
| ----------------- | -------------------- |
| `<leader>tt`      | Toggle Terminal      |
| `<Esc>` (in term) | Terminal Normal Mode |
| `<leader>tp`      | Toggle Copilot       |
| `<leader>ta`      | Toggle Autosave      |
| `<leader>tn`      | Toggle FileExplorer  |

#### 🛠 Quickfix

| Key          | Action                  |
| ------------ | ----------------------- |
| `<leader>qo` | Open Quickfix           |
| `<leader>qc` | Close Quickfix          |
| `<leader>qn` | Next Quickfix item      |
| `<leader>qp` | Previous Quickfix item  |
| `<leader>qq` | Diagnostics to Quickfix |

#### 🐞 Debugging

| Key          | Action               |
| ------------ | -------------------- |
| `<leader>dd` | Start/Continue Debug |
| `<leader>db` | Toggle Breakpoint    |
| `<leader>do` | Step Over            |
| `<leader>di` | Step Into            |
| `<leader>du` | Toggle DAP UI        |
| `<leader>dt` | Run Nearest Test     |
| `<leader>df` | Run Test File        |
| `<leader>do` | Open Test Output     |
| `<leader>ds` | Toggle Test Summary  |

#### 🔁 Find & Replace

| Key          | Action                    |
| ------------ | ------------------------- |
| `<leader>rr` | Replace in Files          |
| `<leader>rw` | Replace Word Under Cursor |
| `<leader>rf` | Replace in Current File   |

#### 🏷 Grapple

| Key          | Action          |
| ------------ | --------------- |
| `<leader>pa` | Add tag         |
| `<leader>pr` | Remove tag      |
| `<leader>pm` | Toggle tag menu |
| `<leader>pn` | Next tag        |
| `<leader>pp` | Previous tag    |
| `<leader>ps` | Toggle scope    |

---

## 🔐 Authentication

The following plugins require you to log in to their respective services:

* **[Copilot](https://github.com/zbirenbaum/copilot.lua)** — enabled by default. Use `:Copilot auth` to authenticate.
* **[Octo.nvim](https://github.com/pwntester/octo.nvim)** — GitHub functionality. Use `gh auth login` to authenticate.

Refer to each plugin's documentation for advanced configuration and troubleshooting.

---

## 🧩 Roadmap

### 🚀 Performance
- [ ] Lazy load plugins with `lazy.nvim` to reduce startup time.
- [ ] Organize plugin imports in `init.lua`.
- [ ] Improve auto-completion performance. 

### 🧩 Features
- [ ] Make selected plugins (TBD) optional for users to enable/disable in `home.nix`.
- [ ] Add [oil](https://github.com/stevearc/oil.nvim/blob/master/doc/oil.txt) for file management in the buffer.
- [ ] Add [mapple](https://github.com/Forest-nvim/maple.nvim) for note taking.
- [ ] Add [autopairs](https://github.com/windwp/nvim-autopairs) for auto-pairing characters.
- [ ] Add [spider](https://github.com/chrisgrieser/nvim-spider) for better text navigation.
- [ ] Add [todo-comments](https://github.com/folke/todo-comments.nvim).

### 🎨 UIUX
- [ ] Add [colorizer](https://github.com/catgoose/nvim-colorizer.lua) for visualizing colors in code.
- [ ] Add [conform](https://github.com/stevearc/conform.nvim) for better formatting.
- [ ] Add [indent-blankline](https://github.com/lukas-reineke/indent-blankline.nvim) for showing indentation guides.

### Refactors
- [ ] Group plugins by functionality for better organization.

---

## 💭 Final Notes

Some suggest this is too many plugins; others say it's not enough. For now, this setup is tuned for personal comfort and will evolve over time as preferences change.

Many parts of this will raise the comment "but youre re-building the wheel" and yes, I might be doing that to learn wtf is going on or to maybe compensate some disadvantages of a static configuration model.

