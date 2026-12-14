# Full dev-container CLI tool list. Installed to the container's own
# Homebrew at /home/linuxbrew/.linuxbrew (container rootfs, not shared with
# the host). The host uses Brewfile.host instead - maintenance tools only.
#
# Run with: brew bundle --file=~/dotfiles/Brewfile (inside the container)
#
# Not listed here: GUI apps (flatpak - see distrobox/host-packages.txt) and
# terminal emulators (native packaging - see bootstrap-host.sh), since both
# need OS-level integration that Homebrew on Linux doesn't provide.

# --- shell & terminal ---
brew "zsh"
brew "tmux"
brew "fzf"
brew "ripgrep"
brew "bat"
brew "fd"
brew "tree"
brew "direnv"

# --- editor (neovim is primary editor - config in .config/nvim) ---
# known-good: v0.11.6 (WSL, Oct 2026) - LSPs/linters confirmed working against
# this version + the pinned .config/nvim/lazy-lock.json. If an upgrade breaks
# LSPs/linters, see MIGRATION.md for how to reinstall this exact version.
brew "neovim"
# required by nvim-treesitter (:TSUpdate) to compile parsers
brew "tree-sitter-cli"
# required by Mason to install yaml-language-server (npm-based)
brew "node"

# --- vcs ---
brew "git"
brew "gh"
brew "lazygit"
brew "stow"

# --- cloud / k8s / IaC ---
brew "awscli"
brew "kubernetes-cli"
brew "helm"
brew "krew"
brew "tenv"
brew "docker-credential-helper-ecr"
brew "k9s"

# --- languages / runtimes ---
brew "go"
brew "rust"
brew "uv"

# --- misc cli ---
brew "jq"
brew "htop"
brew "ncdu"
brew "mc"
brew "ranger"
# wl-copy/wl-paste - needed for ranger's "yn" (yank name) etc. to reach the
# system clipboard under Wayland
brew "wl-clipboard"
brew "opencode"

# --- backup (host only - see backup/gdrive-backup.sh and MIGRATION.md) ---
brew "rclone"
