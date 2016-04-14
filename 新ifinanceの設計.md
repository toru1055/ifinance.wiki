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

## データ構成
ifinanceを作り変えることを前提に新テーブル構成にする

* Industry: 業界
 * id, name
* Company: 企業
 * id, name, feature, ma
* News
 * id, url, title, description,
 * ma_title, ma_description,
 * announcedTime, collectedTime, 
 * estimatedFlag, subscriptionId
* CompanyIndustry
 * companyId, industryId
* NewsIndustry
 * newsId, industryId
* NewsCompany
 * newsId, companyId
* Subscription
 * id, url, scraperClassName, fixedCompanyId, fixedIndustryId, privateFlag