
# 古い iPod Touch から楽曲データを取り出す

## 概要

いろいろ方法試したが、結局以下で実現した。

* Linux に USB で接続してマウントする
* マウントしたディレクトリから楽曲データを直接取得する

上記手順で取得すると、楽曲のファイル名が（たぶん） iPod 側で振られたアルファベットのものになってしまう。
楽曲データを参照して、ファイル名も修正する。

昔は iPodMan みたいなソフトウェアでできたんだが、フリーで使えるものは軒並み滅んだ模様。

## 環境

以下の環境で実施

* Linux → Ubuntu24.04 on VirtualBox on Windows11
* iPod → iPod Touch 6th, iOS 12.5.7

## やり方

* VirtualBox に ubuntu24.04 を用意し、 iPod を USB で接続して認識させる  
 → ここらへんは世の中にたくさん情報あるので割愛。  

* VirtualBox に windows のフォルダを共有フォルダとして設定する  
 → 上同。割愛。今回は `/mnt/SharedFolder` としてマウント  

* ubuntu に ifuse をインストールする  
ref: https://github.com/libimobiledevice/ifuse  
```
# apt-get install ifuse
```

* iPod をマウントする
```
# mkdir /mnt/ipod
# ifuse
```

*うまくいかない場合*

* libimobiledevice をインストールする  
ref: https://libimobiledevice.org/  
```
# apt-get install usbmuxd libimobiledevice6 libimobiledevice-utils
```

* iPod をペアリングする
```
# idevicepair pair
# idevicepair validate
```
 → success することを確認

* マウントしたディレクトリの中にある `ipod/iTunes_Control/*` を移動
```
# mv ipod/iTunes_Control/* /mnt/SharedFolder/
```

まぁまぁ時間かかるので（楽曲量、および iPod 側のストレージ性能次第）ゆっくり待つ。
