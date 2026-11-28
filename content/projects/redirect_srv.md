---
title: redirect_srv
summary: SoftEtherでVPN経由で自分自身に接続する方法
date: 2011-08-14
---

## Description

Simple weighted round-robin redirect server.  
Powered by [Tornado](http://www.tornadoweb.org/).

設定された比率に従ってリダイレクト先を変更できるサーバです。  
静的なファイルのダウンロードを負荷分散したい場合などに使用できます。  
また、リダイレクトせず自分自身からダウンロードするように設定することも可能です。

非同期Webサーバ [Tornado](http://www.tornadoweb.org/) を使用しているため、大量のリクエストを高速に処理することができます。

## Download

https://github.com/mosamosa/redirect_srv

## History

- 2011/08/14 Started
