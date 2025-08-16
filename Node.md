🔹 ノードとは？

ROSで動作する実行単位のプログラム のことです。

ロボットシステムは通常、多数のノードから構成されます。

例: センサーのドライバノード、画像処理ノード、経路計画ノード、モータ制御ノード…

🔹 ノードの役割

情報の発信

例: センサードライバノード → カメラ画像やLiDARデータをトピックとして配信

情報の受信

例: 画像処理ノード → カメラノードから送られてきた画像を購読して処理

情報の変換・処理

受け取ったデータをフィルタリング、座標変換、認識、計画などに利用

他ノードとの通信

Topic（非同期メッセージ通信）

Service（同期リクエスト/レスポンス）

Action（長時間処理を中断・フィードバックつきで実行）

システムをモジュール化

ノードを小さく分けることで再利用性が高くなり、トラブルが発生したときにも影響範囲を局所化できる

🔹 ノードの管理

ノード同士をつなぐ仲介役が ROS Master

「誰がどのトピックをPublishしているか」「誰がSubscribeしているか」を管理する

各ノードは起動時に rospy.init_node('node_name') や ros::init() でROS Masterに登録される

🔹 例：あなたが実行したスクリプトの場合

talker ノード → chatter トピックをPublish（文字列を送信）

listener ノード → chatter トピックをSubscribe（文字列を受信）

timer ノード → 一定周期でイベントを発生（時間制御）

つまり「ひとつのノードは ある特定の役割 を担うプログラム」になっています。

✅ まとめると：
ノードはROSシステムの基本単位で、センサーやアルゴリズムや制御を担当し、トピックやサービスを介して他ノードと協調する役割を持つ。

# ノードのメソッド
いい質問ですね！🙌
`rospy` でノードを定義した後に利用できる主な **メソッド・関数** を整理します。
実際には `rospy` モジュールには非常に多くのAPIがありますが、初心者〜中級者がROSノードを書く際によく使うものを体系的にまとめます。

---

# 🔹 `rospy` の主要メソッド一覧

## 1. ノード管理

* `rospy.init_node(name, ...)`
  ノードを初期化してROS Masterに登録
* `rospy.is_shutdown()`
  ノードが終了すべき状態か確認（Ctrl+Cや終了要求でTrueになる）
* `rospy.signal_shutdown(reason)`
  ノードを明示的に終了

---

## 2. ログ出力

* `rospy.loginfo(msg)`
  情報ログ出力
* `rospy.logwarn(msg)`
  警告ログ出力
* `rospy.logerr(msg)`
  エラーログ出力
* `rospy.logdebug(msg)`
  デバッグログ出力

---

## 3. ループ制御

* `rospy.Rate(hz)`
  指定Hzでループを制御（例: 10Hzループ → `rate = rospy.Rate(10)`)
* `rospy.sleep(duration)`
  指定秒数スリープ
* `rospy.get_time()`
  現在のROS時間を取得（UNIX時間系のfloat秒）
* `rospy.Time.now()`
  `rospy.Time` オブジェクトで現在時刻を取得

---

## 4. トピック通信

* `rospy.Publisher(topic_name, msg_type, queue_size=N)`
  トピックにメッセージを送信するPublisherを作成
* `rospy.Subscriber(topic_name, msg_type, callback)`
  トピックを購読するSubscriberを作成

---

## 5. サービス通信

* `rospy.Service(service_name, srv_type, handler)`
  サービスサーバを定義
* `rospy.ServiceProxy(service_name, srv_type)`
  サービスクライアントを作成（リクエスト送信用）
* `rospy.wait_for_service(service_name)`
  サービスが利用可能になるまで待機

---

## 6. パラメータサーバ操作

* `rospy.get_param(param_name, default)`
  パラメータサーバから値を取得
* `rospy.set_param(param_name, value)`
  パラメータを設定
* `rospy.has_param(param_name)`
  パラメータが存在するか確認
* `rospy.delete_param(param_name)`
  パラメータを削除

---

## 7. タイマー

* `rospy.Timer(rospy.Duration(period), callback)`
  一定周期でコールバックを呼び出す

---

## 8. スピン（イベントループ保持）

* `rospy.spin()`
  ノードを終了せずにコールバック処理を待ち続ける（SubscriberやTimerを利用する時に必須）

---

# ✅ まとめ

初心者がまず押さえるべきメソッドは次のものです：

* **ノード管理**: `init_node`, `is_shutdown`, `spin`
* **通信**: `Publisher`, `Subscriber`
* **ループ制御**: `Rate`, `sleep`
* **ログ**: `loginfo`, `logwarn`, `logerr`
* **パラメータ**: `get_param`, `set_param`

