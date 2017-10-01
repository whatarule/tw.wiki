web app framework

## 概要
- Web「アプリケーション」フレームワーク
- アプリケーションサーバ のための枠組み
- ライブラリ群とそれを用いるための手法、ツールをセットにしたソフトウェア
	- インストールしてつかう
- WebサーバによるHTTP通信と連携してhtmlデータを動的に出力
- htmlデータはテンプレートエンジンによって生成される
	- eg. pug([https://github.com/pugjs/pug])
- MVCモデル（Model, View, Controller）でソースの役割を分けるのが主流

## javascriptによるクライアント側処理
- javascriptの記述方法は下記の２つ（htmlと同様）
	1. ファイルを読み込む
	2. 生成されるhtmlに混在させる
- 用途
	- 装飾
	- http通信前に値をチェックする
	- clientレンダリング
		- eg. react, elm etc

## php
- 他の言語と同様に上記の概要に準じる
	- テンプレートエンジンによる動的なhtmlデータの生成
