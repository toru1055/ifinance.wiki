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
* XmlGet
 * HttpGetを継承

## jobパッケージ
### SubscriptionReaderクラス
* 概要
 * 購読URLを順次クロールしていく
 * デーモン用メソッドとバッチ用メソッドの両方を作る
 * デーモンの場合は購読間隔をちゃんと守る
* fileds
 * List< Subscription > subscriptions
 * Map< Integer, Date > lastReadDate: 最後に購読した日時
* methods
 * execOnce()
 * execDaemon()