# ifinance-batchリポジトリ

## パッケージ構成
* jp.thotta.ifinance.batch.scraper.news
* jp.thotta.ifinance.batch.job
* jp.thotta.ifinance.batch.util

## scraper.newsパッケージの構成
* NewsScraperFactoryクラス
 * fields: Map< String, NewsScraper >
 * static NewsScraper create(String scraperName)
 * static NewsScraper create(Integer scraperId)
 * static NewsScraper createBySubscription(Integer subscriptionId)
* NewsScraperインターフェース
 * List< News > getNewsList(String url)
* BaseNewsScraper抽象クラス
 * 共通の処理
 * List< News > getNewsList(String url)
 * List< News > getNewsList(Document doc)

## scraper.news.implパッケージの構成
* NewsScraperの実装クラスを追加していく

## utilパッケージ
* HttpGet
 * urlからDocumentを取得する
 * retry処理とか、いろいろ設定入れる

## toolパッケージ
* Initializerクラス
 * mainを持つ、NewsScraperの登録