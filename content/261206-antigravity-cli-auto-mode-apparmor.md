---
title: "Antigravity CLI (agy) に auto モードがないと思っていたら Ubuntu の AppArmor に止められていただけだった"
date: 2026-12-06T09:10:00+09:00
draft: false
images:
- /ogp/261206-antigravity-cli-auto-mode-apparmor.png
tags:
- ubuntu
- apparmor
- antigravity
- ai
---

Ubuntu 24.04 以降で Antigravity CLI (`agy`) の `auto` モードが出てこない場合は、AppArmor による unprivileged user namespaces の制限が原因になっていることがある。

---

普段の開発環境（Ubuntu 26.04 LTS）に Homebrew Cask で Antigravity CLI (`agy`) を入れて使っているのだけど、`auto` モードが見当たらないので毎回のコマンド確認プロンプトがしんどい問題に悩まされていた。会社の同僚にも「`agy` は auto mode が使えないので使いにくい」と話してしまっていた。

`agy` の `auto` モードは、ワークスペース内のファイル編集やサンドボックス内のターミナルコマンドを自動承認し、サンドボックス外に出るコマンドも安全で可逆的なものなら確認なしで進めてくれるモード。危険または不可逆な操作のときだけ人間に確認を求めてくれるので、日常の開発ではこれがないとかなりつらい。

仕方ないので VM でサンドボックス環境を作って `--dangerously-skip-permissions` で動かすことを準備していたんだけど、`agy` 組み込みのサンドボックスがあるとのことで、まず最初にそれを試すことにした。`~/.gemini/antigravity-cli/settings.json` に `enableTerminalSandbox` と `toolPermission` を設定して再起動したところ、起動時に次の警告が出ているのに気づいた。

```text
Warning: 'auto' mode unavailable: AppArmor restricts unprivileged user namespaces
  (kernel.apparmor_restrict_unprivileged_userns = 1; fix: sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
  or add an AppArmor profile granting userns)
```

ドキュメントを確認すると、本来 `agy` は `v1.5.7` 以降の個人アカウントであれば最初から `auto` モードがデフォルトで使える仕様になっている。ただし `auto` モードは OS ネイティブの Terminal sandbox（Linux namespaces を使用）を前提としており、サンドボックスが利用不可と判定されると `auto` モード自体が非表示になって `default` モードへフォールバックするみたい。

- [Terminal sandbox - Antigravity](https://antigravity.google/docs/sandbox)
- [CLI commands - Antigravity](https://antigravity.google/docs/cli/reference)

Ubuntu 24.04 以降は `kernel.apparmor_restrict_unprivileged_userns = 1` が既定になっており、AppArmor プロファイルで明示的に `userns,` を許可されていないバイナリは unprivileged user namespace を作成できない。VS Code などの apt パッケージにはプロファイルが同梱されるが、Homebrew Cask（`/home/linuxbrew/.linuxbrew/Caskroom/antigravity-cli/.../antigravity`）や公式のインストールスクリプト（`~/.local/bin/agy`）で入れたバイナリにはプロファイルが付かないと思われ、起動時のサンドボックスチェックで弾かれていたみたい。

警告メッセージのとおり `sysctl -w kernel.apparmor_restrict_unprivileged_userns=0` でも動くが、ホスト全体の制限を外すより `agy` のバイナリだけに `userns` を許可する方が安全なので、Ubuntu 標準の `/etc/apparmor.d/code` に倣って `/etc/apparmor.d/antigravity-cli` を作成した。

```bash
sudo tee /etc/apparmor.d/antigravity-cli >/dev/null <<'EOF'
abi <abi/5.0>,
include <tunables/global>

profile antigravity-cli /home/linuxbrew/.linuxbrew/Caskroom/antigravity-cli/*/antigravity flags=(unconfined) {
  userns,
  @{exec_path} mr,
}
EOF
sudo apparmor_parser -r /etc/apparmor.d/antigravity-cli
```

バージョンディレクトリを `*` にしてあるので、`brew upgrade` でバージョンが上がってもそのまま効く。`flags=(unconfined)` は AppArmor による通常のファイルやネットワーク制限をかけず、名前付きプロファイルとして `userns,` だけを許可するための指定になっている。なお、公式の `install.sh` 経由で入れている場合はパスを `~/.local/bin/...` 側の実体バイナリに合わせる必要がある。

プロファイルを読み込んで `agy` を再起動したところ、警告が消えて無事に `auto` モードが有効になってくれた🥳

---

同僚に嘘情報を流布しまっていたのでまずい😇
