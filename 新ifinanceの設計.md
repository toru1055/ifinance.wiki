# 意識高い系業界ニュース
## 概要
* 各種業界のニュースをプッシュ通知してくれるアプリ

## 構成要素
### iosアプリ
* 基本はUIを提供し、中身はweb apiを叩く
* 購読業界選択、一覧表示、通知設定機能など
* クリックフィードバックも一応欲しい。

### web api
* 業界ニュースを取得
* クリックフィードバック通知
* プッシュ通知はどうやるか調べる

### ニュース収集バッチ
* 業界ニュースを収集
* ifinance企業ニュースを業界ニュースに紐付けることもできるようにしたい
* 逆に業界ニュースをifinance企業ニュースにすることもしたい
* ifinanceを刷新することを前提に作りこむ

### 管理画面
* 購読URLの登録
* 業界の登録

## システム要件
* DB: postgreSQL
* OR Mapper: Hibernate
* Job Scheduler: Rundeck
* Docker, Screwdriver, Chef などなど使う
* App系のテストのなんか
* apache/nginx

## リポジトリ構成
* ifinance-common: orm実装など共有リソース
 * jp.thotta.ifinance2.common
* ifinance-api
 * jp.thotta.ifinance2.api
* ifinance-batch
 * jp.thotta.ifinance2.batch
* ifinance-admin
 * jp.thotta.ifinance2.admin
* ifinance-ios
 * jp.thotta.ifinance2.ios
* ifinance-android
 * jp.thotta.ifinance2.android