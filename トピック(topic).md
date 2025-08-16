ROSにおける トピック (Topic) は、ノード間でメッセージをやり取りする「通信チャンネル」です。

🔹 トピックの定義の仕組み

実は ROSでは「トピックを明示的に定義するファイルや宣言」は不要 です。
トピックは Publisher や Subscriber を作成した瞬間に「自動で作られる」 仕組みになっています。

例1: Publisher側で作られる場合
pub = rospy.Publisher('chatter', String, queue_size=10)


'chatter' → トピック名

String → メッセージ型

queue_size=10 → バッファサイズ

この1行で、/chatter というトピックが定義された ことになります。
→ あとは pub.publish("hello") でデータを流すと、同じトピックを購読しているノードに届きます。

例2: Subscriber側で作られる場合
sub = rospy.Subscriber('chatter', String, callback)


'chatter' というトピックを購読

String 型のメッセージが来たら callback を実行

もしまだPublisherが存在しなくても、このSubscriberを起動した時点で「/chatter を購読中」という状態がROSマスターに登録されます。
その後Publisherが起動すれば接続が確立されます。

🔹 トピックの確認方法
1. トピック一覧を見る
rostopic list

2. トピックの型を確認
rostopic type /chatter

3. 流れているデータを確認
rostopic echo /chatter

🔹まとめ

トピックはPublisher/Subscriberを作成した時点で自動生成される

トピック名とメッセージ型が一致すれば通信できる

rostopic コマンドで状態を確認できる