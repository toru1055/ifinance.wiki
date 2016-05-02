# ifinance-{android,ios}リポジトリ
## 欲しい機能
* 業種タブを実装し、スワイプで遷移
 * [Swipe Views with Tabs](http://developer.android.com/intl/ja/training/implementing-navigation/lateral.html)
* NewsListの引っ張り更新機能
 * [Swipe to Refresh](http://developer.android.com/intl/ja/training/swipe/add-swipe-interface.html)
* [WEB APIを用いてNewsList取得](http://rei19.hatenablog.com/entry/2014/07/25/230014)
* APIを叩くタイミング制御
 * [Loader](http://developer.android.com/intl/ja/guide/components/loaders.html)でやってくれる？
 * もしくは、最終データ取得日時を保存しておく
* タイムライン形式でNewsListViewを表示（底までスクロールしたら次のNewsListを取得する感じのやつ）
* タブごとにClick順か新着順かを選べる機能
* クリック通知とユニーク制御
* 設定画面で業種一覧表示と登録（SharedPreference)
* WebViewでこの記事ストック機能

## データ設計
### データ要件
* WEB APIから取得した業種リストを保持する
* ユーザーが選択した業種リストを保持する
* 各タブ（業種）のソートモードを保持する
* 最終データ取得日時を保持する
* ユーザーがクリックしたNewsリストを保持する
* ユーザーがストックしたNewsリストを保持する

### データベース設計

## クラス設計
### MainActivity extends FragmentActivity
* void onCreate
 * 業種テーブルが空、もしくは登録業種が一つもDB内に存在しない場合、SettingActivityを起動
 * TabManagerFragmentをセットする

#### TabManagerFragment extends Fragment
* void onCreate
 * 配下のタブ要素のリスト：List< ContentFragment > を作成する
* void onViewCreated
 * SlidingTabLayoutにAdapter付きViewPagerをセットする
* class FragmentPagerAdapterを継承したものを実装する

#### ContentFragment
* 概要
 * 対象業種のニュース一覧を表示
 * タグの中身
 * extends Fragment or ListFragment
 * implements LoaderManager.LoaderCallbacks
* void onViewCreated
 * NewsListLoaderをキックする
* class NewsListLoader extends AsyncTaskLoader
 * List< NewsBean > を取得する
 * ListViewとうまく繋げる。Adapter使う。
* class NewsListAdapter
 * extends ArrayAdapter< NewsBean >

### common
#### DbHelper extends SQLiteOpenHelper


#### Industry
* fields
 * Integer id
 * String name
 * Boolean isReading
 * Date lastUpdated
 * String sortMode
* methods
 * public static boolean isEmpty(SQLiteDatabase db)
 * public static void updateAll(SQLiteDatabase db, List< Industry > industries)
 * public static List< Industry > list(SQLiteDatabase db)
 * public static List< Industry > readingList(SQLiteDatabase db)
 * public static Industry find(SQLiteDatabase db, Integer id)
 * public void update(SQLiteDatabase db)

#### NewsBean
* Integer id
* String url
* String title
* String description
* String subscriptionName
* Date pubDate
* Integer industryId
* Integer clicks
* Boolean isStocked


### SettingActivity
* onCreate
 * IndustryLoaderをキック
 * implements LoaderManager.LoaderCallbacks< >
* class IndustryLoader extends AsyncTaskLoader
 * WebApiを叩いて、業種一覧を取得
 * 取得できたらDBを更新し、一覧をチェックボックスで表示する
* [CheckBox](http://developer.android.com/intl/ja/guide/topics/ui/controls/checkbox.html)

### DetailNewsActivity