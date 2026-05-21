# ❄️ Modern Neovim Configuration

A highly optimized, aesthetic, and functional Neovim configuration built with Lua. This setup is designed for performance, code intelligence, and a seamless developer experience.

## ✨ Highlights

*   **⚡ Fast Startup:** Powered by [lazy.nvim](https://github.com/folke/lazy.nvim) for lazy-loading plugins.
*   **🧩 Modular Structure:** Clean separation of core settings, keymaps, and plugin configurations.
*   **🔍 Power Search:** Advanced fuzzy finding with [Telescope.nvim](https://github.com/nvim-telescope/telescope.nvim).
*   **🏗️ Code Intelligence:** Full LSP support via [Mason](https://github.com/williamboman/mason.nvim) and [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig).
*   **🎨 Aesthetic UI:** Beautiful [Nord](https://github.com/shaunsingh/nord.nvim) theme with [Lualine](https://github.com/nvim-lualine/lualine.nvim) and [Bufferline](https://github.com/akinsho/bufferline.nvim).
*   **🌳 File Management:** Modern file exploration with [Neo-tree](https://github.com/nvim-neo-tree/neo-tree.nvim).
*   **🌓 Seamless Transitions:** Integrated with Tmux for smooth window navigation.

---

## 🏗️ Project Structure

```text
~/.config/nvim
├── init.lua              # Entry point, loads core and lazy.nvim
├── lazy-lock.json        # Plugin lockfile
└── lua
    ├── core
    │   ├── keymaps.lua   # Custom keybindings
    │   └── options.lua   # Core Neovim settings (indent, splits, etc.)
    └── plugins
        ├── lsp.lua       # LSP configuration & Mason
        ├── telescope.lua # Fuzzy finder setup
        ├── treesitter.lua# Syntax highlighting
        └── ...           # Individual plugin configs
```

---

## ⌨️ Essential Keybindings

The **Leader Key** is set to `Space`.

### 📂 Navigation & Windows
| Key | Action |
| :--- | :--- |
| `jk` / `kj` | **Exit Insert Mode** (fast) |
| `<C-h/j/k/l>` | Navigate between splits (supports Tmux) |
| `<leader>v` / `h` | Vertical / Horizontal split |
| `<leader>se` | Equalize split sizes |
| `<C-u>` / `d` | Scroll Up/Down and **Center** cursor |

### 🔍 Telescope (Search)
| Key | Action |
| :--- | :--- |
| `<leader>sf` | [S]earch [F]iles |
| `<leader>sg` | [S]earch by [G]rep (text in project) |
| `<leader><leader>` | Find open buffers |
| `<leader>sk` | [S]earch [K]eymaps |
| `<leader>/` | Fuzzy find in current buffer |

### 🛠️ LSP & Development
| Key | Action |
| :--- | :--- |
| `gd` | Go to Definition |
| `gr` | Go to References |
| `<leader>rn` | Rename symbol project-wide |
| `<leader>ca` | Code Actions |
| `<Tab>` / `<S-Tab>`| Cycle through buffers |
| `<leader>x` | Close current buffer |

---

## 📦 Installed Plugins

### Core
*   **LSP:** Mason, nvim-lspconfig, fidget.nvim (progress UI).
*   **Completion:** nvim-cmp, LuaSnip (snippets).
*   **Syntax:** nvim-treesitter (parsing & highlighting).
*   **Explorer:** Neo-tree.nvim.

### UI & Aesthetics
*   **Theme:** Nord.nvim.
*   **Statusline:** Lualine.nvim.
*   **Tabs:** Bufferline.nvim.
*   **Dashboard:** Alpha-nvim.
*   **Icons:** nvim-web-devicons.

### Productivity
*   **Git:** Gitsigns.nvim, vim-fugitive.
*   **Editing:** nvim-autopairs, todo-comments.nvim, nvim-colorizer.lua.
*   **Utils:** which-key.nvim (keybinding hints), vim-sleuth (detect indent).

---

## 🚀 Getting Started

### Prerequisites
*   **Neovim 0.10+**
*   **Nerd Font** (e.g., [JetBrainsMono](https://github.com/ryanoasis/nerd-fonts)) for icons.
*   **Ripgrep** (for Telescope grep search).
*   **C Compiler** (for Treesitter).

### Installation
1.  Clone the repository:
    ```bash
    git clone <your-repo-url> ~/.config/nvim
    ```
2.  Open Neovim:
    ```bash
    nvim
    ```
3.  Lazy.nvim will automatically install all plugins on the first run.
4.  LSP servers and formatters will be managed via Mason.

---

## 🛠️ Configuration & Customization
*   Modify `lua/core/options.lua` for global settings like tab width.
*   Add or remove plugins by creating/editing files in `lua/plugins/`.
*   Update keymaps in `lua/core/keymaps.lua`.
