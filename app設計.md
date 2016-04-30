# ifinance-{android,ios}リポジトリ
## 欲しい機能
* 業種タブを実装し、スワイプで遷移
 * [Swipe Views with Tabs](http://developer.android.com/intl/ja/training/implementing-navigation/lateral.html)
* NewsListの引っ張り更新機能
 * [Swipe to Refresh](http://developer.android.com/intl/ja/training/swipe/add-swipe-interface.html)
* WEB APIを用いてNewsList取得
 * [Network Ops](http://developer.android.com/intl/ja/training/basics/network-ops/index.html)
 * [ListView](http://developer.android.com/intl/ja/guide/topics/ui/layout/listview.html)
 * [Loader](http://developer.android.com/intl/ja/guide/components/loaders.html)
* APIを叩くタイミング制御
 * [Loader](http://developer.android.com/intl/ja/guide/components/loaders.html)
* タイムライン形式でNewsListViewを表示（底までスクロールしたら次のNewsListを取得する感じのやつ）
* タブごとにClick順か新着順かを選べる機能
* クリック通知とユニーク制御
* 設定画面で業種一覧表示と登録（SharedPreference)
* WebViewでこの記事ストック機能

## データ設計
### データ要件
* WEB APIから取得した業種リストを保持する
* ユーザーが選択した業種リストを保持する
* ユーザーがクリックしたNewsリストを保持する
* ユーザーがストックしたNewsリストを保持する
* 各タブのソートモードを保持する