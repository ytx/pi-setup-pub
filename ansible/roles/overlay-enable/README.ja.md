# overlay-enable

[English](README.md)

読み取り専用のルート＋overlay ファイルシステムで動くように整え、overlay を有効にして
リブートする。Playbook の**最後**（`post_tasks`）に置き、最初に
[overlay-disable](../overlay-disable/README.ja.md) を置く:

```yaml
  post_tasks:
    - name: Enable the overlay filesystem
      ansible.builtin.include_role:
        name: overlay-enable
```

すること:

- swap を止める。Debian 13 以降（`rpi-swap`）では drop-in
  `/etc/rpi/swap.conf.d/90-overlay.conf` に `Mechanism=none` と書き、生成される
  ユニットには触らない（以前の版が mask していれば外す）。初回起動の既定 `zram+file` が作った
  `/var/swap` は消す。`overlay_keep_zram: true` なら
  `Mechanism=zram`: RAM 上の圧縮 swap で、カードには何も書かない（idle ページを
  ファイルに書き戻す `zram+file` にはしない）。古いリリースでは dphys-swapfile を止め、
  systemd-zram-generator の zram ユニットを mask する（起動のたびに作り直されるため）
- initramfs で `overlay` モジュールを読み込む。Pi のカーネルによっては overlayroot の
  フックが自分で読み込めず、overlay なしで起動してしまう
- `/etc/overlayroot.conf` を `overlayroot=""` にしておき、`raspi-config` が書き換える
  カーネルのコマンドラインだけで決まるようにする（そうしないとどうなるかは
  [overlay-disable](../overlay-disable/README.ja.md)）
- rsyslog に流量制限をかけ、ログで RAM が埋まらないようにする
- `systemd-remount-fs.service` を `/` が読み取り専用のときだけ動かす。overlay では
  カーネルが `/` のマウントし直しを拒むのでユニットが失敗し、NetworkManager が
  起動しない（ネットワークが無くなる）。mask すると overlay なしの起動が壊れる
- overlay を有効にし（`raspi-config nonint do_overlayfs 0`）、`/boot/firmware` は
  書き込めるままにする（[config-persistence](../config-persistence/README.ja.md) 用）
- リブートする

## 変数

| 変数 | 初期値 | |
|---|---|---|
| `overlay_enabled` | `true` | `false` なら上のことは何もせず、リブートだけする。変更を続ける開発用ボード向け |
| `overlay_keep_zram` | `false` | Debian 13 以降: swap を無くす代わりに zram の swap を残す。RAM の少ないボード向け |
| `overlay_zram_ratio` | `0.5` | その大きさ（RAM に対する倍率。rpi-swap の `RamMultiplier`） |

## 確認した環境

Debian 13（trixie）ベースの Raspberry Pi OS。Pi Zero W、3B、4B、5。
