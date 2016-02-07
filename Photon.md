# Photon

## ユーザが通信をする過程

### ゲーム開発段階
1. Photonにユーザ登録をしてAppIDを入手する。
2. UnityのAssetStoreからPhotonのAssetをインポートする。
3. 通信をするオブジェクトにPhotonViewというスクリプトを追加する。
4. ネットワーク通信関連のスクリプトコードを書いて終わり。

### プレイ段階
1. 起動した段階でマッチングサーバに勝手に接続されている。
2. マッチングルームを作ったり、探したりしてルームに入る。
3. プレイヤ同士で通信開始。

### 通信方法
基本的には二種類ある。

#### 同期するオブジェクトをprefabで登録しておく
同期するオブジェクトをprefabで登録しておくと、プレイヤーの一方がprefabをインスタンス化したときに通信をしている全プレイヤも同じprefabを自動でインスタンス化する。基本的に位置情報(Transform)と角度(Rotation)が同期される他、スクリプトを書けば他の情報も同期できる模様。

#### ルーム内プレイヤに送信したい関数(メッセージ・イベント)を予め登録しておく
関数を[PunPRC]を使って予め登録しておけば、相手側で関数を呼び出させることが可能。
その相手はマスタプレイヤーのみとか、自分自身だけとか、全員へとかできる。

## 参考サイト
* [Photonのドキュメント](index.html)

* [Unityで PhotonCloudを使ってリアルタイム・マルチプレイヤーゲームを作っちゃおう【導入編】](http://www.slideshare.net/GMOCloudJP/unity-photoncloud?related=1)</br>
これ読めばサンプルゲーム起動までは一瞬でできる。ついでに応用編とか読むと良い。

* [Unity関連の情報格納庫...のPhotonページ](http://ft-lab.ne.jp/cgi-bin-unity/wiki.cgi?page=unity_photon_cloud)</br>
スクリプト関係の使い方が軽く書かれている。

* [MercuryStudio](http://mrcrystd.blogspot.jp/2013/11/photoncloud_9.html)</br>
Photonのスクリプトチュートリアルてきな？

* [How to create an online multiplayer game with Photon Unity Networking](http://www.paladinstudios.com/2014/05/08/how-to-create-an-online-multiplayer-game-with-photon-unity-networking/)</br>
Photonのスクリプトについての解説。英文だけどコードを読めばだいたい雰囲気が伝わる気がする。

* [Photon Unity Networking Free内のソースよんだので覚え書きいろいろ。](https://gist.github.com/masayuki5160/8489056)</br>
マッチングとか通信関係のソースコードがそのままペタリと貼ってあるから分かりやすい。

* [グローバルゲームジャム2015で悩んだ事とかPhotonとか技術的な事とか](http://kanonji.info/blog/2015/01/29/%E3%82%B0%E3%83%AD%E3%83%BC%E3%83%90%E3%83%AB%E3%82%B2%E3%83%BC%E3%83%A0%E3%82%B8%E3%83%A3%E3%83%A02015%E3%81%A7%E6%82%A9%E3%82%93%E3%81%A0%E4%BA%8B%E3%81%A8%E3%81%8Bphoton%E3%81%A8%E3%81%8B%E6%8A%80/)</br>
Photonをある程度知った後に読むと良いかも。

* [【Unity、PUN】Photon Unity Networkingのコールバックメソッド一覧](http://naichilab.blogspot.jp/2014/12/unitypunphoton-unity-networking.html)</br>