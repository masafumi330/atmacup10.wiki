# 問題

macでLightGBM初インストールだったので、

`
!pip install lightgbm
`

その後、importしてみると以下のエラー

`
import lightgbm as lgbm 
`

```
OSError: dlopen(/Users/misawamasafumi/opt/anaconda3/lib/python3.8/site-packages/lightgbm/lib_lightgbm.so, 6): Library not loaded: /usr/local/opt/libomp/lib/libomp.dylib
  Referenced from: /Users/misawamasafumi/opt/anaconda3/lib/python3.8/site-packages/lightgbm/lib_lightgbm.so
  Reason: image not found
```

# 原因

[参考サイト](https://nshalnote.com/?p=433)
> どうやらOpenMPライブラリであるlibompがないため開くことができないとのこと。MacOSではbrewを使用してインストール可能です。libompインストール後にLightGBMをインストールし直すと、問題なく利用できました。

```
brew install libomp
pip uninstall lightgbm
pip install lightgbm
```

# 解決策

実際に上記のコマンド実行してみた。

`
brew install libomp
`

を実行したところ、brewコマンドがない！

`
zsh: command not found: brew
`

と怒られたので、[Homebrew公式](https://brew.sh/index_ja)　よりbrewをインストール。

`
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
`

インストール確認

```
(base) *** ~ % brew -v
Homebrew 3.2.1
Homebrew/homebrew-core (git revision 5d099c596f; last commit 2021-07-07)
```

-> OK.

気を取り直して、libompのインストールをもう一度

```
(base) *** ~ % brew install libomp
==> Downloading https://ghcr.io/v2/homebrew/core/libomp/manifests/12.0.0
######################################################################## 100.0%
==> Downloading https://ghcr.io/v2/homebrew/core/libomp/blobs/sha256:fe1e5c0fa8f
==> Downloading from https://pkg-containers.githubusercontent.com/ghcr1/blobs/sh
######################################################################## 100.0%
==> Pouring libomp--12.0.0.big_sur.bottle.tar.gz
🍺  /usr/local/Cellar/libomp/12.0.0: 9 files, 1.5MB

```

-> OK.

```
pip uninstall lightgbm
pip install lightgbm
```

-> OK.

LightGBMをimport してみる

`
import lightgbm
`
-> ### OK!!