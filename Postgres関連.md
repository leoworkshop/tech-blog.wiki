

# Postgres install 

# パス設定

「Windows」⇛　「設定」⇛　「システムの詳細設定」⇛　「環境変数」パスに

「C:¥Program Files¥PostgresSQL14¥bin」 を追加する。

# DBにアクセス  

コマンドプロンプトを起動

`>psql -U postgres`
ユーザーpostgresのパスワード：xxxxxx

postgres=#


# Database を作成

`#create database hika-service`

作成したデータベースを確認する。

`#¥l`

# SQLファイルを読み込む
`#¥i c:¥postgres¥ddl¥createTbl.sql;`
C:: Permission denied

⇛　対応方法

[¥]を「/」に置換する。
`#¥i c:/postgres/ddl/createTbl.sql;`

# テーブル一覧
`#¥dt`

# データ導入処理

`¥copy SAMPLE_TBL from 'c:¥postgres¥data¥sample_tbl_data.csv' with csv header;`
