## 開発環境

* nodeバージョン 18.16.0
* npmバージョン 9.5.1

node.js 18系のLTSをインストールしていただければ問題ないです。


## インストール

ターミナルをカレントディレクトリに移動
以下コマンドを実行する

~~~
npm install
~~~


### モジュールインストール時にエラーが発生した場合

キャッシュが残っていることが原因の可能性があるため、
blocksディレクトリの中にpackage-lock.jsonファイルが残っていたら削除し、
以下コマンドを実行する

~~~
npm cache clean --force
~~~

その後、もう一度

~~~
npm cache clean --force
~~~

を実行する。

もしそれでもエラーがでた場合は、依存関係で問題が発生している可能性があるので、

~~~
npm install --legacy-peer-deps
~~~

でモジュールをインストールする。

## コマンド一覧

カレントディレクトリからでもブロックのビルドができるように設定しています。

| コマンド | 説明 |
----|---- 
|npm run watch|各scssファイルを監視モードでビルド|
|npm run start|ブロックを監視モードでビルド|
|npm run prod|各scssファイルをビルド|
|npm run build|各scssファイルをビルドし、ブロックを縮小化した状態でビルド|

## 各コンパイル先

~~~
scss/style.scss → style.css
~~~
~~~
scss/amp.scss → amp.css
~~~
~~~
scss/animation/keyframes.scss → keyframes.css
~~~
~~~
scss/fontawesome5.scss → css/fontawesome5.css
~~~
~~~
scss/admin.scss → css/admin.css
~~~
~~~
scss/_editor-style.scss → editor-style.css
~~~
~~~
scss/gutenberg-editor.scss → css/gutenberg-editor.css
~~~
~~~
skins/各スキン/*.scss → skins/各スキン/*.css
~~~
~~~
skins/各スキン/scss/*.scss → skins/各スキン/css/*.css
~~~
※スキンの「skin-test」に関してはコンパイルされないようになっています。