## 静的コード検証ツール・コードフォーマット

### 使用ツール

* [ESLint](https://github.com/eslint/eslint)
* [Prettier](https://github.com/prettier/prettier)
* [Airbnb](https://github.com/airbnb/javascript)

### スクリプト

本プロジェクトのルートディレクトリにおいて、以下のコマンドを実行  
実行することにより、検証に引っかかった構文にはエラーが出力される  
また、機械で直せるような不正なフォーマットにおいては、自動修正される  

```
$ npm run lint
```

### 対象ファイル（拡張子）

* .ts
* .vue

### 対象外フォルダ・ファイル

* [.gitignore](https://github.com/HFAF/admin-manager/blob/master/.gitignore) に記載のあるフォルダ・ファイル

## 環境変数において

本プロジェクトで用いる環境変数は、各デベロッパーがそれぞれ管理します  
理由として、Firebase などの外部API・プラットフォームで用いるためのシークレットキーなどは、バージョン管理外としなければならなく、個人個人で環境変数を管理する必要があるためです  
管理するために、本プロジェクトのルートディレクトリに `.env` ファイルを用意します  
以下は、コマンドラインから `.env` ファイルを用意する例です  

```
$ touch .env
```

ファイルが用意できたら、以下のフォーマットにのっとり、値を入れてください（どのような値を入れるかについては、鳥谷部・清水にお聞きください）  

```
FB_API_KEY=
FB_AUTH_DOMAIN=
FB_DATABASE_URL=
FB_PROJECTID=
FB_STORAGE_BUCKET=
FB_MESSAGING_SENDER_ID=
FB_APP_ID=
FB_MEASUREMENT_ID=
```

## テスト

### 使用ツール

* [jest](https://github.com/facebook/jest)

### スクリプト

本プロジェクトのルートディレクトリにおいて、以下のコマンドを実行  
テストエラーが生じた場合、エラーが表示されます

```
$ npm run test
```

### テストする内容について

最低でも、以下の項目についてはテストコードを **必ず** 作成すること  

* コンポーネントのテスト
* ページコンポーネントのテスト
* Vuexストアのテスト

その他、もしやれたら以下の項目についてもテストコードを作成すること

* Plugin や Middleware
* その他ユーティリティなどのモジュール

## 実装において

画面や Plugin などの実装において、それぞれのフォルダにある `README.md` ファイルを参照すること  

## Toil

本プロジェクトにおける Toil に関して、以下にまとめる

| action | Toil |
----|---- 
| git pull | package.json に変更が入った場合、node_modules を最新にするため、 `npm ci` コマンドが発火 |
| git push | テストが実行され、テストエラーとなる場合、バージョン管理にプッシュさせません |
| git commit | コード検証・コードフォーマットが実行され、検証エラーとなった場合、コミットさせません |