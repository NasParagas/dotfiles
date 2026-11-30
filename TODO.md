# TODO

## WSL での画像表示とクリップボード（#69, #70）

画像が出なかった原因は herdr の版の古さで、`herdr update` で直った。ConPTY は OSC 52 も kitty graphics も通していた。

### ユーザー

- [ ] WSL で、このブランチの Neovim から yank した内容が Windows のクリップボードに入るか確認する（herdr の中と外の両方）
- [ ] WSL の sshd を片付ける（`setup-sshd --wsl` は不要になったので削除した）
  ```sh
  sudo rm /etc/ssh/sshd_config.d/10-wsl.conf
  sudo systemctl disable --now ssh.socket ssh.service
  ```
  - Windows 側の `~/.ssh/id_ed25519` と、WSL の `~/.ssh/authorized_keys` に足した行は、ほかで使わなければ消す
- [ ] Mac と Ubuntu で `herdr update` と `./install.sh <profile>`（ImageMagick が入る）を実行し、画像を含む markdown を Neovim で開いて表示されるか確認する（Mac → SSH → Ubuntu も）

### エージェント

- [ ] 上の確認が済んだら、#70 を「herdr の更新で解決」として閉じる案と、#69 を閉じる PR の説明を用意する
