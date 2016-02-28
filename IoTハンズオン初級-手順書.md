
## 最初に

### 目的
自作デバイスをクラウドに接続する体験をとおして、IoTの世界を体験します。

### 内容
マクニカ製の[Koshian](http://www.m-pression.com/ja/solutions/boards/koshian)をベースにしたIoT学習キット（Koshian Rocket）をつかい実習を行います。
IoTの定義や各々の技術の話はせずに、実際にデバイスをスマホやクラウドにつなげ、他のサービスと連携する体験をしてもらうことを優先します。

1. 大枠の構成について 
1. Koshian Rocket（以下デバイス）のLEDをスマフォで操作する。
1. デバイス上の光センサーのデータをスマートフォン上に表示します。
1. 光センサーのデータをスマートフォン経由でIDCFクラウド上に送信します。
1. myThingsを使い、光センサーの状況によって通知できるしくみをつくります。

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


## 大枠の構成
　1. 全体構成


　1. KoshianRocketについて


　1. Konashi.jsについて


　1. myThingsとIDCFチャンネルについて


## Koshian Rocket（以下デバイス）のLEDをスマフォで操作する。

### Koshian Rocket
マクニカ社のBluetooth® SMARTモジュール「Koshian™」を搭載したラピッドプロトタイピング向け開発キットです。Bluetooth Low Energy を搭載したiPhoneやiPod touch、iPadとダイレクトに通信を行え、簡単に IoTを体験することができます。

![構成](https://koshianrocket.ds.jp-east.idcfcloud.com/kousei.png)

### 単体動作確認
1. デバイスにKoshianを接続
1. ボタン電池をいれる

![](https://koshianrocket.ds.jp-east.idcfcloud.com/konashi_rocket03.png)

### konashi.jsをつかってLEDを操作する

1. konasi.jsのiPhone /iPod touchへのインストール

- Phoneアプリ「konashi.js」をAppleStoreからダンロードします。
koshianをJavaScriptだけでコントロールすることができるようにするためのアプリが「konashi.js」です。
複雑なアプリ開発なしに、すぐにkonashiを扱うことができます。
koshianを制御する部分はJavaScript、ボタンなどの見た目はHTML/CSSで作ることができます。

![konashijs](https://koshianrocket.ds.jp-east.idcfcloud.com/konashijs.png)

koshianとiOSはBluetoothで通信するためiPhoneの設定からBluetoothをオンにします。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/iphone-bluetooth-ios8.png)

1. jsdo.itの読み込み

「konashi.js」を操作するプログラムはWebサービス「jsdo.it」で作成します。

![](https://koshianrocket.ds.jp-east.idcfcloud.com/jsdoit.png)

jsdo.it とは？

「jsdo.it」はWEBデザイナー、マークアップエンジニア、JavaScriptエンジニアといったフロントエンドエンジニアのための、コードコミュニティです。 書いたその場で動かせるオンラインエディターだから、コードはWeb上に保存、作品として公開できます。技術に自信がなくても大丈夫！共有されているコードをアレンジして、最先端のテクニックを手に入れましょう。

最初にWebブラウザから「jsdo.it」にアカウントを作成しログインします。（jsdoitは他のWebサービスのアカウントで簡単にログインする事が可能です）

jsdo.itのアカウントの作成

「jsdo.it」にはフォークと言う「別のユーザーが公開しているソースコードを自分なりのアレンジを加えて新しい作品をつくる機能（勿論そのまま使ってもOKです！）」があります。

さっそくIDCF公式アカウントが公開しているサンプルコードにアクセスしてみます。（下記のリンクをクリック）

IDCF公式サンプルプログラム「Koshian Rocket」
 「Koshian Rocket」

これがmyThingsをはじめようキット(Konashi Edition)（※リンク未設定）サンプルコードになります。

早速フォークしましょう。

 「koshian Rocket」をフォーク

フォークすると対象のソースコードの中が確認できます。自分なりのアレンジを加える場合はここでソースコードの改変を行います。今回は何も変更せずに「FinishEditing」ボタンを押して終了します。

 今回は何も変更せずに「FinishEditing」ボタンを押して終了します。

iOSからデバイス接続

次にiPhoneの「konashi.js」を起動し「User」のボタンから「jsdo.it」で作成した自分のアカウントを検索します。

 アカウントの検索

自分のアカウントを選択すると、先ほどWeb上でフォークしたソースコード「forked:Koshian Rocket」が表示されます。選択して実行してみましょう

 フォークしたプログラムの実行

koshianを操作する

アプリが正常に起動するとボタンが一つだけ表示される画面が出ます。「Find Rocket」ボタンを押すと自動的に周囲にある電源が入ったkoshianを探します。

 周囲のkoshianが自動検索されます

接続に成功するとアプリの画面が表示されます。

 LEDの操作を実行

スイッチの操作に応じてLEDが点灯すれば成功です！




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