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
* void add(Industry)
* List< Industry > selectAll()

## ScraperManager
* void add(Scraper)
* List< Scraper > selectAll()