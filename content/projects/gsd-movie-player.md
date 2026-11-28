---
title: GSD - MoviePlayer
summary: ゲーム画面上に動画を表示するツール
date: 2008-03-09
---

## 概要

- ゲーム画面上に動画を表示するツールです

## 注意

- ゲームによっては表示がおかしくなったり、強制終了する場合があります
- 強制終了する場合はDirect3Dのランタイムを最新のものにすると直る場合があります
- 結構重いのでデュアルコアCPU必須
- ちょっと不安定 (ストリーム受信時等)

## Download

- Ver.0.2.1
  - [GSD_MoviePlayer021.zip](https://mosax-site.s3-ap-northeast-1.amazonaws.com/files/gsd-movie-player/GSD_MoviePlayer021.zip)

## 非対応のもの

- DirectDrawのゲーム
- Direct3D 7以前のゲーム
- Direct3D 10以降のゲーム
- 64bitのゲーム

## 更新履歴

- Ver.0.2.1 2008/03/09
  - コマンドライン引数を指定した場合に正常に起動できないことがあるのを修正
  - 複数同時起動できるようにした
  - GSD - BBS readerと同時に起動できるようにした
    - GSD - BBS reader側もバージョンアップが必要
- Ver.0.2 2008/03/06
  - ホットキーを付けた
  - 軽量(プレビューなし)モードを追加した
  - 変なURLを入れると固まるのを改善した
  - コマンドライン引数でURLを指定できるようにした
  - PeerCastのURLに対応した
- Ver.0.1 2008/03/01
  - 公開