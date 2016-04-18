# daoパッケージの設計
* adminツール（コマンドラインツール）の機能を想定して、各Entityに欲しい機能を付ける

## IndustryManager
* Integer add(Industry industry): return id
* void remove(Industry industry)
* Industry find(Integer id)
* Map< Integer, Industry > selectAll()

## ScraperManager
* Integer add(Scraper scraper): return id
* void remove(Scraper scraper)
* Scraper find(Integer id)
* Scraper findByName(String name)
* Map< Integer, Scraper > selectAll()

## SubscriptionManager
* Integer add(Subscription subscription): return id
* void remove(Subscription subscription)
* Subscription find(Integer id)
* Map< Integer, Subscription > selectAll()