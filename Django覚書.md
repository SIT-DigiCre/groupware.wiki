## 基本的なコマンド
### 開発用サーバ起動
`python3 manage.py runserver`

デフォルトでは8000ポートで起動するので、[http://localhost:8000](http://localhost:8000)にアクセスし動作を確認する

### マイグレーション
`python3 manage.py migrate`

### データベースの構造(`model.py`)を変更したとき
`python3 manage.py makemigrations`

### テスト
`python3 manage.py <アプリ名> test`

参考: [Qiita - [Django] 自動テストについてのまとめ](https://qiita.com/okoppe8/items/eb7c3be5b9f6be244549)