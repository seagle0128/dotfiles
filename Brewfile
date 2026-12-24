# Taps
tap "d12frosted/emacs-plus"

# Utilities
brew "bat"
brew "bottom"
brew "btop"
brew "coreutils"
brew "duf"
brew "dust"
brew "eza"
brew "fastfetch"
brew "fd"
brew "fzf"
brew "git-delta"
brew "gitui"
brew "go"
brew "gping"
brew "hyperfine"
brew "mas"
brew "mpg123"
brew "procs"
brew "ripgrep"
brew "rust"
brew "sd"
brew "starship"
brew "tealdeer"
brew "tmux"                     # zellij
brew "topgrade"
brew "watchexec"
brew "yazi"
brew "zoxide"

# LSP
brew "bash-language-server"
brew "dockerfile-language-server"
brew "gopls"
brew "python-lsp-server"
brew "rust-analyzer"
brew "typescript-language-server"
brew "vscode-langservers-extracted"
brew "yaml-language-server"

# Misc
# brew "neovim"

tap "tinypkg/tap", trusted: true
brew "snout"                    # rime-wanxiang-updater

# Casks
if MacOS.version >= :tahoe       # 26
  cask "brewui"
else
  cask "caskhub"                # wailbrew, applite
end

cask "hiddenbar" unless MacOS.version >= :golden_gate # 27

tap "d12frosted/emacs-plus", trusted: true
cask "emacs-plus-app"

# cask "font-caskaydia-cove-nerd-font"
cask "font-fira-code-nerd-font"
# cask "font-hack-nerd-font"
cask "font-lxgw-neoxihei"
cask "font-lxgw-wenkai"
cask "font-sf-mono"
cask "font-symbols-only-nerd-font"

cask "crisp"                    # better-display
# cask "fliqlo"                   # screensaver
cask "foobar2000"

# cask "karabiner-elements"
cask "keycastr"
cask "licecap"
# cask "maccy"
# cask "macgesture"
cask "maczip"
cask "mos"
# cask "paper"                    # wallpaper
cask "tinycast"                 # raycast
cask "squirrel-app"
# cask "upscayl"
cask "youdaodict"
