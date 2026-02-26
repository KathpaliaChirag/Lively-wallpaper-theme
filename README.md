# Terminal Setup

A complete guide to setting up a clean, functional, and good looking terminal on Windows. This covers both PowerShell and WSL. Everything here is free and takes about an hour to set up.

---

## Why

Spending 8+ hours a day in a plain black CMD window is rough. This setup gives you a prompt that actually shows useful info, file listings with icons, a system monitor dashboard, split panes, smart autocomplete, and a bunch of other things that make the experience noticeably better.

---

## Requirements

- Windows 10 or 11
- Internet connection

---

## Part 1 — Windows Terminal and PowerShell

### Windows Terminal

```powershell
winget install Microsoft.WindowsTerminal
```

Replaces CMD and the default PowerShell window. Supports tabs, transparency, themes, and custom profiles.

### PowerShell 7

The default Windows PowerShell is old. Install the current version:

```powershell
winget install Microsoft.PowerShell
```

After this you will see two PowerShell entries in Windows Terminal's dropdown. The new one has a black icon. Use that one.

### JetBrainsMono Nerd Font

Required for icons to render correctly. Without this you get weird squares everywhere.

```powershell
winget install -e --id DEVCOM.JetBrainsMonoNerdFont
```

After installing, go to Windows Terminal > Settings > Profiles > Defaults > Appearance > Font face and set it to `JetBrainsMono Nerd Font`.

### Oh My Posh

Gives you a proper prompt with segments showing current folder, git branch, time, and exit status.

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('https://ohmyposh.dev/install.ps1'))
```

Add to your PowerShell profile:

```powershell
notepad $PROFILE
```

```powershell
oh-my-posh init pwsh | Invoke-Expression
```

### PowerShell Modules

Three modules that make PowerShell actually pleasant to use.

```powershell
Install-Module -Name Terminal-Icons -Repository PSGallery -Force -Scope CurrentUser
Install-Module PSReadLine -Force -SkipPublisherCheck -Scope CurrentUser
Install-Module -Name PSFzf -Force -Scope CurrentUser
```

Add to `$PROFILE`:

```powershell
# icons on ls
Import-Module Terminal-Icons

# history autocomplete with dropdown
Set-PSReadLineOption -PredictionSource History
Set-PSReadLineOption -PredictionViewStyle ListView
Set-PSReadLineKeyHandler -Key Tab -Function MenuComplete

# fuzzy history search
Import-Module PSFzf
Set-PsFzfOption -PSReadlineChordProvider 'Ctrl+t'
Set-PsFzfOption -PSReadlineChordReverseHistory 'Ctrl+r'

oh-my-posh init pwsh | Invoke-Expression
```

After this, `ls` shows file type icons. Pressing up arrow gives a dropdown of matching history. Ctrl+R opens fuzzy history search.

### Color Theme

Go to Windows Terminal > Settings > Color schemes > Add new. Name it whatever and set:

- Background: `#1E1E2E`
- Foreground: `#CDD6F4`

Then go to Profiles > Defaults > Appearance, set the color scheme, drop opacity to around 85%, and enable Acrylic. Gives a dark background with a slight transparency effect.

---

## Part 2 — WSL Setup

WSL is Ubuntu running inside Windows. Most of the good tools live here.

### Install WSL

```powershell
wsl --install
```

Restart your PC. Open Windows Terminal > dropdown > Ubuntu. Set a username and password.

### Update packages

```bash
sudo apt update && sudo apt upgrade -y
```

### btop

System monitor that shows CPU cores, RAM, GPU, network, and running processes all at once in real time.

```bash
sudo apt install btop -y
```

Run with `btop`. Press `q` to exit.

### Starship

Shows how long each command took and whether it succeeded or failed. Useful when running long builds or simulations.

```bash
curl -sS https://starship.rs/install.sh | sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(starship init bash)"' >> ~/.bashrc
source ~/.bashrc
```

Create config:

```bash
mkdir -p ~/.config && nano ~/.config/starship.toml
```

```toml
scan_timeout = 30

[cmd_duration]
min_time = 500
format = "took [$duration](bold yellow) "

[status]
disabled = false
symbol = "x "
success_symbol = "ok "
```

After this every command shows the duration and exit status.

### pv

Adds a real progress bar to any command that does not have one built in.

```bash
sudo apt install pv -y
```

Usage:

```bash
pv largefile.iso > destination.iso
# 45% [=====>    ] 2.3GB/s ETA 0:00:12
```

### zsh + Oh My Zsh

Better shell. Commands turn green when valid and red when invalid as you type. Ghost text suggests previous commands.

```bash
sudo apt install zsh -y
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Say y when asked to set zsh as default.

Install plugins:

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

Edit `~/.zshrc`, find `plugins=(git)` and change to:

```bash
plugins=(git zsh-autosuggestions zsh-syntax-highlighting)
```

Add at the bottom:

```bash
eval "$(starship init zsh)"
```

Then `source ~/.zshrc`.

### fzf

Fuzzy finder. Ctrl+R gives you an interactive search through your entire command history instead of cycling through one by one.

```bash
sudo apt install fzf -y
echo 'source /usr/share/doc/fzf/examples/key-bindings.zsh' >> ~/.zshrc
echo 'source /usr/share/doc/fzf/examples/completion.zsh' >> ~/.zshrc
source ~/.zshrc
```

### bat and eza

`bat` is `cat` with syntax highlighting and line numbers. `eza` is `ls` with colors and file type icons.

```bash
sudo apt install bat eza -y
echo "alias cat='batcat'" >> ~/.zshrc
echo "alias ls='eza --icons'" >> ~/.zshrc
echo "alias ll='eza --icons -la'" >> ~/.zshrc
source ~/.zshrc
```

### zoxide

Smarter `cd`. Learns which folders you visit and lets you jump to them from anywhere by partial name.

```bash
curl -sSfL https://raw.githubusercontent.com/ajeetdsouza/zoxide/main/install.sh | sh
sed -i '/zoxide/d' ~/.zshrc
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(zoxide init zsh)"' >> ~/.zshrc
source ~/.zshrc
```

Navigate somewhere once normally, then from anywhere:

```bash
z projectname
```

### tmux

Split terminal panes. Run btop in one pane and work in the other.

```bash
sudo apt install tmux -y
tmux
```

Key bindings (Ctrl+B is the prefix, press it before each command):

| Action | Keys |
|--------|------|
| Split side by side | Ctrl+B then % |
| Split top and bottom | Ctrl+B then " |
| Switch pane | Ctrl+B then arrow key |
| Zoom pane fullscreen | Ctrl+B then z |
| New window | Ctrl+B then c |
| Detach | Ctrl+B then d |

Catppuccin theme for the status bar:

```bash
cat > ~/.tmux.conf << 'EOF'
set -g status-style 'bg=#1e1e2e fg=#cdd6f4'
set -g status-left '#[bg=#89b4fa fg=#1e1e2e bold] #S #[default] '
set -g status-right '#[bg=#a6e3a1 fg=#1e1e2e] %H:%M #[bg=#89b4fa fg=#1e1e2e] %d-%b '
set -g pane-border-style fg=#45475a
set -g pane-active-border-style fg=#89b4fa
set -g window-status-current-style 'bg=#cba6f7 fg=#1e1e2e bold'
EOF
tmux source ~/.tmux.conf
```

### neofetch and pokemon-colorscripts

Shows system info and a random Pokemon every time you open the terminal.

```bash
sudo apt install neofetch -y
git clone https://gitlab.com/phoneybadger/pokemon-colorscripts.git
cd pokemon-colorscripts && sudo ./install.sh && cd ~
```

Add to bottom of `~/.zshrc`:

```bash
neofetch
pokemon-colorscripts --random
```

### lazygit

Visual git interface inside the terminal. Stage files, commit, push, manage branches without typing git commands manually.

```bash
LAZYGIT_VERSION=$(curl -s "https://api.github.com/repos/jesseduffield/lazygit/releases/latest" | grep -Po '"tag_name": "v\K[^"]*')
curl -Lo lazygit.tar.gz "https://github.com/jesseduffield/lazygit/releases/latest/download/lazygit_${LAZYGIT_VERSION}_Linux_x86_64.tar.gz"
tar xf lazygit.tar.gz lazygit
sudo install lazygit /usr/local/bin
rm lazygit.tar.gz lazygit
```

Run with `lazygit` inside any git repo.

### Extras

```bash
sudo apt install cmatrix cbonsai tty-clock -y
```

Add aliases to `~/.zshrc`:

```bash
alias matrix='cmatrix -b -C cyan'
alias bonsai='cbonsai -l -t 0.1'
alias clock='tty-clock -c -C 4'
```

`matrix` runs the Matrix rain. `bonsai` grows a bonsai tree in real time. `clock` shows a big ASCII clock. None of these are useful. All of them are worth having.

---

## Tools Summary

| Tool | Side | Purpose |
|------|------|---------|
| Windows Terminal | Windows | Terminal app |
| PowerShell 7 | Windows | Modern PowerShell |
| JetBrainsMono Nerd Font | Windows | Icons in terminal |
| Oh My Posh | Windows | Prompt styling |
| Terminal-Icons | Windows | File icons on ls |
| PSReadLine | Windows | History autocomplete |
| PSFzf | Windows | Fuzzy history search |
| zsh + Oh My Zsh | WSL | Better shell |
| Starship | WSL | Command duration and status |
| zsh-autosuggestions | WSL | Ghost text suggestions |
| zsh-syntax-highlighting | WSL | Live command validation |
| fzf | WSL | Fuzzy search |
| bat | WSL | cat with highlighting |
| eza | WSL | ls with icons |
| zoxide | WSL | Smart cd |
| tmux | WSL | Split panes |
| btop | WSL | System monitor |
| pv | WSL | Progress bars |
| neofetch | WSL | System info on open |
| pokemon-colorscripts | WSL | Random Pokemon on open |
| cmatrix | WSL | Matrix rain |
| cbonsai | WSL | ASCII bonsai |
| tty-clock | WSL | ASCII clock |
| lazygit | WSL | Visual git UI |

---

## Color Scheme

Everything uses Catppuccin Mocha. Background `#1E1E2E`. Easy on the eyes during long sessions and consistent across the terminal, tmux bar, and prompt.

---

## References

- https://ohmyposh.dev/docs/themes
- https://www.nerdfonts.com
- https://windowsterminalthemes.dev
- https://github.com/catppuccin/catppuccin
- https://starship.rs/config
