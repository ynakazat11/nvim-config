# Neovim Configuration

Personal Neovim configuration built on [LazyVim](https://github.com/LazyVim/LazyVim).

## Plugins

This configuration includes:

**Core Framework:**
- **LazyVim** - Modern Neovim configuration starter with LSP, Treesitter, and extensive plugin ecosystem

**Custom Plugins:**
- **catppuccin/nvim** - Mocha color scheme
- **key-menu.nvim** - Keyboard shortcut menu
- **nvim-ufo** - Advanced code folding with preview
- **markdown.nvim** - Enhanced markdown support

**LazyVim Extras Enabled:**
- TypeScript/JavaScript language support
- JSON language support with schema store
- Mini.starter dashboard

**Built-in Language Support (via LazyVim):**
- LSP servers for TypeScript, Python, and more
- Treesitter highlighting for 15+ languages
- Autocompletion, diagnostics, and formatting

## Installation (First Time)

1. Clone this repository:
   ```bash
   git clone https://github.com/nakazato/.config/nvim ~/.config/nvim
   ```

2. Start Neovim:
   ```bash
   nvim
   ```

3. LazyVim will automatically install all plugins on first launch. Wait for the installation to complete.

## Updating

Update your configuration and plugins:

```bash
cd ~/.config/nvim
git pull
```

Then restart Neovim. LazyVim will automatically update any changed plugins.
