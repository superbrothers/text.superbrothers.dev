---
title: "Analogue 3D でコントローラの遅延や接続切れが起きたら HDMI ケーブルを疑うといい"
date: 2026-12-05T09:47:00+09:00
draft: false
images:
- /ogp/261205-analogue-3d-controller-delay-and-disconnects.png
tags:
- diary
- game
- hardware
---

Analogue 3D で Bluetooth コントローラの接続が不安定だったり遅延を感じる場合は、HDMI ケーブルをシールドの強い Ultra High Speed 認証のものに変えることをおすすめする。

---

![Analogue 3D と 8BitDo 64 コントローラ](/261205-analogue-3d-and-controller.webp)

[Analogue 3D (N64 の FPGA 互換機)](https://www.analogue.co/3d) を発売日に購入してから遊んでいるのだけど、Bluetooth 接続したコントローラ（Nintendo Switch Online の N64 コントローラと 8BitDo の 64 コントローラ）の挙動がおかしい問題に悩まされていた。

具体的には、本体との間に障害物（ローテーブルや自分の足など）が入ると急に操作を受け付けなくなったり、遮るものがなくても操作の遅延や引っかかりが頻発していた。最初は本体の Bluetooth の初期不良かアンテナ強度の問題かと思ったのだけど、解像度設定を 4K から 1080p に落とすと安定することに気づいた。

調べてみると、どうやら Analogue 3D は Bluetooth のアンテナ/部品が背面の HDMI ポート付近に配置されており、4K 出力時に HDMI ケーブルから漏れ出る電磁波が 2.4GHz 帯の Bluetooth 信号に干渉しているのが原因らしいことがわかった。

- [This HDMI cord from Amazon solved all my Bluetooth Connection Problems : r/AnalogueInc](https://www.reddit.com/r/AnalogueInc/comments/1rgvbmj/this_hdmi_cord_from_amazon_solved_all_my/)

付属の HDMI ケーブルは細くて取り回しはいいもののシールドが十分ではないようで、ケーブル自体がノイズを放射してしまっているようだった。

原因がわかったので、しっかりシールドされている HDMI 2.1（Ultra High Speed）認証のケーブルに交換してみることにした。購入したのはエレコムのナイロンメッシュ・3重シールドのやつ。

- [エレコム HDMI ケーブル ウルトラハイスピード 1m ECDH-HD21E10SBK](https://www.amazon.co.jp/dp/B08LGBK7P8)

これに交換して 4K 出力に戻したところ、間に障害物があっても全く遅延や切断が起きず、完全に快適に操作できるようになった。

---

Switch 2 の時オカリメイクはサイコウだった。
