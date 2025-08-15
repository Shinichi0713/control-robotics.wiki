<html>
<body>
<!--StartFragment--><html><head></head><body><p>ROSを動作させるための環境は、大きく分けて <strong>OS・ハードウェア・開発ツール</strong> の3要素で考えると整理しやすいです。<br>
以下では、初心者がROS（特にROS 2）を学ぶために必要な環境を、用途別にまとめます。</p>
<hr>
<h2>1. OS（基本はUbuntu）</h2>
<p>ROSはLinux上で動作することを前提に設計されています。<br>
特にUbuntuのLTS（長期サポート）版が推奨です。</p>

ROS 2のバージョン | 推奨Ubuntu
-- | --
Humble Hawksbill | Ubuntu 22.04 LTS
Iron Irwini | Ubuntu 22.04 LTS
Jazzy Jalisco | Ubuntu 24.04 LTS


<hr>
<h2>4. ネットワーク環境</h2>
<ul>
<li>
<p><strong>複数マシンで動かす場合</strong>（例: ノートPCとRaspberry Piを連携）</p>
<ul>
<li>
<p>同じLAN内に接続</p>
</li>
<li>
<p>マルチキャスト通信が可能なネットワーク設定</p>
</li>
</ul>
</li>
<li>
<p><strong>インターネット</strong>はパッケージ導入や依存関係解決に必須</p>
</li>
</ul>
<hr>
<h2>5. 典型的な学習構成例（初心者向け）</h2>
<ol>
<li>
<p><strong>Ubuntu 22.04 LTS</strong> を開発PCにインストール（物理 or 仮想）</p>
</li>
<li>
<p><strong>ROS 2 Humble</strong> をAPTでインストール</p>
</li>
<li>
<p><strong>VS Code + ROSプラグイン</strong> でコード編集</p>
</li>
<li>
<p><strong>Gazebo + TurtleBot3シミュレーション</strong> で仮想ロボットを動作確認</p>
</li>
<li>
<p>実機が必要になったら <strong>Raspberry Pi 4 + モーター基板 + LiDAR</strong> を追加</p>
</li>
</ol>
<hr>
<p>もし希望があれば、この環境構築手順を<strong>UbuntuのインストールからROS 2起動までの初心者用セットアップガイド</strong>として、コマンド付きでまとめられます。<br>
それを使えば最短1日でROSを動かせる状態にできます。</p></body></html><!--EndFragment-->
</body>
</html>