# 統計LOD利用者のためのリンク集

## 統計LOD Webサイト

[統計LODトップ](http://data.e-stat.go.jp/lodw/)

[SPARQL Query Editor](http://data.e-stat.go.jp/lod/sparql/)


## 便利なツール

[統計LODサポート](http://idease.info/lodstat/)

キーワード検索で関連するデータのプロパティ一覧を検索できます。すごく便利。

[e-STAT SPARQL Builder](http://www.kanzaki.com/works/2016/pub/estat.html)

データセットを選ぶと速度、次元などのデータキューブがオプションとして選択できるようになり
SPARQLに反映されます。統計LODのスキーマがどんな感じなのか知るツールとして、触っても良いかも。

## 取得できるデータセット

[統計LODのデータセット一覧](http://data.e-stat.go.jp/lodw/rdfschema/dataset/)には具体的なデータセット名として以下のリストが上げられています。

- H22国政調査、H26人口推計:[]()
- H26住民基本台帳人口移動報告:[]()
- H26経済センサス-基礎調査、:[]()
- H24〜労働力調査:[]()
- H22消費者物価指数:[]()
- H27社会・人口統計体系:[]()

## エンドポイント

- ブラウザで取得で試すには

[SPARQL Query Editor](http://data.e-stat.go.jp/lod/sparql/)

- 統計LODを外部アプリケーションで利用するためのSPARQLエンドポイント

[http://data.e-stat.go.jp/lod/sparql/query?query=]( http://data.e-stat.go.jp/lod/sparql/query?query=)

## 測度

[統計LODサイトのRDFスキーマ＞測度](http://data.e-stat.go.jp/lodw/rdfschema/measure/)を見ると、
一般的にイメージするような政府統計データのURIはだいたい見つけることができるような気がします。

長いリストではないので、上から下まで眺めて見てみるとよいかも。

## Python

[SPARQL Endpoint interface to Python](https://rdflib.github.io/sparqlwrapper/)

PythonでSPARQLエンドポイントを利用したい人向けのSPARQLインターフェース。正式な名称が長いですが、幾分スッキリした[SPARQLWrapper](https://pypi.python.org/pypi/SPARQLWrapper)でpypiに登録されてます。

## Jupyter notebookについて

- このレポジトリのSPARQLのサンプルはJupyterの[SPARQL kernel](https://github.com/paulovn/sparql-kernel)で実行しています。
Jupyterのインストールされた環境では
```
pip install sparqlkernel
jupyter sparqlkernel install
```
でkernelをインストールすることができます。

- このレポジトリで公開されているnotebookは、Jupyterの環境が無い場合は、[nbviewer](http://nbviewer.jupyter.org)でレンダリングした結果をみることができます。
プレビュー版の[統計LOD NOTEBOOKのnbviewerバージョンはこちら](http://nbviewer.jupyter.org/github/dogrunjp/lod-notebook/blob/master/index.ipynb)で見る事ができます。

- nbviewrはipynbファイルから都度HTMLをレンダリングする仕様ですが、10分間ほどはデータをキャッシュして持っているようです。強制的に表示をアップデートしたい場合はURLに
```
?flush_cache=true
```
を付けると良いようです。

- nbviewで[sparql kernelのサンプルクエリ](http://nbviewer.jupyter.org/github/paulovn/sparql-kernel/blob/master/examples/sparql-endpoints.ipynb)を
見ると、マジックワードやドキュメントに無い設定などを見ることができます。