# Module 6: Terminal-Centric Workflow (Low Resource Optimization)

# မော်ဂျူး ၆: Terminal-Centric Workflow (အရင်းအမြစ် နည်းနည်းဖြင့် ထိရောက်အောင်)

> **Why this matters / ဘာကြောင့် အရေးကြီးလဲ:**
> VS Code uses 300-800MB of RAM. On a ThinkPad X280 with 8GB, that's 10% of your memory just for the editor — before you compile anything. Terminal editors like Helix and Neovim use 20-50MB. The difference is the difference between compiling smoothly and swapping to disk.
>
> VS Code က RAM 300-800MB သုံးပါတယ်။ ThinkPad X280 8GB ပေါ်မှာ editor အတွက် memory 10% ကုန်ပါတယ် — compile မလုပ်ခင်ကတည်းကပါ။ Helix နှင့် Neovim လို terminal editors တွေက 20-50MB ပဲ သုံးပါတယ်။

---

## 6.1 Why Terminal Editors? / Terminal Editors ဘာကြောင့်သုံးလဲ

### The Resource Problem / အရင်းအမြစ် ပြဿနာ

| Editor | RAM Usage | Startup Time |
|--------|-----------|--------------|
| VS Code | 300-800 MB | 3-8 seconds |
| JetBrains IDEs | 500-1500 MB | 10-30 seconds |
| **Helix** | **20-40 MB** | **< 0.5 seconds** |
| **Neovim** | **15-30 MB** | **< 0.3 seconds** |

**English:**
When you're compiling Rust (which itself uses 1-2GB during compilation), every MB of editor RAM you save is a MB available for the compiler. On 8GB, this matters.

**မြန်မာ:**
Rust compile လုပ်တဲ့အခါ (ကိုယ်တိုင် 1-2GB သုံးပါတယ်) editor RAM ကယ်သမျှ MB တိုင်းက compiler အတွက် ရနိုင်ပါတယ်။ 8GB မှာ ဒါက အရေးကြီးပါတယ်။

---

## 6.2 Helix — The Modern Terminal Editor

## Helix — ခေတ်သစ် Terminal Editor

### Why Helix? / Helix ဘာကြောင့်?

**English:**
Helix is a "post-modern" terminal editor written in Rust. Unlike Neovim, it works great out of the box — no plugin manager, no Lua config, no hours of setup. It has built-in LSP (Language Server Protocol), tree-sitter syntax highlighting, and a multi-cursor system.

**မြန်မာ:**
Helix က Rust နဲ့ ရေးထားတဲ့ "post-modern" terminal editor ပါ။ Neovim နဲ့ မတူဘဲ out of the box ကောင်းကောင်း အလုပ်လုပ်ပါတယ် — plugin manager မလို၊ Lua config မလို၊ setup နာရီပေါင်းများစွာ မလိုပါဘူး။ Built-in LSP, tree-sitter syntax highlighting, နှင့် multi-cursor system ပါပါတယ်။

### Installation / ထည့်သွင်းခြင်း

```bash
# Install via the official method
# Official method ဖြင့် ထည့်သွင်းပါ
sudo add-apt-repository ppa:maveonair/helix-editor
sudo apt update
sudo apt install helix

# Or build from source (for the latest features)
# ဒါမှမဟုတ် source ကနေ build လုပ်ပါ (နောက်ဆုံး features အတွက်)
git clone https://github.com/helix-editor/helix.git /tmp/helix
cd /tmp/helix
cargo install --path helix-term --locked
```

### Configuration / Configuration

```bash
# Create config directory
# Config directory ဖန်တီးပါ
mkdir -p ~/.config/helix

# The main config file
# Main config ဖိုင်
cat > ~/.config/helix/config.toml << 'EOF'
# Helix Configuration
# ဘာသာစကား: English

theme = "catppuccin_mocha"

[editor]
line-number = "relative"          # Relative line numbers for easy jumping
mouse = false                     # Disable mouse — stay in the terminal
cursorline = true                 # Highlight current line
color-modes = true                # Different colors per mode (normal/insert)
true-color = true                 # Full color support
bufferline = "multiple"           # Show tab bar only with multiple buffers

[editor.cursor-shape]
insert = "bar"                    # Vertical line in insert mode
normal = "block"                  # Block cursor in normal mode
select = "underline"              # Underline in select mode

[editor.file-picker]
hidden = false                    # Show hidden files (dotfiles)

[editor.statusline]
left = ["mode", "spinner", "file-name", "file-modification-indicator"]
center = ["diagnostics"]
right = ["selections", "position", "file-encoding", "file-line-ending", "file-type"]
separator = "│"

[editor.lsp]
display-messages = true           # Show LSP messages in statusline
display-inlay-hints = true        # Show type hints inline

[editor.whitespace]
render = "all"
```

### Language Server Setup / Language Server Setup

**English:**
Helix uses Language Servers for code intelligence (autocomplete, go-to-definition, etc.). Install them for your languages:

**မြန်မာ:**
Helix က code intelligence (autocomplete, go-to-definition စသည်) အတွက် Language Servers ကို သုံးပါတယ်။ သင့်ဘာသာစကားတွေအတွက် ထည့်သွင်းပါ:

```bash
# Rust — rust-analyzer (comes with rustup)
# Rust — rust-analyzer (rustup နဲ့ ပါလာပါတယ်)
rustup component add rust-analyzer

# Python — pyright
pip install pyright

# C/C++ — clangd
sudo apt install clangd

# Verify they're in PATH
which rust-analyzer pyright clangd
```

### Essential Keybindings / မရှိမဖြစ် Keybindings

**English:**
Helix uses a "selection-first" model. You select text first, then act on it. This is different from Vim's "verb-first" model.

**မြန်မာ:**
Helix က "selection-first" model ကို သုံးပါတယ်။ ပထမ text ကို select လုပ်ပြီးမှ action လုပ်ပါ။ Vim ရဲ့ "verb-first" model နဲ့ ကွဲပါတယ်။

```
ESSENTIAL KEYBINDINGS — မရှိမဖြစ် keybindings

=== MOVEMENT / ရွှေ့ခြင်း ===
h / j / k / l          ← ↓ ↑ →  (Vim-style)
w / b                  Next/previous word
e                      End of word
0 / $                  Start/end of line
gg / G                 Start/end of file
Ctrl-d / Ctrl-u        Half page down/up
%                      Matching bracket

=== SELECTION / ရွေးခြင်း ===
x                      Select current line (repeat for next line)
X                      Select current line (extend)
v                      Enter select mode
;                      Collapse selection to cursor
Alt-;                  Flip selection direction

=== EDITING / ပြင်ဆင်ခြင်း ===
i / a                  Insert before/after selection
I / A                  Insert at start/end of line
o / O                  Open line below/above
d                      Delete selection
c                      Change selection (delete + insert)
y                      Yank (copy) selection
p                      Paste after
u                      Undo
U                      Redo

=== SEARCH / ရှာဖွေခြင်း ===
/                      Search forward
?                      Search backward
n / N                  Next/previous match
s                      Select all matches in selection

=== FILE NAVIGATION / ဖိုင် လမ်းညွှန်ခြင်း ===
space f                File picker (fuzzy finder)
space b                Buffer picker
space y                Yank to clipboard
space p                Paste from clipboard
space /                Global search (ripgrep)
space j                Jump to symbol

=== CODE / Code ===
gd                     Go to definition
gr                     Go to references
K                      Show documentation (hover)
space a                Code actions
space r                Rename symbol
]d / [d                Next/previous diagnostic (error/warning)

=== WINDOW / ဝင်းဒိုး ===
Ctrl-w h/j/k/l         Navigate splits
Ctrl-w q               Close split
space w                Window mode (h/j/k/l to split)
```

### Day-to-Day Workflow Example / နေ့စဉ် Workflow ဥပမာ

```bash
# Open a Rust project
# Rust project ဖွင့်ပါ
hx src/main.rs

# Inside Helix:
# 1. Edit code with full LSP support
# 2. Space + f → fuzzy find other files
# 3. gd → jump to definition
# 4. gr → see all references
# 5. K → hover docs
# 6. :write → save (:w)
# 7. :quit → exit (:q)

# Compile from another terminal pane
# Terminal pane တစ်ခြားတစ်ခုကနေ compile လုပ်ပါ
cargo build 2>&1 | head -20
```

---

## 6.3 Neovim — The Power User's Choice

## Neovim — Power User ရွေးချယ်မှု

### Why Neovim? / Neovim ဘာကြောင့်?

**English:**
Neovim is the extensible Vim fork. It has a larger ecosystem, more plugins, and Lua scripting. If you want maximum customization, Neovim is the way. The trade-off: you'll spend time configuring it.

**မြန်မာ:**
Neovim က extensible Vim fork ပါ။ Ecosystem ပိုကြီးပြီး plugins ပိုများပြီး Lua scripting ပါပါတယ်။ Maximum customization လိုချင်ရင် Neovim က အကောင်းဆုံးပါ။ Trade-off: configuration အတွက် အချိန်ပေးရပါမယ်။

### Installation / ထည့်သွင်းခြင်း

```bash
# Install the latest stable
# နောက်ဆုံး stable ကို ထည့်သွင်းပါ
sudo apt install neovim

# Or get the latest AppImage (recommended for latest features)
# ဒါမှမဟုတ် latest AppImage ယူပါ (နောက်ဆုံး features အတွက် အကြံပြုထားသော)
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.tar.gz
tar xzf nvim-linux-x86_64.tar.gz
sudo mv nvim-linux-x86_64/bin/nvim /usr/local/bin/
```

### Minimal Kickstart Configuration / အနည်းဆုံး Kickstart Configuration

**English:**
Don't start from zero. Use Neovim's kickstart config as a starting point, then customize:

**မြန်မာ:**
သုညကနေ မစပါနဲ့။ Neovim ရဲ့ kickstart config ကို starting point အဖြစ် သုံးပြီး customize လုပ်ပါ:

```bash
# Backup existing config
# Config ရှိရင် backup ယူပါ
mv ~/.config/nvim ~/.config/nvim.bak 2>/dev/null

# Clone the kickstart config
# Kickstart config ကို clone ယူပါ
git clone https://github.com/nvim-lua/kickstart.nvim.git ~/.config/nvim

# First launch — plugins will auto-install
# ပထမဆုံးဖွင့်ခြင်း — plugins တွေ auto-install ဖြစ်ပါမယ်
nvim
```

### Key Customizations for Our Stack / Our Stack အတွက် အဓိက Customizations

**English:**
Create or edit `~/.config/nvim/after/plugin/lsp.lua`:

**မြန်မာ:**
`~/.config/nvim/after/plugin/lsp.lua` ဖန်တီး ဒါမှမဟုတ် ပြင်ပါ:

```lua
-- ~/.config/nvim/after/plugin/lsp.lua
-- Language server configuration for Rust, Python, C

local lspconfig = require('lspconfig')

-- Rust — rust-analyzer
lspconfig.rust_analyzer.setup({
    settings = {
        ['rust-analyzer'] = {
            checkOnSave = {
                command = 'clippy',  -- Run clippy on save
            },
            inlayHints = {
                chainingHints = true,
                parameterHints = true,
            },
        },
    },
})

-- Python — pyright
lspconfig.pyright.setup({
    settings = {
        python = {
            analysis = {
                typeCheckingMode = 'basic',
                autoSearchPaths = true,
            },
        },
    },
})

-- C/C++ — clangd
lspconfig.clangd.setup({
    cmd = { 'clangd', '--background-index', '--clang-tidy' },
})

-- Keybindings (set after LSP attaches)
vim.api.nvim_create_autocmd('LspAttach', {
    callback = function(args)
        local opts = { buffer = args.buf }
        vim.keymap.set('n', 'gd', vim.lsp.buf.definition, opts)
        vim.keymap.set('n', 'gr', vim.lsp.buf.references, opts)
        vim.keymap.set('n', 'K', vim.lsp.buf.hover, opts)
        vim.keymap.set('n', '<leader>rn', vim.lsp.buf.rename, opts)
        vim.keymap.set('n', '<leader>ca', vim.lsp.buf.code_action, opts)
        vim.keymap.set('n', '[d', vim.diagnostic.goto_prev, opts)
        vim.keymap.set('n', ']d', vim.diagnostic.goto_next, opts)
    end,
})
```

---

## 6.4 Tmux — Terminal Multiplexer

## Tmux — Terminal Multiplexer

**English:**
Tmux lets you split one terminal into multiple panes and keep sessions alive even after you disconnect SSH. Essential for remote development on your ThinkPad.

**မြန်မာ:**
Tmux က terminal တစ်ခုကို panes အများကြီး ခွဲပြီး SSH disconnect ဖြစ်သွားရင်တောင် sessions ကို ဆက်ထားပေးပါတယ်။ ThinkPad ပေါ်မှာ remote development အတွက် မရှိမဖြစ်ပါ။

### Installation and Basic Setup / ထည့်သွင်းခြင်းနှင့် အခြေခံ Setup

```bash
# Install tmux
sudo apt install tmux

# Create a basic config
cat > ~/.tmux.conf << 'EOF'
# Use Ctrl-a as prefix (like screen)
# Prefix key အဖြစ် Ctrl-a သုံးပါ (screen လိုပဲ)
unbind C-b
set -g prefix C-a
bind C-a send-prefix

# Split panes with | and -
# | နှင့် - ဖြင့် panes ခွဲပါ
bind | split-window -h
bind - split-window -v

# Navigate panes with Alt-arrow (no prefix needed)
# Alt-arrow ဖြင့် panes လှည့်ပါ (prefix မလို)
bind -n M-Left select-pane -L
bind -n M-Right select-pane -R
bind -n M-Up select-pane -U
bind -n M-Down select-pane -D

# Start windows and panes at 1
set -g base-index 1
setw -g pane-base-index 1

# Better colors
set -g default-terminal "tmux-256color"
set -ga terminal-overrides ",*256col*:Tc"

# Status bar
set -g status-style 'bg=#333333 fg=#ffffff'
set -g status-left '#[fg=green]#S '
set -g status-right '#[fg=yellow]%Y-%m-%d %H:%M'

# Mouse support (for resizing panes)
set -g mouse on

# Reload config
bind r source-file ~/.tmux.conf \; display "Config reloaded!"
EOF
```

### Day-to-Day Tmux Workflow / နေ့စဉ် Tmux Workflow

```bash
# Start a named session
# အမည်ပေးထားတဲ့ session စပါ
tmux new -s dev

# Inside tmux:
# Ctrl-a |    → Split vertically (editor left, terminal right)
# Ctrl-a -    → Split horizontally
# Ctrl-a c    → New window (like a tab)
# Ctrl-a n    → Next window
# Ctrl-a d    → Detach (session keeps running in background)

# Reattach later (even after SSH disconnect)
# နောက်မှ ပြန်ဆက်ပါ (SSH disconnect ဖြစ်သွားရင်တောင်)
tmux attach -t dev
```

### Recommended Layout for Rust Development / Rust Development အတွက် အကြံပြုထားသော Layout

```
┌─────────────────────┬───────────────────┐
│                     │                   │
│   Helix/Neovim      │   cargo build     │
│   src/main.rs       │   cargo test      │
│                     │                   │
│                     ├───────────────────┤
│                     │                   │
│                     │   git status      │
│                     │   git log         │
│                     │                   │
└─────────────────────┴───────────────────┘
     Editor (70%)          Terminal (30%)
```

---

## 6.5 Productivity Tips for Low-Resource Machines

## အရင်းအမြစ် နည်းတဲ့ Machines အတွက် Productivity Tips

```bash
# 1. Use cargo-watch for auto-recompilation
# Auto-recompilation အတွက် cargo-watch သုံးပါ
cargo install cargo-watch
cargo watch -x check -x test -x run
# Runs `cargo check`, `test`, and `run` on every file save

# 2. Use ripgrep instead of grep (10x faster)
# grep အစား ripgrep သုံးပါ (10x ပိုမြန်)
sudo apt install ripgrep
rg "fn main" --type rust

# 3. Use fd instead of find (simpler syntax, faster)
# find အစား fd သုံးပါ (syntax ပိုရိုးပြီး ပိုမြန်)
sudo apt install fd-find
fd "\.rs$" src/

# 4. Use zoxide instead of cd (learns your habits)
# cd အစား zoxide သုံးပါ (သင့်အလေ့အထကို သင်ယူပေးပါတယ်)
# Add to ~/.bashrc:
eval "$(zoxide init bash)"
# Then: z project  → jumps to ~/projects/my-rust-app

# 5. Use starship prompt (fast, informative)
# Starship prompt သုံးပါ (မြန်ပြီး အချက်အလက်ပြည့်)
curl -sS https://starship.rs/install.sh | sh
echo 'eval "$(starship init bash)"' >> ~/.bashrc

# 6. Monitor resources while compiling
# Compile လုပ်တဲ့အခါ resources စောင့်ကြည့်ပါ
htop  # or btop for a prettier view
```

---

## Module 6 Summary / မော်ဂျူး ၆ အနှစ်ချုပ်

| Tool | Purpose / ရည်ရွယ်ချက် | RAM | Install |
|------|------|-----|---------|
| Helix | Terminal editor (out of box) | ~30 MB | `apt install helix` |
| Neovim | Terminal editor (customizable) | ~20 MB | `apt install neovim` |
| Tmux | Terminal multiplexer | ~5 MB | `apt install tmux` |
| ripgrep | Fast code search | ~5 MB | `apt install ripgrep` |
| cargo-watch | Auto-recompile on save | ~10 MB | `cargo install cargo-watch` |

**Total RAM: ~70 MB** vs VS Code at ~500 MB. That's **430 MB freed** for your Rust compiler.

စုစုပေါင်း RAM: ~70 MB vs VS Code ~500 MB။ Rust compiler အတွက် **430 MB လွတ်သွားပါတယ်**။

---

## Congratulations! / ဂုဏ်ပြုပါတယ်!

You've completed all 6 modules. Here's your cheat sheet:

Module ၆ ခု အားလုံးပြီးပါပြီ။ ဒါက သင့်ရဲ့ cheat sheet ပါ:

```
DAILY WORKFLOW CHEAT SHEET / နေ့စဉ် Workflow

1. git pull origin main              # Start fresh
2. git checkout -b feature/my-thing  # Create branch
3. hx src/                           # Edit in Helix
4. cargo watch -x check              # Auto-check
5. git add -A && git commit -m "feat: ..."  # Commit
6. git push origin feature/my-thing  # Push
7. gh pr create                      # Open PR
8. CI runs automatically ✅
```

**မှတ်ချက်:** Tools တွေက အရေးကြီးပေမယ့် workflow က ပိုအရေးကြီးပါတယ်။ ဒီ tutorial မှာ သင်ယူခဲ့တဲ့ practices တွေကို နေ့တိုင်း လေ့ကျင့်ပါ။ ရက်သတ္တပတ်အနည်းငယ်ကြာရင် muscle memory ဖြစ်သွားပါလိမ့်မယ်။

---

*Happy coding! / Coding ပျော်ရွှင်ပါစေ!*
