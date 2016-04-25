# ifinance-batchリポジトリ

## パッケージ構成
* jp.thotta.ifinance.batch.scraper.news
* jp.thotta.ifinance.batch.job
* jp.thotta.ifinance.batch.util

## scraper.newsパッケージの構成
* JsoupのDocumentを入れるとList< News >を返す感じ？
* urlを入れるとList< News >を返す感じ？
* BaseScraper
 * 共通の処理

## utilパッケージ
* HttpGet
 * urlからDocumentを取得する
 * retry処理とか、いろいろ設定入れる