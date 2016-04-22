# ifinance-adminリポジトリ
* とりあえずコマンドラインツールを提供

## パッケージ構成
* jp.thotta.ifinance.admin.tool
* jp.thotta.ifinance.admin.web

## toolの機能要件
* subscription-tool
 * ifinance-admin list subscription
 * ifinance-admin add subscription
 * ifinance-admin show subscription < id >
 * ifinance-admin update subscription < id >
* industry-tool
 * ifinance-admin list industry
 * ifinance-admin add industry < name >
 * ifinance-admin show industry < id >
 * ifinance-admin update industry < id >
 * ifinance-admin export industry < file-path >
 * ifinance-admin import industry < file-path >
* scraper-tool
 * ifinance-admin list scraper
 * ifinance-admin add scraper < name >
 * ifinance-admin show scraper < id >
 * ifinance-admin update scraper < id >
 * ifinance-admin export scraper < file-path >
 * ifinance-admin import scraper < file-path >