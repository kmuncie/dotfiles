# Homebrew dependency manifest for the personal macOS profile.
# Install with `brew bundle`. Transitive build deps are intentionally omitted —
# Homebrew pulls them in automatically as dependencies of the formulae below.

# ------------------------------------------------------------------------------
# Taps
# ------------------------------------------------------------------------------
tap "common-fate/granted"
tap "jandedobbeleer/oh-my-posh"
tap "teamookla/speedtest"

# ------------------------------------------------------------------------------
# Shell / dotfile tooling
# ------------------------------------------------------------------------------
brew "antidote"               # zsh plugin manager (.zshrc)
brew "bash"                   # modern bash (macOS ships 3.2)
brew "bash-completion"
brew "stow"                   # symlink manager (install.sh)
brew "jandedobbeleer/oh-my-posh/oh-my-posh"  # prompt theme

# ------------------------------------------------------------------------------
# Core CLI replacements (GNU tools + modern alternatives)
# ------------------------------------------------------------------------------
brew "coreutils"             # GNU ls/dircolors (.dir-colors)
brew "vivid"                 # LS_COLORS generator (catppuccin-mocha theme)
brew "gnu-sed"
brew "grep"                  # GNU grep
brew "bat"                   # cat with syntax highlighting
brew "fd"                    # find alternative
brew "ripgrep"               # rg
# brew "the_silver_searcher" # ag — superseded by ripgrep; re-enable if you want the `ag` alias
brew "fzf"                   # fuzzy finder
brew "jq"                    # JSON processor
brew "wget"
brew "rename"

# ------------------------------------------------------------------------------
# Editors / multiplexer
# ------------------------------------------------------------------------------
brew "neovim"                # LazyVim config in .config/nvim
brew "vim"
brew "tmux"

# ------------------------------------------------------------------------------
# Git / version control
# ------------------------------------------------------------------------------
brew "git"
brew "git-delta"             # diff pager (.gitconfig)
brew "gh"                    # GitHub CLI

# ------------------------------------------------------------------------------
# GPG / YubiKey commit signing
# ------------------------------------------------------------------------------
brew "gnupg"
brew "pinentry-mac"
brew "ykman"
brew "ykpers"

# ------------------------------------------------------------------------------
# Cloud / infra
# ------------------------------------------------------------------------------
brew "awscli"
# brew "azure-cli"           # unused: ADO scripts call the REST API with curl; now a cask
brew "common-fate/granted/granted"  # AWS role assumption (assume function)
brew "teamookla/speedtest/speedtest"
brew "iperf3"
brew "rclone"                # CLI sync/copy to NAS (CopyParty WebDAV); NOTE: Homebrew
                             # build has no FUSE `mount` — use web UI or `rclone copy`,
                             # see echocherry-nas-docs/docs/copyparty-fileserver.md

# ------------------------------------------------------------------------------
# Languages / build toolchains
# ------------------------------------------------------------------------------
brew "go"
brew "uv"                    # python package manager (manages its own pythons)
# brew "python@3.9"          # EOL; uv handles pythons now — re-enable if a tool pins 3.9
# brew "ruby"                # cocoapods pulls its own ruby as a dependency
# brew "llvm@16"             # old pinned LLVM, likely a stale build dep — re-enable if a build needs it
brew "cmake"
# brew "automake"            # autotools build dep, rarely used standalone
# brew "bison"               # parser generator build dep, rarely used standalone
brew "shellcheck"            # shell linting (bootstrap.sh, install.sh, setup-ai-tools.sh)

# ------------------------------------------------------------------------------
# iOS / macOS app toolchain (Tauri mobile)
# ------------------------------------------------------------------------------
# Required by Tauri's iOS pipeline, not optional extras: `tauri ios init`
# generates gen/apple/{project.yml,Podfile} in each project, and cargo-mobile2
# shells out to xcodegen and pod to turn those into a buildable .xcodeproj.
# Confirmed present in jw-library, team-times, and tauri-plugin-icloud-kvs.
# (Was previously commented out as "legacy, superseded by SPM" -- true for
# hand-written Xcode projects, but Tauri still generates a Podfile regardless.)
brew "cocoapods"             # gen/apple/Podfile -> `pod install`
brew "xcodegen"              # gen/apple/project.yml -> .xcodeproj
# Physical-device deploy only; drop both if you build to the simulator only.
brew "ios-deploy"            # install/launch on a tethered device
brew "libimobiledevice"      # device discovery (idevice_id et al.)

# ------------------------------------------------------------------------------
# Media / documents / fonts
# ------------------------------------------------------------------------------
brew "ffmpeg"
brew "imagemagick"
brew "yt-dlp"
brew "pandoc"
brew "poppler"               # pdftotext, pdfinfo
brew "csvkit"
# brew "epubcheck"           # ebook validator — niche, re-enable for epub work
# brew "fontforge"           # font editor — niche, re-enable for font work
# brew "ttfautohint"         # font hinting — niche, pairs with fontforge

# ------------------------------------------------------------------------------
# Misc
# ------------------------------------------------------------------------------
# brew "neofetch"           # discontinued upstream (2024) — consider `fastfetch`; `neofetch` alias breaks until re-enabled
brew "mas"                   # Mac App Store CLI (for mas entries below)
brew "asimov"                # excludes node_modules/target/etc from Time Machine
brew "duti"                  # set default apps for file types (.md -> Sublime Text)

# ------------------------------------------------------------------------------
# Local LLM tooling
# ------------------------------------------------------------------------------
brew "llama.cpp"             # local GGUF inference (llama-server, llama-cli)
brew "hf"                    # huggingface.co model downloads

# ------------------------------------------------------------------------------
# Casks (GUI apps)
# ------------------------------------------------------------------------------
cask "1password"
cask "1password-cli"
cask "anki"
cask "artisan"
cask "balenaetcher"
cask "betterdisplay"
cask "calibre"
cask "claude"
cask "claude-code"
cask "discord"
# cask "docker-desktop"     # replaced by OrbStack (provides docker engine + CLI); re-enable if you leave OrbStack
cask "figma"
cask "firefox@developer-edition"
cask "font-iosevka-nerd-font"
cask "google-chrome"
cask "google-chrome@canary"
cask "grandperspective"
cask "herdr-app"            # desktop app for terminals and coding agents
cask "imageoptim"
cask "iterm2"
cask "maccy"
cask "macpacker"             # archive manager (zip/rar/7z/etc.)
cask "macparakeet"           # local speech-to-text / meeting transcription
# cask "mactex"            # ~5GB TeX distribution — re-enable if you need LaTeX
cask "microsoft-auto-update"
cask "microsoft-onenote"
cask "microsoft-outlook"
cask "microsoft-teams"
# cask "mullvad-vpn"
cask "nextcloud"
cask "obsidian"
cask "orbstack"
cask "rectangle"
cask "runelite"
cask "shottr"
cask "slack"
cask "spotify"
cask "steam"
cask "sublime-text"
cask "tailscale-app"
cask "visual-studio-code"
cask "vlc"
cask "wezterm"
cask "whatsapp"
cask "xld"
cask "yubico-authenticator"
cask "zoom"

# ------------------------------------------------------------------------------
# Mac App Store apps (require `mas` + signed-in App Store)
# Find IDs with: mas search "App Name"
# ------------------------------------------------------------------------------
mas "1Blocker",           id: 1365531024
mas "FirstSeed Calendar", id: 1348617240
# MacFamilyTree 11: direct download from Synium (not the App Store build), install by hand.
# mas "MacFamilyTree 11",   id: 6480510488
mas "Things",             id: 904280696
mas "Transporter",        id: 1450874784
mas "Weathergraph",       id: 1501958576
# Xcode: usually installed direct from Apple Developer (or via `xcodes`), not mas.
# mas "Xcode", id: 497799835
# JW Library: install from the Mac App Store by hand (not resolvable via mas search).
