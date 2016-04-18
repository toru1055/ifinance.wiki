# entityパッケージの設計
* jp.thotta.ifinance.common.entityの設計
* 最初は必要最低限で

## Industry
* Integer id
* String name

## Scraper
* Integer id
* String name

## Subscription
* Integer id
* String name
* String url
* @ManyToOne Scraper scraper
* Boolean privateFlag
* @ManyToOne Industry fixedIndustry

## News
* Long id
* String url
* String title
* String description
* Date announcedDate
* Date collectedDate
* @ManyToOne Subscription subscription
* @OneToMany List< NewsIndustry > newsIndustryList

## NewsIndustry
* @ManyToOne Long newsId
* @ManyToOne Integer industryId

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