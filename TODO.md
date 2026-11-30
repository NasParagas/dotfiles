# TODO

## WSL での画像表示とクリップボード（#69, #70）

WSL 機での作業はユーザーが行う。スクリプトは `modules/scripts/bin/` にあり、`./install.sh <profile>` 後は `~/.local/bin` から呼べる。

### ユーザー

- [ ] WSL の dotfiles に `wsl-clipboard-image` ブランチを取り込み、WSL に sshd を立てる
  - `wsl.exe` で入った端末で `setup-sshd --wsl` を実行する。Windows 側の鍵の作成と登録もこれが行う
  - systemd が無効だと止まる。表示に従って `/etc/wsl.conf` を直してから再実行する
- [ ] 次の状態で `check-terminal-passthrough` を実行し、出力された表の行を #69 にコメントする
  | 状態 | 入り方 |
  | --- | --- |
  | `wsl.exe` 直接 | Windows 版 WezTerm の普段のタブ |
  | `wsl.exe` 直接 + herdr | 上で `herdr` を起動したペイン |
  | `wezterm ssh` | PowerShell などで `wezterm --config mux_enable_ssh_agent=false ssh <WSL のユーザー>@127.0.0.1:2222` |
  | `wezterm ssh` + herdr | 上で `herdr` を起動したペイン |
  | 比較用: Ubuntu 機 + herdr | 普段の環境（WSL でなくてよい） |
  - `wezterm ssh` で入れないときは、エラーをそのまま貼る（localhost forwarding か鍵の問題）
- [ ] WSL の端末をすべて閉じて10分ほど待ち、PowerShell で `wsl.exe -l -v` の STATE と、`wezterm ssh` で入れるかを #70 にコメントする（VM を起こしておく手段が要るかを決める）
- [ ] Mac と Ubuntu で `./install.sh <profile>` を実行して ImageMagick を入れ、画像を含む markdown を Neovim で開いて表示されるか確認する（Mac → SSH → Ubuntu も）
- [ ] 決める: WSL で使う profile（`server` / `desktop`）と、SSH ドメインを `default_domain` にするかキーバインドで開くか
- [ ] エージェントの作業がすべて済んだら、#70 のやること6の動作確認をする

### エージェント

- [ ] 切り分けの結果に合わせて #69 を直す（`modules/nvim/config/lua/config/options.lua`）
  | 結果 | 対応 |
  | --- | --- |
  | `wsl.exe` 直接でも OSC 52 が ok | OSC 52 を使う条件に `vim.fn.has("wsl") == 1` を足す |
  | `wezterm ssh` だけ ok | 主な経路は SSH ドメインに任せる。`wsl.exe` 直接の経路は win32yank を入れるか諦めるかをユーザーに確認する |
  | herdr を挟むと NG | herdr の設定を調べ、なければ upstream に報告する |
  | herdr なしの `wezterm ssh` でも NG | 原因を調べ直す |
- [ ] herdr で kitty graphics が NG なら、`modules/nvim/config/lua/plugins/writing/image.lua` の `cond` に herdr の中（`HERDR_ENV=1`）を足す
- [ ] ユーザーの「決める」が済んだら、`wezterm.lua` に Windows 用の `ssh_domains` を足す。あわせて、WSL 上の `wezterm.lua` を `dofile` で読むファイルを Windows 側に置くスクリプトを作る。WSL のユーザー名は Git 管理外の Lua ファイルに書き出す
  - 接続先は `localhost` ではなく `127.0.0.1` にする（`localhost` は `[::1]` に解決され、sshd に届かない）
  - Windows では `mux_enable_ssh_agent = false` にする（シンボリックリンクを作る権限がなく、エラーになる）
- [ ] SSH 経由で `DISPLAY` や Windows 側のコマンドが要る場面が出たら、シェルの WSL 対応をする（#70 のやること4）
