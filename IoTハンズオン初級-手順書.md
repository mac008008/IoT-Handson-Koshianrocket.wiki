### 目的
自作デバイスをクラウドに接続する体験をとおして、IoTの世界を体験します。

### 内容
マクニカ製の[Koshian](http://www.m-pression.com/ja/solutions/boards/koshian)をベースにしたIoT学習キット（Koshian Rocket）をつかい実習を行います。
IoTの定義や各々の技術の話はせずに、実際にデバイスをスマホやクラウドにつなげ、他のサービスと連携する体験をしてもらうことを優先します。

1. Koshian Rocket（以下デバイス）のLEDをスマフォで操作する。
1. デバイス上の光センサーのデータをスマートフォン上に表示します。
1. 光センサーのデータをスマートフォン経由でIDCFクラウド上に送信します。
1. myThingsを使い、光センサーの状況によって通知できるしくみをつくります。

### 構成 


### 準備の確認
1. WiFiに接続されたPC
2. iPhone, iPod touch
3. IDCFクラウドへのサインアップ

### 配布物の確認
1. Koshian Rocket
1. Konashi
1. ボタン電池
1. [アンケート](http://goo.gl/forms/kGahWa4zDS)
1. クーポンコード
MYTG215A1215

### 貸与品の確認
1. 照度センサー

### 注意事項
1. キットの取り扱いについて

## Koshian Rocket（以下デバイス）のLEDをスマフォで操作する。

### Koshian Rocket
マクニカ社のBluetooth® SMARTモジュール「Koshian™」を搭載したラピッドプロトタイピング向け開発キットです。 
Bluetooth Low Energy を搭載したiPhoneやiPod touch、iPadとダイレクトに通信を行え、簡単にデバイスの状態を変更したり、スマホを介してインターネットの様々なサービスと連携ができます。

![構成](https://koshianrocket.ds.jp-east.idcfcloud.com/kousei.png)

### 単体動作確認
1. デバイスにKoshianを接続
1. ボタン電池をいれる

![](https://koshianrocket.ds.jp-east.idcfcloud.com/konashi_rocket03.png)

### konashi.jsをつかってLEDを操作する

1. konasi.jsのiPhone /iPod touchへのインストール

- Phoneアプリ「konashi.js」をAppleStoreからダンロードします。
koshianをJavaScriptだけでコントロールすることができるようにするためのアプリが「konashi.js」です。
複雑なアプリ開発なしに、すぐにkonashiを扱うことができます。koshianを制御する部分はJavaScript、ボタンなどの見た目はHTML/CSSで作ることができます。

![konashijs](https://koshianrocket.ds.jp-east.idcfcloud.com/konashijs.png)

koshianとiOSはBluetoothで通信するためiPhoneの設定からBluetoothをオンにします。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/iphone-bluetooth-ios8.png)


1. jsdo.itのサインアップと読み込み

「konashi.js」を操作するプログラムはWebサービス「jsdo.it」で作成します。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/jsdoit.png)

####jsdo.it とは？

「jsdo.it」はWEBデザイナー、マークアップエンジニア、JavaScriptエンジニアといったフロントエンドエンジニアのための、コードコミュニティです。 書いたその場で動かせるオンラインエディターだから、コードはWeb上に保存、作品として公開できます。技術に自信がなくても大丈夫！共有されているコードをアレンジして、最先端のテクニックを手に入れましょう。
「jsdo.it」にはフォークと言う「別のユーザーが公開しているソースコードを自分なりのアレンジを加えて新しい作品をつくる機能（勿論そのまま使ってもOKです！）」があります。

####jsdo.itのアカウントの作成

最初にWebブラウザから[jsdo.it](http://jsdo.it/)にアカウントを作成しログインします。
jsdoitは他のWebサービスのアカウントで簡単にログインする事が可能です

![](https://koshianrocket.ds.jp-east.idcfcloud.com/jsdoit_accoutn.png) 


####サンプルコードにアクセス、フォーク

PCで(サンプル)[http://jsdo.it/idcfchannel/Ow9J]にアクセスします。
これがmyThingsをはじめようキット(Konashi Edition)（※リンク未設定）サンプルコードになります。

早速、自身でサンプルコードを編集できるようにフォークしましょう。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_01.png)

フォークすると対象のソースコードの中が確認できます。自分なりのアレンジを加える場合はここでソースコードの改変を行います。今回は何も変更せずに「FinishEditing」ボタンを押して終了します。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_02.png)

####iOSからデバイス接続

次にiPhoneの「konashi.js」を起動し「User」のボタンから「jsdo.it」で作成した自分のアカウントを検索します。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_03.png)

 アカウントの検索

自分のアカウントを選択すると、先ほどWeb上でフォークしたソースコード「forked:Koshian Rocket」が表示されます。選択して実行してみましょう

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_03b.png)

####koshianを操作する

アプリが正常に起動するとボタンが一つだけ表示される画面が出ます。「Find Rocket」ボタンを押すと自動的に周囲にある電源が入ったkoshianを探します。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_04a.png) 

接続に成功するとアプリの画面が表示されます。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_04b.png) 

スイッチの操作に応じてLEDが点灯すれば成功です！


###光センサーのデータをスマートフォン経由でIDCFクラウド上に送信します。

####Grooveセンサをキットに接続 

koshianに接続した光センサーから照度を取得し「konashi.js」でiOS経由でIDCFクラウドサーバーにデータを蓄積しグラフ表示。一定の照度を超えるとmyThingsで通知する仕組みを作ります。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/rocket_grove.png) 

####光センサーについて

konashiと光センサーの接続には[**Grove光センサー**](https://www.switch-science.com/catalog/815/)を使用します。これは配線が苦手な人でもコネクタを抜き差しするだけで簡単に回路が組めるパーツです。（キットには含まれていませんので別途購入が必要です）

上記写真のように差し込めば完成です。

####光センサーによる照度の取得 

再び「forked:Koshian Rocket」を選択し、konashiと接続します。光センサーが正しく接続されていれば「光センサー：アナログ値」に数値が表示されます。センサーを手で握るなど「影を作る」と数値が上下しますので試してみてください。 

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_05.png) 

光センサーとの接続はこれだけです。簡単ですね。 

###IDCFクラウドの準備

次に取得した照度データをmyThingsで使用するには事前にIDCFクラウドサーバーの準備が必要です。難しそうですがAPIサービスを使用してmyThingに接続するサーバーにチャンネル（窓口）を簡単に作成する事ができます。順を追って準備してみましょう。

####IDCFクラウドのサインアップ（本日はとばします）
今回は事前にサインアップがすんでいる想定なので、こちらのハンズオンは行いません。
詳細な手順は[**こちら**](http://www.idcf.jp/cloud/order.html)を参照ください。

####IDCFクラウドのログイン
[**こちら**](https://account.idcfcloud.com/)にアクセスして、事前に登録しているIDとパスワードでログインします。

####クーポンコードの投入
配布されたクーポンコードを登録します。
3,000円分の無料利用が可能になります。

画面右上の"アカウント設定"を選択し、"クーポンコード"を選択します。
![](https://koshianrocket.ds.jp-east.idcfcloud.com/coupon1.png)  
![](https://koshianrocket.ds.jp-east.idcfcloud.com/coupon2.png) 

"クーポンコード"として、MYTG215A1215と入力。 
3,000円分のクーポンが登録されたことを確認してください。 

![](https://koshianrocket.ds.jp-east.idcfcloud.com/coupon3.png) 

####IDCFチャンネルサーバーを準備 

IDCFクラウドサービスにログイン後、メインメニューから「西日本エリア」を選択します（機能に違いはありませんが便宜上）  
その後「コンピューティング」を選択します。 

左メニュー下部の「API」をクリックします。
表示される「エンドポイント」、「API key」、「Secret Key」の3つが必要な情報になります。 

![](https://koshianrocket.ds.jp-east.idcfcloud.com/idcf_02.png) 

次にIDCFクラウド上で、Koshian Rocketからのデータをうけとる、IDCFチャンネルサーバを自動構築します。

[**IDCF Channel Install**](https://getmythings.space/?/key)にアクセスしてください。 

![](https://koshianrocket.ds.jp-east.idcfcloud.com/idcf_03.png)  

先程確認したAPIキー等を埋めていきましょう。 
「次へ」をクリックすると仮想サーバの詳細記入画面になります。 

![](https://koshianrocket.ds.jp-east.idcfcloud.com/idcf_04.png)  

- ZONES サーバー構築するエリアの選択です。ここでは西日本を選びます。 
- OFFERING サーバーの種類です。「light.S1」を選んでください。 
- NAME サーバーの名称です。自由に分かりやすい物を付けましょう。 
- EMAIL サーバー設定の完了後連絡が来るメールアドレスになります。自身の確認できるメールアドレスを記入してください。 

「作成」をクリックするとサーバーログが表示されます。閉じずに放置してください。10~20分すると**2通**のメールが登録したメールアドレスに来ます。（時間差があるので注意してください）

2通目のメール：IDCFチャンネルをインストールしました。は、大変重要なので廃棄しないでください。
2通目のメールを受領したらインストール完了です。 

なお、サーバーのインストールは手動でも可能です。
その場合は(myThingsをはじめよう：サーバーの準備・認証)(http://www.idcf.jp/cloud/iot/detail01.html)をご参照ください。 

####IDCFチャンネルサーバとKonashi.js(iPhone)を接続する。

前項IDCFクラウドの準備で用意したサーバーの各種情報と設定を、konashi.jsで起動したkoshian rocketのパラメーターに記入します。 

![](https://koshianrocket.ds.jp-east.idcfcloud.com/advance_06.png)  

- IP Address 「IDCFチャンネルをインストールしました」メールに記載されているIPアドレスを入力 
- Port 3030番 
- trigger 処理発動となるトリガーのIDです。「trigger-1」を選択 
- User サーバーにログインするID です。「idcf」と入力してください。 
- Password サーバーにログインするパスワードです。 メールに記載されている「BASIC認証Password」を入力してください。 
- デバイス 接続のON/OFFです。 

デバイス項目のスイッチをONにすると「READY!」状態になり接続が完了します。 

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
(**myThingsアプリ**)[https://itunes.apple.com/jp/app/id987874862]を立ち上げます。 
 
事前にmyThingsアプリにIDCFサーバーとの認証連携設定をする必要があります。詳しい手順は(「myThingsをはじめよう：サーバーの準備・認証 -IDCFを認証する-」)[http://www.idcf.jp/cloud/iot/detail01.html#post02-04]をご参照ください。  
 
![](https://koshianrocket.ds.jp-east.idcfcloud.com/mything_00.png) 

- IPアドレス メールに記載されているIPアドレスを入力
- 認証token  メールに記載されている**(keyword : owner)**のtokenを入力。（似たようなものが多いので注意）

認証が完了したらホーム画面から右上のプラスボタンをタップします。 

![](https://koshianrocket.ds.jp-east.idcfcloud.com/mything_01.png) 

組み合わせ作成画面ではトリガーとアクションのチャンネルをプラスボタンをタップして選択します。 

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












  作成VMは以下の通り  
  :warning: 途中でDownloadした秘密鍵をかならず保管しておいてください。  

    *light.S1  
    *Ubuntsu Server 14.04 LTS 64-bit  
    *ホスト名：node-red  
    *グループ名：任意  
      
  :information_source:  IDCFコントロール・パネル操作方法の詳細は、[こちら](http://www.idcf.jp/help/cloud/guide/vm_create.html)を参照  

### 2. サーバにセキュリティ設定をする
  ファイアウォール  
    nodered MyIP Custom TCP 1880  
    SSH MyIP SSH 22  

  ポートフォワード  
    ssh TCP 22 TCP 22 node-red  
    nodered HTTP 80 TCP 1880 node-red  

 :information_source:  IDCFコントロール・パネル操作方法の詳細は、[こちら](http://www.idcf.jp/help/cloud/guide/nw_portforward.html)を参照  

### 3. 仮想マシンにSSH接続する
  
* #### Windowsの場合（Tera term使用時）
  
  1. Tera termのDownload  [リンクはこちら](http://osdn.jp/projects/ttssh2/downloads/64118/teraterm-4.89.exe/)から  
  2. exeファイルの実行（Tera termのインストール）
  3. Tera termを起動する  
  4. ホストに実行マシンのIPアドレスを入力  
  5. ユーザー名は「root」、秘密鍵にはVM作成時に使った秘密鍵を指定  
  
  :information_source: 上記説明でよくわからない方は、[こちら](http://www.idcf.jp/help/cloud/guide/pdf/IDCFCloud_installation_guide.pdf)の
P9を参考にしてください。  


* #### Mac、Linuxの場合  

  1. ターミナルを開く   
  2. VM作成時に使った秘密鍵のパーミッションを600に変更する   
  
    ```bash
    chmod 600 ssh_private_key
    ```
  
  3. 仮想マシンにSSH接続する

    ```bash
    ssh root@xxx.xxx.xxx.xxx -i ssh_private_key
    ```


### 4．仮想マシンにソフトウェアをインストール  

#### Node.jsとnpmのインストール  

  ```sh
sudo add-apt-repository ppa:chris-lea/node.js 
sudo apt-get update
sudo apt-get install nodejs
sudo apt-get install npm
node -v
v0.10.37
  ```

#### node-REDのインストール  

  ```sh
sudo npm install -g --unsafe-perm node-red
  ```
  
node-gypで多少エラーがでますが、動作に影響はないので気にせずにさきにすすみます。  
  
#### node-REDの起動  

  ```
node-red
  ```

### 5. Node-REDの設定  
#### Node-REDへのアクセス  
  
ブラウザより以下にアクセスする。XXXはnode-REDの起動しているサーバのグローバルIPアドレスを入力する。  
http://XXX.XXX.XXX.XXX:1880  
  
  
    
## Node-RED操作手順  
  
#### Hello World  
#### twitter情報の取得  
#### センサーデータの情報取得  
#### MQTTで天気情報を取得  
#### データの保管  

:information_source: こちらのサイトに詳しい情報があります。興味がでてきたらこちらで調べてみてください。[http://nodered.org/docs/](http://nodered.org/docs/)  
  
  
  
## 環境の停止、削除 
  

#### サーバの停止、削除  
1. IDCFクラウドコンソールから、西日本リージョン > コンピューティングを選択。  
2. 仮想マシンを選択。  
3. 該当サーバの停止、削除を行います。  
  
*停止ではDiskの課金はとまりません。完全に課金を止めたい場合は削除してください。 