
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

# 取得した楽曲ファイルを整理する

取得した楽曲ファイルは、ファイル名がすべてランダムなアルファベット4文字になっている。
また、フォルダもバラバラになっているので、整理する。

## 状況

楽曲ファイルは、
`iTunes_Control/Music/` 配下の `F00`, `F01`,`F02`,`F03`... というフォルダ群に完全にバラバラに格納されている
またファイル名は、以下のようなアルファベット4文字になっている。

```
/iTunes_Control/Music/F00$ ls
ADWO.mp3  CGFD.m4a  EQPE.mp3  GNEQ.m4a  JJCM.mp3  LGPG.mp3  NFCH.mp3  PTUO.m4a  RXCM.m4a  UQPO.m4a  WZGB.m4a  YUKF.mp3
AKQM.m4a  CJQA.m4a  EUDL.m4a  GPLC.m4a  JLFI.mp3  LIFM.mp3  NFSN.mp3  PZON.mp3  RZCN.mp3  UVXG.mp3  XFEM.m4a  ZBDM.m4a
AQZN.mp3  CNIT.m4a  EUHO.m4a  HBVU.mp3  JMDG.mp3  LLRC.mp3  NMCF.mp3  PZSK.mp3  SBFF.mp3  UXJZ.mp3  XHOY.mp3  ZCMT.mp3
AXUH.mp3  CSTW.mp3  EXQQ.m4a  HDPK.m4a  JNSC.m4a  LPTV.mp3  NQJM.mp3  QACS.m4a  SJVV.mp3  VGWU.m4a  XQOM.mp3  ZEZX.m4a
AYBT.m4a  CZOQ.m4a  EYPE.m4a  HFXQ.mp3  JOOA.m4a  LSXL.mp3  NTYO.m4a  QDRN.mp3  SOOO.mp3  VHEX.m4a  XTLB.mp3  ZGZZ.mp3
AYHJ.mp3  DBGN.m4a  FEPP.m4a  HQVK.m4a  JWRR.m4a  LUAH.m4a  NWFB.m4a  QEBB.mp3  SRVQ.m4a  VKDF.mp3  XUPI.m4a  ZPFB.m4a
BDFM.mp3  DGXN.mp3  FKHT.mp3  HTDH.mp3  KAAX.m4a  LULG.m4a  OBYX.mp3  QMCA.m4a  TAQR.mp3  VQOJ.mp3  XWQG.mp3  ZSPL.mp3
BDKT.mp3  DRZW.m4a  FNVL.mp3  HTVT.mp3  KBFJ.mp3  LVIW.m4a  OCYM.mp3  QTNA.mp3  TDTO.mp3  VRKC.m4a  XXKD.mp3
BHNN.m4a  DSOS.m4a  FPTL.m4a  IAOO.m4a  KGCY.mp3  LZAV.mp3  OGXE.m4a  RFGC.mp3  TIGC.mp3  VSWG.m4a  XYMD.m4a
BJXZ.m4a  DTPR.m4a  FQYP.m4a  ICGV.mp3  KNTZ.m4a  MQJE.m4a  OHHL.mp3  RFHU.mp3  TNXY.m4a  VWOG.m4a  XYMI.m4a
BRDL.mp3  DUEZ.m4a  FTJQ.m4a  ICKN.m4a  KSXS.mp3  MRMT.m4a  OJQW.mp3  RGIV.mp3  TUGR.mp3  VWSL.mp3  YGHD.mp3
BSJP.m4a  DWEQ.mp3  FTJU.mp3  IFEG.m4a  KTCD.mp3  MSFI.m4a  OOJK.mp3  RGPG.mp3  TYJL.m4a  WIFE.mp3  YKDH.m4a
BTDM.mp3  DYYW.mp3  FTQZ.mp3  ILKP.m4a  KTSF.mp3  MTMR.m4a  OOUS.mp3  RHKX.mp3  UABA.m4a  WPGI.mp3  YKMF.m4a
BUQT.m4a  EASG.mp3  FYPQ.mp3  IRWK.m4a  KUMS.mp3  MUOF.m4a  OZUD.mp3  RMRW.m4a  UACE.mp3  WQXT.m4a  YNCN.mp3
BXOS.mp3  EEPD.m4a  GAJX.mp3  IUTA.mp3  LARD.m4a  MVMD.m4a  PJPQ.mp3  RODH.m4a  UADJ.mp3  WQZB.mp3  YNHY.m4a
BYHD.mp3  EGZD.m4a  GCPV.m4a  IYZI.m4a  LAYU.m4a  MXCL.mp3  PLUE.m4a  RQFG.m4a  UEYH.mp3  WRBN.mp3  YNKX.mp3
CECT.m4a  EKGP.m4a  GGEM.m4a  JBHE.mp3  LCJH.m4a  MZYU.m4a  PNWO.mp3  RRKK.m4a  UIVU.m4a  WRKM.m4a  YOBF.mp3
CEYY.mp3  ELBI.m4a  GLRB.mp3  JIIZ.m4a  LCYT.m4a  NCLR.m4a  PQKF.mp3  RSCH.m4a  UQNM.m4a  WSGT.m4a  YPPZ.mp3
```

ファイル内にはメタデータとしてアーティスト名、アルバム名、トラックナンバー、曲名が入っているので、抽出しフォルダに整理する。
データの抽出には exiftool を使う。

## ubuntu 24.04 へ exiftool をインストールする

```
$ apt-get install exiftool
```

## スクリプトで整理する

以下のバッシュスクリプトで実施した。このスクリプトを実行すると、各楽曲を以下のように整理する  
トラックナンバーは数字二けたである  

`<アーティスト名>/<アルバム名>/<トラックナンバー>_<楽曲名>.<拡張子>` ※拡張子は mp3 か m4a 

また、Compilation が yes の場合はアーティストとしては整理せずに、   
`Compliation/<アルバム名>/<トラックナンバー>_<楽曲名>.<拡張子>`  
とする

例外事項として、

* トラックナンバーが設定されていない、取得できない場合 → ファイル名の先頭のトラックナンバーを入力しない
* 楽曲名に `/` が含まれる場合、 `-` に変換するようにした
* 曲名やアーティスト名にスペースが含まれている場合、 `_` に変換する

という処理を実装した  

作成したスクリプトは以下  
https://github.com/mollinaca/my-local-devices/blob/main/scripts/music_file_processing.sh   