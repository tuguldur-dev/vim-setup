# Neovim IDE Configuration

Neovim configuration optimized for modern web development with TypeScript, JavaScript, and React. Features intelligent code completion, file navigation, Git integration, and a beautiful Gruvbox theme.

## Features

### Visual Enhancements
- **Gruvbox** color scheme for comfortable coding
- **Vim DevIcons** - file type icons in file explorer
- **NERDTree Syntax Highlight** - colorful file tree
- **Git Gutter** - shows git diff in the sign column

### Intelligent Code Completion
- **CoC (Conquer of Completion)** - VSCode-like intellisense
- Auto-completion for TypeScript, JavaScript, JSON
- Code snippets and auto-pairing brackets
- ESLint integration for code linting
- Prettier integration for code formatting

### File Navigation
- **NERDTree** - file system explorer with Git status
- **CtrlP** - fuzzy file finder
- **EasyMotion** - lightning-fast cursor movement

### Development Tools
- **ToggleTerm** - integrated terminal toggle
- **NERD Commenter** - easy code commenting
- **Tmux Navigator** - seamless tmux/vim navigation
- Auto-format on save for JS/TS/React files

## Prerequisites

- **Neovim** >= 0.5.0
- **Node.js** >= 14.14 (for CoC)
- **Git**
- **Yarn** (for Prettier plugin)
- A [Nerd Font](https://www.nerdfonts.com/) for proper icon display

## Installation

### 1. Install Neovim
```bash
# macOS
brew install neovim

# Ubuntu/Debian
sudo apt install neovim

# Arch Linux
sudo pacman -S neovim
```

### 2. Install vim-plug (Plugin Manager)
```bash
sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs \
       https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'
```

### 3. Clone This Configuration
```bash
# Backup existing config (if any)
mv ~/.config/nvim ~/.config/nvim.backup

# Clone this repository
git clone https://github.com/tuguldur-dev/vim-setup  ~/.config/nvim

# Or manually copy files
mkdir -p ~/.config/nvim
cp init.vim ~/.config/nvim/
cp coc-settings.json ~/.config/nvim/
```

### 4. Install Plugins
```bash
# Open Neovim
nvim

# Run the plugin install command
:PlugInstall
```

### 5. Install CoC Extensions
The following CoC extensions will be installed automatically on first launch:
- `coc-snippets` - Code snippets
- `coc-pairs` - Auto-pair brackets
- `coc-tsserver` - TypeScript/JavaScript language server
- `coc-eslint` - ESLint integration
- `coc-prettier` - Prettier integration
- `coc-json` - JSON language server

## Key Mappings

### General
| Key | Mode | Action |
|-----|------|--------|
| `jk` | Insert | Exit insert mode (alternative to ESC) |
| `j`/`k` | Normal | Move by visual lines (respects line wrapping) |
| `++` | Normal/Visual | Toggle comment |

### File Navigation
| Key | Mode | Action |
|-----|------|--------|
| `Ctrl+n` | Normal | Toggle NERDTree file explorer |
| `Ctrl+p` | Normal | Open CtrlP fuzzy finder |

### Code Navigation (CoC)
| Key | Mode | Action |
|-----|------|--------|
| `gd` | Normal | Go to definition |
| `gy` | Normal | Go to type definition |
| `gi` | Normal | Go to implementation |
| `gr` | Normal | Go to references |
| `K` | Normal | Show documentation |
| `[g` | Normal | Previous diagnostic |
| `]g` | Normal | Next diagnostic |
| `F2` | Normal | Rename symbol |

### Code Actions (CoC)
| Key | Mode | Action |
|-----|------|--------|
| `Tab` | Insert | Trigger completion / Navigate next |
| `Shift+Tab` | Insert | Navigate previous completion |
| `Ctrl+Space` | Insert | Trigger completion |
| `Enter` | Insert | Confirm completion |
| `<leader>f` | Normal/Visual | Format selected region |
| `<leader>a` | Normal/Visual | Code action for selection |
| `<leader>ac` | Normal | Code action for current line |
| `<leader>qf` | Normal | Quick fix current line |

### CoC Lists (Space prefix)
| Key | Mode | Action |
|-----|------|--------|
| `<space>a` | Normal | Show all diagnostics |
| `<space>e` | Normal | Manage extensions |
| `<space>c` | Normal | Show commands |
| `<space>o` | Normal | Document outline |
| `<space>s` | Normal | Search workspace symbols |
| `<space>j` | Normal | Next item |
| `<space>k` | Normal | Previous item |
| `<space>p` | Normal | Resume latest list |

### Terminal (ToggleTerm)
| Key | Mode | Action |
|-----|------|--------|
| `Ctrl+t` | Normal/Insert | Toggle terminal |
| `Ctrl+h/j/k/l` | Terminal | Navigate between windows |

### Tmux Integration
| Key | Mode | Action |
|-----|------|--------|
| `Ctrl+h/j/k/l` | Normal | Navigate between vim/tmux panes |



## Installed Plugins

| Plugin | Purpose |
|--------|---------|
| [coc.nvim](https://github.com/neoclide/coc.nvim) | Intellisense engine |
| [nerdtree](https://github.com/scrooloose/nerdtree) | File system explorer |
| [nerdtree-git-plugin](https://github.com/Xuyuanp/nerdtree-git-plugin) | Git status in NERDTree |
| [vim-nerdtree-syntax-highlight](https://github.com/tiagofumo/vim-nerdtree-syntax-highlight) | Syntax highlighting for NERDTree |
| [vim-devicons](https://github.com/ryanoasis/vim-devicons) | File type icons |
| [vim-gitgutter](https://github.com/airblade/vim-gitgutter) | Git diff in sign column |
| [ctrlp.vim](https://github.com/ctrlpvim/ctrlp.vim) | Fuzzy file finder |
| [nerdcommenter](https://github.com/scrooloose/nerdcommenter) | Easy commenting |
| [vim-prettier](https://github.com/prettier/vim-prettier) | Prettier integration |
| [vim-tmux-navigator](https://github.com/christoomey/vim-tmux-navigator) | Tmux/Vim navigation |
| [gruvbox](https://github.com/morhetz/gruvbox) | Color scheme |
| [yats.vim](https://github.com/HerringtonDarkholme/yats.vim) | TypeScript syntax |
| [vim-easymotion](https://github.com/easymotion/vim-easymotion) | Fast cursor movement |
| [toggleterm.nvim](https://github.com/akinsho/toggleterm.nvim) | Terminal toggle |



## License

This configuration is free to use and modify for personal or commercial projects.

## Acknowledgments

This configuration is built on the shoulders of giants:
- The Neovim team
- All plugin authors
- The Vim community

---

