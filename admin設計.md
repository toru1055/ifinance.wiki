# ifinance-adminリポジトリ
* とりあえずコマンドラインツールを提供

## パッケージ構成
* jp.thotta.ifinance.admin.tool
* jp.thotta.ifinance.admin.core
* jp.thotta.ifinance.admin.web

## toolの機能要件
* subscription-tool
 * ifinance-admin subscription list
 * ifinance-admin subscription add
 * ifinance-admin subscription show < id >
 * ifinance-admin subscription update < id >
* industry-tool
 * ifinance-admin industry list
 * ifinance-admin industry add < name >
 * ifinance-admin industry show < id >
 * ifinance-admin industry update < id >
 * ifinance-admin industry export < file-path >
 * ifinance-admin industry import < file-path >
* scraper-tool
 * ifinance-admin scraper list
 * ifinance-admin scraper add < name >
 * ifinance-admin scraper show < id >
 * ifinance-admin scraper update < id >
 * ifinance-admin scraper export < file-path >
 * ifinance-admin scraper import < file-path >