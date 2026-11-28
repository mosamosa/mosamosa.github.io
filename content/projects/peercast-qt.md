---
title: PeerCast Qt
summary: PeerCast-VP Qt4 Port
date: 2008-03-04
---

## Overview

- PeerCast-VP Qt4 port (Support Linux/OSX/Windows)
- Support Big Endian Environment

## Download

### Binary

- Rev.9 (OSX Universal)
  - [peercast-vp0020-qt4-rev9-osx.tar.gz](https://mosax-site.s3-ap-northeast-1.amazonaws.com/files/peercast-qt/peercast-vp0020-qt4-rev9-osx.tar.gz)

### Source

- Rev.14 (Qt4.2)
  - [peercast-qt0014.tar.gz](https://mosax-site.s3-ap-northeast-1.amazonaws.com/files/peercast-qt/peercast-qt0014.tar.gz)

## How to Build

まずQt4をインストールします (Ubuntuの場合)

```shell-session
$ sudo apt-get install g++ libqt4-dev
```

ui/qt4 で

```shell-session
$ qmake
$ make
```

とすれば実行ファイルが作成されます。

## 履歴

- 2008/03/04 Rev.14
  - VP0027-1ベースに
  - ◆3HJZFGsaZQ氏の08/01/20付けのパッチをマージ
- 2007/12/27 Rev.13
  - ◆3HJZFGsaZQ氏の07/12/23付けのパッチをマージ
- 2007/12/21 Rev.12
  - VP0026ベースに
- 2007/06/29 Rev.11
  - VP0023-2ベースに
- 2006/12/26 Rev.10
  - VP0021-3ベースに
  - 824氏のソケット受信バッファをLinux/OSXにマージしたつもり
- 2006/12/09 Rev.9
  - バイトオーダの問題に対処したつもり
- 2006/12/08 Rev.8
  - 細々とした修正
- 2006/12/07 Rev.7
  - ウィンドウのリサイズに対応した
- 2006/12/06 Rev.6
  - プログラム以外の細々とした修正
- 2006/12/06 Rev.5
  - Mac OS XとMinGWでコンパイル出来るようにした
- 2006/12/03 Rev.4
  - 細々とした修正
- 2006/12/02 Rev.3
  - 選択したチャンネルのコネクションのみ表示機能を付けた
- 2006/12/02 Rev.2
  - システムトレイ関連の機能を付けた
  - コマンドラインオプションを一部復活
  - その他細々とした修正
- 2006/12/01 Rev.1
  - 公開
