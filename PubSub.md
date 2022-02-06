## PubSubしなくてもweb3.shh（ethereum whisper）使えばメッセージのやり取りはできる

## グループ機能実装時にgossippubとか使う？

### 接続
* 手動WebRTC接続用の設定ファイルを吐き出して読み込めるようにする？[参考](https://qiita.com/yusuke84/items/43a20e3b6c78ae9a8f6c)
* 直球の[ライブラリ](https://github.com/cjb/serverless-webrtc)があった
* libp2pで似たようなことやってそうな[ライブラリ](https://github.com/libp2p/js-libp2p-webrtc-direct)
* DHTを使った[ライブラリ](https://github.com/libp2p/js-libp2p-kad-dht)
* シグナリングサーバー有りでの[過去のPubSub実装](https://github.com/KingYoSun/frepla/blob/master/assets/js/webrtc.js)