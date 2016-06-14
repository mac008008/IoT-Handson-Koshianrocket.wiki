### 目的
自作デバイスをクラウドに接続する体験をとおして、IoTの世界を体験します。

### 内容
マクニカ製の[Koshian](http://www.m-pression.com/ja/solutions/boards/koshian)をベースにしたIoT学習キット（Koshian Rocket）をつかい実習を行います。
IoTの定義や各々の技術の話はせずに、実際にデバイスをスマホやクラウドにつなげ、他のサービスと連携する体験をしてもらうことを優先します。

1. Koshian Rocket（以下デバイス）のLEDをスマフォで操作する。
1. デバイス上の光センサーのデータをスマートフォン上に表示する。
1. 光センサーのデータをスマートフォン経由でIDCFクラウド上に送信します。
1. myThingsを使い、光センサーの状況によって通知できるしくみをつくります。

### 構成 

![](https://koshianrocket.ds.jp-east.idcfcloud.com/archi.png)

### 配布物の確認
1. Koshian Rocket
1. Konashi
1. 光センサー
1. ボタン電池
1. iPhone, iPod touch　（講師準備）
1. IDCFクラウドのIDとパスワード　（講師準備）

## 事前準備

#### Yahoo IDを取得する。
チーム内で代表でYahoo IDを取得してください。
アプリとの認証につかうだけなので、手持ちのIDとパスワードでも大丈夫です。
http://id.yahoo.co.jp/start/registration.html

#### Gmail IDを取得する。
チーム内で代表でYahoo IDを取得してください。
メールを送付するだけの目的なので、手持ちのIDとパスワードでも大丈夫です。

## Koshian Rocket（以下デバイス）のLEDをスマフォで操作する。

### Koshian Rocket
マクニカ社のBluetooth® SMARTモジュール「Koshian™」を搭載したラピッドプロトタイピング向け開発キットです。 
Bluetooth Low Energy を搭載したiPhoneやiPod touch、iPadとダイレクトに通信を行え、簡単にデバイスの状態を変更したり、スマホを介してインターネットの様々なサービスと連携ができます。

![構成](https://koshianrocket.ds.jp-east.idcfcloud.com/kousei.png)

### 単体動作確認
1. ボタン電池をいれる<br>
LEDが点灯します。

1. デバイスにKoshianを接続<br>
LEDが消灯します。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/konashi_rocket03.png)

### konashi.jsをつかってLEDを操作する

ipod touchの”konashi.js”を起動します。
koshianをJavaScriptだけでコントロールすることができるようにするためのアプリが「konashi.js」です。複雑なアプリ開発なしに、すぐにkonashiを扱うことができます。koshianを制御する部分はJavaScript、ボタンなどの見た目はHTML/CSSで作ることができます。
![konashijs](https://koshianrocket.ds.jp-east.idcfcloud.com/konashijs.png)


####LED制御プログラムの呼び出し
"konashi.js"を起動します。
"User"を選択し、"idcfchannel"と検索し、でてきたユーザーを選択してください。

<img src="https://koshianrocket.ds.jp-east.idcfcloud.com/image11.PNG" width="320px">

「forked:Koshian Rocket」が表示されます。選択して実行してみましょう

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_03b.png)

####koshianを操作する

アプリが正常に起動するとボタンが一つだけ表示される画面が出ます。「Find Rocket」ボタンを押すと自動的に周囲にある電源が入ったkoshianを探します。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_04a.png) 

接続に成功するとアプリの画面が表示されます。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_04.png) 

スイッチの操作に応じてLEDが点灯すれば成功です！


###光センサーのデータをスマートフォンに送信します。

####Grooveセンサをキットに接続 

koshianに接続した光センサーから照度を取得し、「konashi.js」でスマホ上に照度のグラフを表示します。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/rocket_grove.png) 

####光センサーについて

konashiと光センサーの接続には[**Grove光センサー**](https://www.switch-science.com/catalog/815/)を使用します。これは配線が苦手な人でもコネクタを抜き差しするだけで簡単に回路が組めるパーツです。（キットには含まれていませんので別途購入が必要です）

上記写真のように差し込めば完成です。

####光センサーによる照度の取得 

再び「forked:Koshian Rocket」を選択し、konashiと接続します。光センサーが正しく接続されていれば「光センサー：アナログ値」に数値が表示されます。センサーを手で握るなど「影を作る」と数値が上下しますので試してみてください。 

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_06.png) 

光センサーとの接続はこれだけです。簡単ですね。 

###光センサーのデータをクラウド上に転送する。

iOS経由でIDCFクラウドサーバーにデータを蓄積しグラフ表示します。

####クラウドにKonashi.js(iPod touch)を接続して、センサーのデータを転送する。

koshian rocketのプログラムに、クラウドの情報を追加することで、センサーのデータをクラウドに送ります。
講師が配布した設定をkoshian rocketのアプリ上の入力欄に登録してください。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_06.png)  

配布した資料を参考に設定を入力します。
- IP Address 
- Port 3030番 
- trigger 処理発動となるトリガーのIDです。「trigger-1」を選択 
- User サーバーにログインするID です。「idcf」と入力してください。 
- Password サーバーにログインするパスワードです。 資料に記載されている「Password」を入力してください。 
- デバイス 接続のON/OFFです。 

デバイス項目のスイッチをONにすると**「READY!」**状態になり接続が完了します。 

クラウド上に転送されたデータをもとに、明るさのグラフが表示されます。
手持ちのPCやスマホで管理WebアプリのURLにアクセスすると、同様にグラフを見ることができます。
クラウドにデータを転送したことで、多くのひとから参照、利用可能になりました。

## 一定値より暗くなると、myThingsを利用してメールに通知する。

光のレベルが"3"以下になると、メールに仕組みを作ります。

#### myThingsに通知する条件を設定する。

光センサーの状態によって、IDCFチャンネルサーバ経由でmyThingsへ通知する連携条件（トリガー）の設定をします。
 
![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_07.png)  

- 閾値 明るさの基準です。明るさがこの数値を下回るとmyThingsとの連携条件（トリガー）がONになります。
- 有効 myThings連携の有効、無効です。"**有効**"にしましょう。 
- 明るさ 現在センサーが取得している明るさです

今回は例として「閾値:3」としてください。 
つまり「明るさ」が「３より暗い」時、myThingsとの連携が可能になります。 
センサーへの明るさを調整して、連携条件がON/OFFすることを確認してください。

### myThingsを利用して、光センサーの状態を通知する。

#### myThingsの設定

指定した条件時に起動する処理をmyThingsで設定してみましょう。
[**myThingsアプリ**](https://itunes.apple.com/jp/app/id987874862)を立ち上げます。 
 
最初に取得したYahoo IDを入力してください。

ホーム画面から右上のプラスボタンをタップします。 

![](https://koshianrocket.ds.jp-east.idcfcloud.com/mything_01.png) 

組み合わせ作成画面ではトリガーとアクションのチャンネルをプラスボタンをタップして選択します。 
今回はトリガーは"IDCF"を選びます。

チャンネルの初回登録には、認証連携設定をする必要があります。
"IDCF"の登録方法は以下のとおりです。
 
![](https://koshianrocket.ds.jp-east.idcfcloud.com/mything_00.png) 

- IPアドレス メールに記載されているIPアドレスを入力
- 認証token  メールに記載されている**(keyword : owner)**のtokenを入力。（似たようなものが多いので注意）

アクションは"Gmail"を選びます。
"Gmail"の登録方法は以下のとおりです。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/mything_02.png) 
 

- トリガー IDCFとの連携では５種類のトリガー（連携条件）が指定できます。今回は前項で設定した「trigger-1」を使用します。
- アクション トリガーを満たした時に行う動きになります。今回は最もシンプルな「プッシュ通知」にします。メッセージは任意な物も可能ですが今回は候補から選択できる「text1」「text2」を選択します 

アクションで指定した「text1」「text2」は何を表示するもの物なのか？サンプルコードのJavaScriptを順番に見てみます。まずは20行目、21行目を確認してください。

```
var trigger_title = '光センサの閾値監視';
var trigger_message = '閾値を超えました。: ';
//「trigger_title」と「trigger_message」に文字列が入っています。次に113行目を見てみます

var trigger_value = trigger_message + value;
//「trigger_value」に「trigger_message」と「value（照度）」を合体させたものが代入されました。次に122行目～126行目を見てみます。

conn.data({
'uuid': trigger_uuid,
'text1': trigger_title,
'text2': trigger_value
});
```
   
「conn.data」はmyThingに送るデータになります。これで「text1」「text2」が何を指すか分かりましたね。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/mything_02b.png)  

アクションの設定が完了したら保存と実験をします。

- 編集保存 トリガーとアクションの編集を保存します。必ず保存しましょう。 
- 手動実行 プッシュ通知は通常15分ごとの通知になりますが「手動実行」を行う事によりすぐに実行する事が出来ます 

![](https://koshianrocket.ds.jp-east.idcfcloud.com/mything_03.png)  

手動実行の結果です。
光センサーを暗くした時、光センサーを明るくした時、閾値を変えた時。通知はどうなるでしょうか？またはフォークしたソースコードの「text1」「text2」を更新したらどうなるでしょうか？ 

色々試してみて、慣れてきたら他のアクションとも組み合わせてみましょう！
