# macOS 配置

## 安裝 Homebrew 和 Tabby
1. Install package management and Tabby
   ```shell
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
   source ~/.zprofile
   
   brew install --cask tabby
   ```

## Homebrew 套件

1. Downloads Apps via package management
   ```shell
   export HOMEBREW_NO_ASK=1 # 略過每個 brew install 的確認提示
   # 命令列工具
   brew install iproute2mac
   brew install watch
   brew install coreutils
   brew install yq
   brew install jq
   brew install gnu-tar
   brew install gnu-sed
   brew install grep
   brew install trivy
   brew install k6
   brew install git
   brew install unar
   brew install tree
   brew install fd
   brew install ipcalc
   brew install tlrc
   brew install mmdbinspect
   brew install rsync
   brew install tcpdump
   brew install testssl
   brew install pnpm
   brew install gh
   brew install bitwarden-cli
   brew install direnv
   brew install gawk
   brew install kubectx
   brew install helm
   brew install oras
   brew install skopeo
   brew install geoipupdate
   brew install cloc
   brew install bat
   brew install sshpass
   brew install rename
   brew install glab
   brew install tmux
   brew install connect
   brew install starship
   brew install socat
   brew install ripgrep
   brew install gnu-which
   brew install hashicorp/tap/packer
   brew install neovim
   # brew install terragrunt
   brew install mtr
   brew install nmap
   brew install shellcheck
   brew install btop
   brew install kind
   brew install kubecolor/tap/kubecolor
   # brew install awscli
   brew install cloud-provider-kind
   brew install bind
   brew install dnspyre
   brew install mysql-client
   echo 'export PATH="/opt/homebrew/opt/mysql-client/bin:$PATH"' >> ~/.zshrc # keg-only，需手動加入 PATH
   brew install grc
   brew install gnu-time
   brew install flamegraph
   brew install wireshark
   brew install grype
   brew install tokei
   brew install git-filter-repo
   brew install luarocks
   brew install create-dmg
   brew install imagemagick
   brew install poppler
   brew install agent-browser
   brew install atlassian/acli/acli
   brew install googleworkspace-cli
   brew install ripgrep

   # GUI 應用程式 (cask)
   brew install --cask visual-studio-code
   brew install --cask bitwarden
   brew install --cask loop
   brew install --cask mitmproxy
   brew install --cask firefox --language=zh-TW
   brew install --cask brave-browser
   brew install --cask podman-desktop # Compose 透過 Podman Desktop 安裝的 docker-compose，以 `podman compose` 使用
   # brew install --cask thunderbird --language=zh-TW
   brew install --cask karabiner-elements
   brew install --cask monitorcontrol
   brew install --cask stats
   brew install --cask dbeaver-community
   # brew install --cask navicat-premium-lite
   # brew install --cask macs-fan-control
   brew install --cask remote-desktop-manager
   brew install --cask ghostty
   brew install --cask spotify
   brew install --cask aldente
   brew install --cask hiddenbar
   brew install --cask notion
   brew install --cask pingplotter
   brew install --cask betterdisplay
   brew install --cask snipaste
   # brew install --cask parsec
   # 搭配 freecad-mcp 進行 3d 列印元件設計
   # brew install --cask freecad
   # For macOS 26 to enable back Launchpad
   brew install --cask launchos
   brew install --cask chenwei791129/apps/launchpal
   # brew install --cask Sikarugir-App/sikarugir/sikarugir
   # brew install --cask utm
   brew install --cask keka
   brew install --cask iina
   brew install --cask appcleaner
   brew install --cask mcbopomofo # 小麥注音輸入法
   brew install --cask sourcetree
   brew install --cask gcloud-cli
   brew install --cask steipete/tap/codexbar
   brew install --cask tailscale-app
   brew install --cask discord
   brew install --cask herdr-app
   brew install --cask artcraft-launcher
   ```

## 安裝桌面應用
1. Downloads Apps（無 Homebrew cask 的 app）
   - [Podman](https://github.com/containers/podman/releases/latest/download/podman-installer-macos-arm64.pkg)
   - （選擇性安裝，有簡體中文需求時）[唯音輸入法（原威注音）](https://github.com/vChewing/vChewing-macOS)

1. Downloads Apps from Store
   - Microsoft To-Do
   - Line
   - Amphetamine

## Firefox 設置
1. Firefox Settings (about:config)
   - browser.tabs.loadBookmarksInTabs: true
   - browser.bookmarks.openInTabClosesMenu: false
   - network.websocket.delay-failed-reconnects: false

## 系統設置
1. System Settings
   - Speed up browsing on network shares
     ```shell
     defaults write com.apple.desktopservices DSDontWriteNetworkStores -bool TRUE
     # Verify
     defaults read com.apple.desktopservices DSDontWriteNetworkStores
     ```
   - 防止系統在電池模式下於休眠期間自動喚醒
     ```shell
     sudo pmset -b powernap 0
     sudo pmset -b tcpkeepalive 0
     pmset -g custom | grep 'AC Power:\|Battery Power:\|tcpkeepalive\|powernap'
     ```
   - 設定系統快速鍵：Cmd + E 顯示 Finder 搜尋視窗、Cmd + Shift + S 拷貝所選區域截圖至剪貼板
     ```shell
     # Cmd+E：顯示 Finder 搜尋視窗（鍵盤快速鍵 -> Spotlight，ID 65）
     defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 65 \
       '<dict><key>enabled</key><true/><key>value</key><dict><key>parameters</key><array><integer>101</integer><integer>14</integer><integer>1048576</integer></array><key>type</key><string>standard</string></dict></dict>'
     # Cmd+Shift+S：拷貝所選區域的圖片至剪貼板（鍵盤快速鍵 -> 截圖，ID 31）
     defaults write com.apple.symbolichotkeys AppleSymbolicHotKeys -dict-add 31 \
       '<dict><key>enabled</key><true/><key>value</key><dict><key>parameters</key><array><integer>115</integer><integer>1</integer><integer>1179648</integer></array><key>type</key><string>standard</string></dict></dict>'
     # 立即套用（私有工具；若未生效，登出再登入）
     /System/Library/PrivateFrameworks/SystemAdministration.framework/Resources/activateSettings -u
     ```
   - 設定 Open with VSCode（Finder 右鍵 → 快速動作 → Open with VSCode，等同 Automator 建立的快速動作）
     <details><summary>指令（建立 ~/Library/Services/Open with VSCode.workflow）</summary>

       ```shell
       wf="$HOME/Library/Services/Open with VSCode.workflow/Contents"
       mkdir -p "$wf"
       cat > "$wf/Info.plist" <<'PLIST_EOF'
       <?xml version="1.0" encoding="UTF-8"?>
       <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
       <plist version="1.0">
       <dict>
       	<key>NSServices</key>
       	<array>
       		<dict>
       			<key>NSBackgroundColorName</key>
       			<string>background</string>
       			<key>NSIconName</key>
       			<string>NSActionTemplate</string>
       			<key>NSMenuItem</key>
       			<dict>
       				<key>default</key>
       				<string>Open with VSCode</string>
       			</dict>
       			<key>NSMessage</key>
       			<string>runWorkflowAsService</string>
       			<key>NSSendFileTypes</key>
       			<array>
       				<string>public.item</string>
       			</array>
       		</dict>
       	</array>
       </dict>
       </plist>
       PLIST_EOF
       cat > "$wf/document.wflow" <<'WFLOW_EOF'
       <?xml version="1.0" encoding="UTF-8"?>
       <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
       <plist version="1.0">
       <dict>
       	<key>AMApplicationBuild</key>
       	<string>528</string>
       	<key>AMApplicationVersion</key>
       	<string>2.10</string>
       	<key>AMDocumentVersion</key>
       	<string>2</string>
       	<key>actions</key>
       	<array>
       		<dict>
       			<key>action</key>
       			<dict>
       				<key>AMAccepts</key>
       				<dict>
       					<key>Container</key>
       					<string>List</string>
       					<key>Optional</key>
       					<true/>
       					<key>Types</key>
       					<array>
       						<string>com.apple.cocoa.string</string>
       					</array>
       				</dict>
       				<key>AMActionVersion</key>
       				<string>2.0.3</string>
       				<key>AMApplication</key>
       				<array>
       					<string>Automator</string>
       				</array>
       				<key>AMParameterProperties</key>
       				<dict>
       					<key>COMMAND_STRING</key>
       					<dict/>
       					<key>CheckedForUserDefaultShell</key>
       					<dict/>
       					<key>inputMethod</key>
       					<dict/>
       					<key>shell</key>
       					<dict/>
       					<key>source</key>
       					<dict/>
       				</dict>
       				<key>AMProvides</key>
       				<dict>
       					<key>Container</key>
       					<string>List</string>
       					<key>Types</key>
       					<array>
       						<string>com.apple.cocoa.string</string>
       					</array>
       				</dict>
       				<key>ActionBundlePath</key>
       				<string>/System/Library/Automator/Run Shell Script.action</string>
       				<key>ActionName</key>
       				<string>執行Shell工序指令</string>
       				<key>ActionParameters</key>
       				<dict>
       					<key>COMMAND_STRING</key>
       					<string>open -a 'Visual Studio Code' "$@"</string>
       					<key>CheckedForUserDefaultShell</key>
       					<true/>
       					<key>inputMethod</key>
       					<integer>1</integer>
       					<key>shell</key>
       					<string>/bin/zsh</string>
       					<key>source</key>
       					<string></string>
       				</dict>
       				<key>BundleIdentifier</key>
       				<string>com.apple.RunShellScript</string>
       				<key>CFBundleVersion</key>
       				<string>2.0.3</string>
       				<key>CanShowSelectedItemsWhenRun</key>
       				<false/>
       				<key>CanShowWhenRun</key>
       				<true/>
       				<key>Category</key>
       				<array>
       					<string>AMCategoryUtilities</string>
       				</array>
       				<key>Class Name</key>
       				<string>RunShellScriptAction</string>
       				<key>InputUUID</key>
       				<string>B72373E9-1EA2-4E48-8571-3676371B34E8</string>
       				<key>Keywords</key>
       				<array>
       					<string>Shell</string>
       					<string>工序指令</string>
       					<string>指令</string>
       					<string>執行</string>
       					<string>Unix</string>
       				</array>
       				<key>OutputUUID</key>
       				<string>67899B25-D913-4836-B5B9-51939D782637</string>
       				<key>UUID</key>
       				<string>C2332465-45BA-4401-94E6-34F6C51F1297</string>
       				<key>UnlocalizedApplications</key>
       				<array>
       					<string>Automator</string>
       				</array>
       				<key>arguments</key>
       				<dict>
       					<key>0</key>
       					<dict>
       						<key>default value</key>
       						<integer>0</integer>
       						<key>name</key>
       						<string>inputMethod</string>
       						<key>required</key>
       						<string>0</string>
       						<key>type</key>
       						<string>0</string>
       						<key>uuid</key>
       						<string>0</string>
       					</dict>
       					<key>1</key>
       					<dict>
       						<key>default value</key>
       						<false/>
       						<key>name</key>
       						<string>CheckedForUserDefaultShell</string>
       						<key>required</key>
       						<string>0</string>
       						<key>type</key>
       						<string>0</string>
       						<key>uuid</key>
       						<string>1</string>
       					</dict>
       					<key>2</key>
       					<dict>
       						<key>default value</key>
       						<string></string>
       						<key>name</key>
       						<string>source</string>
       						<key>required</key>
       						<string>0</string>
       						<key>type</key>
       						<string>0</string>
       						<key>uuid</key>
       						<string>2</string>
       					</dict>
       					<key>3</key>
       					<dict>
       						<key>default value</key>
       						<string></string>
       						<key>name</key>
       						<string>COMMAND_STRING</string>
       						<key>required</key>
       						<string>0</string>
       						<key>type</key>
       						<string>0</string>
       						<key>uuid</key>
       						<string>3</string>
       					</dict>
       					<key>4</key>
       					<dict>
       						<key>default value</key>
       						<string>/bin/sh</string>
       						<key>name</key>
       						<string>shell</string>
       						<key>required</key>
       						<string>0</string>
       						<key>type</key>
       						<string>0</string>
       						<key>uuid</key>
       						<string>4</string>
       					</dict>
       				</dict>
       				<key>isViewVisible</key>
       				<integer>1</integer>
       				<key>location</key>
       				<string>309.000000:305.000000</string>
       				<key>nibPath</key>
       				<string>/System/Library/Automator/Run Shell Script.action/Contents/Resources/Base.lproj/main.nib</string>
       			</dict>
       			<key>isViewVisible</key>
       			<integer>1</integer>
       		</dict>
       	</array>
       	<key>connectors</key>
       	<dict/>
       	<key>workflowMetaData</key>
       	<dict>
       		<key>applicationBundleIDsByPath</key>
       		<dict/>
       		<key>applicationPaths</key>
       		<array/>
       		<key>inputTypeIdentifier</key>
       		<string>com.apple.Automator.fileSystemObject</string>
       		<key>outputTypeIdentifier</key>
       		<string>com.apple.Automator.nothing</string>
       		<key>presentationMode</key>
       		<integer>15</integer>
       		<key>processesInput</key>
       		<false/>
       		<key>serviceInputTypeIdentifier</key>
       		<string>com.apple.Automator.fileSystemObject</string>
       		<key>serviceOutputTypeIdentifier</key>
       		<string>com.apple.Automator.nothing</string>
       		<key>serviceProcessesInput</key>
       		<false/>
       		<key>systemImageName</key>
       		<string>NSActionTemplate</string>
       		<key>useAutomaticInputType</key>
       		<false/>
       		<key>workflowTypeIdentifier</key>
       		<string>com.apple.Automator.servicesMenu</string>
       	</dict>
       </dict>
       </plist>
       WFLOW_EOF
       # 重新整理服務選單（若右鍵選單未出現，登出再登入）
       /System/Library/CoreServices/pbs -update
       ```

     </details>

## Chrony 校時 (解決 macbook 過度放電導致日期跑掉)

```shell
# 安裝完後需要去 系統設定 > 一般 > 日期與時間，關閉自動同步
brew install --cask chronycontrol
# 安裝完後確認 chronyc 能夠正常執行
chronyc sources -v
# 編輯 config 新增以下配置 (立即強制跳到正確日期)
makestep 1.0 3
```

## Git 設置
1. Setup git alias
   ```shell
   git config --global alias.co checkout
   git config --global alias.b branch
   git config --global alias.c commit
   git config --global alias.s status
   git config --global alias.d diff
   git config --global alias.m merge
   git config --global alias.logg "log --graph --decorate --oneline --all"
   ```

1. Git setup
   ```shell
   git config --global user.name xxx
   git config --global user.email xxx
   git config --global pull.rebase true
   git config --global core.ignorecase true
   git config --global core.editor "code --wait"
   git config --global init.defaultBranch main
   git config --global init.defaultRefFormat main
   git config --global diff.algorithm histogram
   cat << EOL > ~/.gitignore
   *.log
   .DS_Store
   .vscode/
   .idea/
   vendor/
   node_modules/
   .venv/
   EOL
   git config --global core.excludesfile ~/.gitignore
   git config --global log.date iso
   git config --global push.followtags true
   git config --global push.autoSetupRemote true
   git config --global branch.sort -committerdate
   
   brew install git-delta
   git config --global core.pager delta
   git config --global interactive.diffFilter 'delta --color-only'
   git config --global delta.navigate true
   git config --global merge.conflictStyle zdiff3
   ```

## 配置 mise

統一管理 Go、Node.js、Bun、kubectl、Terraform 等工具版本（取代 goenv、nvm、asdf、tfenv）。mise 也能直接讀取 asdf 的 `.tool-versions`。

```shell
brew install mise
echo 'eval "$(mise activate zsh)"' >> ~/.zshrc
# 非互動環境（cron、不載入 .zshrc 的 IDE 工作）透過 shims 使用 mise 管理的工具
echo 'eval "$(mise activate zsh --shims)"' >> ~/.zprofile
source ~/.zshrc

# 讀取專案中其他工具的版本檔（預設關閉，需逐一開啟）
# go: .go-version, go.mod, go.work
mise settings add idiomatic_version_file_enable_tools go
# node: .nvmrc, .node-version, package.json
mise settings add idiomatic_version_file_enable_tools node
# bun: .bun-version, package.json
mise settings add idiomatic_version_file_enable_tools bun
# python: .python-version, .python-versions
mise settings add idiomatic_version_file_enable_tools python
# terraform: .terraform-version（tfenv 使用的版本檔）
mise settings add idiomatic_version_file_enable_tools terraform

# 全域預設版本（Go、Node.js、Bun 見各自段落）
mise use --global kubectl@latest
mise use --global terraform@latest
```

## 終端機設定
1. 配置 Ghostty <https://ghostty.zerebos.com/>
1. Font
   ```shell
   brew install --cask font-meslo-lg-nerd-font
   # ~/.config/ghostty/config
   font-family = MesloLGS Nerd Font
   ```
   Tabby：Settings -> Appearance -> Font 選擇 `MesloLGS Nerd Font`
1. direnv（已於 Homebrew 套件安裝）：進入有 `.envrc` 的目錄時自動載入環境變數
   ```shell
   echo 'eval "$(direnv hook zsh)"' >> ~/.zshrc
   ```
1. Starship（已於 Homebrew 套件安裝；需使用上方的 MesloLGS Nerd Font，否則無法正常顯示圖示）
   ```shell
   echo 'eval "$(starship init zsh)"' >> ~/.zshrc
   ```

## Python 開發環境
1. Python Version Tool Setup
```shell
# Install uv to ~/.local/bin
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install each python version (uv python 取代 pyenv)
uv python list
uv python install cpython3.15
uv python install cpython3.14
uv python install cpython3.13
uv python install cpython3.12
uv python pin --global 3.15
# 讓 mise 使用 uv 安裝的 Python，避免專案有 .python-version 時 mise 重複下載
mise sync python --uv
# (uv add 取代 pip)
# Install Global tool (install to ~/.local/bin/) (un tool 取代 pipx)
uv tool install ruff
uv tool install ty
uv tool install tcping
uv tool install httpie
uv tool install asitop
```

## Go 開發環境
1. Go Version Tool Setup
```shell
mise use --global go@latest
# 檔案大小分析工具 （e.g. gsa eol-scan-binary --format text）
brew install go-size-analyzer
```

## Rust 開發環境

Rust 在 macOS 上需要 Apple 的連結器與 macOS SDK。如果安裝 Homebrew 時已經裝好 Xcode Command Line Tools，或目前使用的是完整 Xcode，就不用再裝。先用 `xcrun --find clang` 和 `xcrun --sdk macosx --show-sdk-path` 確認；若尚未安裝 Apple 開發工具，再執行 `xcode-select --install`，等安裝完成後繼續。

使用 [rustup](https://rustup.rs/) 管理 Rust 工具鏈。預設安裝 stable，包含 `rustc`、`cargo`、`rustfmt` 和 Clippy；不必另外用 Homebrew 或 mise 安裝 Rust。

```shell
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"

rustc --version
cargo --version
cargo fmt --version
cargo clippy --version
```

VS Code 的 `rust-analyzer` 已列在下方擴充套件清單；需要用中斷點除錯時，再選裝 CodeLLDB（`vadimcn.vscode-lldb`）。

## PHP 開發環境

1. [PHP Version Manager](https://github.com/Thavarshan/phpvm)
   ```shell
   curl -o- https://raw.githubusercontent.com/Thavarshan/phpvm/main/install.sh | bash
   ```
   
1. Install PHP packages
   ```shell
   phpvm install 8.5
   phpvm install 8.4
   phpvm install 8.3
   phpvm install 8.2
   phpvm list
   phpvm use 8.2
   # Install Composer
   php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
   php -r "if (hash_file('sha384', 'composer-setup.php') === 'dac665fdc30fdd8ec78b38b9800061b4150413ff2e3b6f88543c636f7cd84f6db9189d43a81e5503cda447da73c7e5b6') { echo 'Installer verified'.PHP_EOL; } else { echo 'Installer corrupt'.PHP_EOL; unlink('composer-setup.php'); exit(1); }"
   php composer-setup.php
   php -r "unlink('composer-setup.php');"
   sudo mv composer.phar /usr/local/bin/composer
   ```

## 配置 VScode Extensions
1. Setup Microsoft Visual Studio Code Extensions via cli
   ```shell
   code --install-extension astral-sh.ty
   code --install-extension bmarkovic.haproxy
   code --install-extension caponetto.vscode-diff-viewer
   code --install-extension charliermarsh.ruff
   code --install-extension christian-kohler.path-intellisense
   code --install-extension codezombiech.gitignore
   code --install-extension drblury.protobuf-vsc
   code --install-extension eamodio.gitlens
   code --install-extension f5devcentral.vscode-f5
   code --install-extension fengtan.ldap-explorer
   code --install-extension firefox-devtools.vscode-firefox-debug
   code --install-extension github.vscode-github-actions
   code --install-extension github.vscode-pull-request-github
   code --install-extension golang.go
   code --install-extension google.gemini-cli-vscode-ide-companion
   code --install-extension gruntfuggly.todo-tree
   code --install-extension hashicorp.hcl
   code --install-extension hediet.vscode-drawio
   code --install-extension hogashi.crontab-syntax-highlight
   code --install-extension humao.rest-client
   code --install-extension iliazeus.vscode-ansi
   code --install-extension marp-team.marp-vscode
   code --install-extension mechatroner.rainbow-csv
   code --install-extension mikestead.dotenv
   code --install-extension mitchdenny.ecdc
   code --install-extension ms-azuretools.vscode-containers
   code --install-extension ms-ceintl.vscode-language-pack-zh-hant
   code --install-extension ms-kubernetes-tools.vscode-kubernetes-tools
   code --install-extension ms-python.debugpy
   code --install-extension ms-python.isort
   code --install-extension ms-python.python
   code --install-extension ms-python.vscode-python-envs
   code --install-extension ms-vscode-remote.remote-containers
   code --install-extension ms-vscode-remote.remote-ssh
   code --install-extension ms-vscode-remote.remote-ssh-edit
   code --install-extension ms-vscode.makefile-tools
   code --install-extension ms-vscode.powershell
   code --install-extension ms-vscode.remote-explorer
   code --install-extension ms-vscode.remote-server
   code --install-extension qwtel.sqlite-viewer
   code --install-extension redhat.ansible
   code --install-extension redhat.vscode-yaml
   code --install-extension rust-lang.rust-analyzer
   code --install-extension samuelcolvin.jinjahtml
   code --install-extension tamasfe.even-better-toml
   code --install-extension tomoki1207.pdf
   code --install-extension vscode-icons-team.vscode-icons
   code --install-extension vue.volar
   code --install-extension william-voyek.vscode-nginx
   code --install-extension yinfei.luahelper
   code --install-extension yzane.markdown-pdf
   ```

## 安裝本地 SSL 開發環境
1. Setup mkcert to setup local ssl develop env
   ```shell
   brew install mkcert
   brew install nss # if you use Firefox
   mkcert -install
   mkdir ~/certificate
   mkcert -cert-file ~/certificate/localhost.pem -key-file ~/certificate/localhost.key localhost "*.local.test" local.test 127.0.0.1 ::1
   mkcert -cert-file ~/certificate/kind.local.pem -key-file ~/certificate/kind.local.key "*.kind.local" kind.local 127.0.0.1 ::1
   ```

## 安裝 Node.js 開發環境
1. Node.js（由 mise 管理，見「配置 mise」）
   ```shell
   mise use --global node@lts
   ```
1. Bun（由 mise 管理，部分專案以 Bun 作為 runtime）
   ```shell
   mise use --global bun@latest
   # bun add -g 安裝的指令放在 ~/.bun/bin
   echo 'export PATH="$HOME/.bun/bin:$PATH"' >> ~/.zshrc
   ```
1. pnpm（已於 Homebrew 套件安裝）
   ```shell
   pnpm setup
   ```

## 安裝 AI 開發環境

MCPs
- Context7
- Chrome DevTools

CLIs
- Claude Code
- Codex Cli
- Pi Coding Agent

RTK
```shell
brew install rtk
```

Shell
```shell
# npx -y 也可以使用 pnpm dlx 代替
# Claude Code
curl -fsSL https://claude.ai/install.sh | bash
claude mcp add --scope user --transport http context7 https://mcp.context7.com/mcp
# Browser
claude mcp add --scope user chrome-devtools -- pnpm dlx chrome-devtools-mcp@latest --autoConnect
# Serena (Memory)
claude mcp add --scope user serena -- uvx --from git+https://github.com/oraios/serena serena start-mcp-server --enable-web-dashboard false --context=claude-code --project-from-cwd
# Atlassian MCP
claude mcp add atlassian --scope user \
    -e JIRA_URL=https://<your-site>.atlassian.net \
    -e JIRA_USERNAME="<your-email>" \
    -e JIRA_API_TOKEN="<your-atlassian-api-token>" \
    -e CONFLUENCE_URL=https://<your-site>.atlassian.net/wiki \
    -e CONFLUENCE_USERNAME="<your-email>" \
    -e CONFLUENCE_API_TOKEN="<your-atlassian-api-token>" \
    -- uvx mcp-atlassian
# Anthropics skills
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
# Freecad-mcp, see https://github.com/neka-nat/freecad-mcp
claude mcp add --scope user freecad -- uvx freecad-mcp
# Notion MCP
claude mcp add --scope user --transport http notion https://mcp.notion.com/mcp
# Slack
claude mcp add --transport http --scope user --client-id <your-slack-client-id> --callback-port 3118 slack https://mcp.slack.com/mcp
# obsidian skills
/plugin marketplace add kepano/obsidian-skills
/plugin install obsidian@obsidian-skills
# https://github.com/vercel-labs/agent-browser for 日常瀏覽作業（已於 Homebrew 套件安裝）
agent-browser install
pnpm dlx skills add vercel-labs/agent-browser

# grill-me skill
npx skills add -g -y mattpocock/skills --skill grill-with-docs grilling domain-modeling

# cloudflare security-audit-skill 找軟體漏洞
npx skills add https://github.com/cloudflare/security-audit-skill \
  --skill security-audit \
  --global

# https://github.com/microsoft/playwright-cli for 開發使用 (debug 功能豐富)
pnpm add -g @playwright/cli@latest
cd ~ && playwright-cli install --skills

# OpenAI Codex CLI
curl -fsSL https://chatgpt.com/codex/install.sh | sh

# Other MCPs
https://oraios.github.io/serena/02-usage/030_clients.html

# Other Skills
https://github.com/obra/superpowers
```

### Pi Coding Agent
```shell
# 以 bun 安裝（官方提供的安裝方式之一）；之後以 `pi update` 更新，會自動改用 bun
bun add -g --ignore-scripts @earendil-works/pi-coding-agent
# 為 Pi 安裝 rtk 擴充（寫入 ~/.pi/agent/extensions/rtk.ts）
rtk init -g --agent pi
pi install npm:pi-mcp-adapter
#pi install npm:pi-herdr-agents
pi install npm:pi-subagents
pi install npm:pi-codex-goal
# pi-simplify：上游 npm 版尚未包含 agent 可自行呼叫的 simplify tool（PR MattDevy/pi-extensions#185 未合併前）
# 請 agent 從 PR 分支手動整合：
#   repo: https://github.com/chenwei791129/pi-extensions-upstream
#   branch: feat/pi-simplify-tool-184（套件位於 packages/pi-simplify）
#   建置後以 npm pack 打包，解壓至 ~/.pi/agent/local-packages/pi-simplify，再執行：
#   pi install ~/.pi/agent/local-packages/pi-simplify
# PR 合併後改回：
# pi install npm:pi-simplify
pi install npm:@narumitw/pi-accounts
pi install npm:@narumitw/pi-usage
pi install npm:@gotgenes/pi-anthropic-auth
pi install npm:rpiv-todo
pi install npm:pi-lens
pi install npm:@chenwei791129/pi-local-settings
pi install npm:@piex-dev/dap
pi install npm:@dietrichgebert/ponytail
pi install npm:pi-jev-model-router
pi install npm:pi-antigravity

# 注意這個是不知名的專案，小心使用，需觀察
pi install npm:pi-process-monitor@2

f=~/.pi/agent/settings.json; t=$(mktemp "$f.XXXXXX") && jq -e '.defaultTools += (["+tool_search"] - (.defaultTools // []))' "$f" > "$t" && mv "$t" "$f"

# setup global AGENTS.md
vim ~/.pi/agent/AGENTS.md

# Setup mcps
vim ~/.agents/mcp.json

# set global settting
vim ~/.pi/agent/settings.json
```

### Claude plugins

```text
claude plugin
# obra/superpowers-marketplace
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
```

### Skills

```shell

```

## Other

- 中國翻牆：
  - Server: [Project X](https://xtls.github.io/), [Xray-core - GitHub](https://github.com/xtls/xray-core)
  - Client: [***v2rayN](https://github.com/2dust/v2rayN), [V2rayU](https://github.com/yanue/V2rayU), [V2RayXS](https://github.com/tzmax/V2RayXS), [OneXray](https://github.com/YuanDevTeam/OneXray)
