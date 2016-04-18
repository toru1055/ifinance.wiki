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
* 購読URLの追加・編集・削除
* 購読URLの一覧取得
* 業界の追加・削除
* 業界一覧取得
* Scraperの追加・削除
* Scraperの一覧取得

## システム要件
* DB: postgreSQL
* OR Mapper: Hibernate
* Job Scheduler: Rundeck
* Screwdriver, Chef などなど使う
* App系のテストのなんか
* apache/nginx
* web framework: Spring
* Logger: log4j

## リポジトリ構成
* ifinance-common: Entity class や 共通処理
 * jp.thotta.ifinance.common
* ifinance-api
 * jp.thotta.ifinance.api
* ifinance-batch
 * jp.thotta.ifinance.batch
* ifinance-admin
 * jp.thotta.ifinance.admin
* ifinance-ios
 * jp.thotta.ifinance.ios
* ifinance-android
 * jp.thotta.ifinance.android