
# 概要

https://github.com/libimobiledevice/libimobiledevice をビルド・インストールする手順メモ

## 手順

関連するライブラリを順番にビルドしていく必要がある、上から順にやっていく。

1. [libplist](https://github.com/libimobiledevice/libplist)
2. [libimobiledevice-glue](https://github.com/libimobiledevice/libimobiledevice-glue)
3. [usbmuxd](https://github.com/libimobiledevice/usbmuxd)
4. [libusbmuxd](https://github.com/libimobiledevice/libusbmuxd)
5. [libtatsu](https://github.com/libimobiledevice/libtatsu)
6. [libimobiledevice](https://github.com/libimobiledevice/libimobiledevice) → ゴール！

## 手順

上記を上から順にビルドしていく。

