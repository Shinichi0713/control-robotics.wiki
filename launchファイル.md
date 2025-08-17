複数のノードや設定を一括で起動・管理するためのXMLまたはPython形式のスクリプトファイル のことです。

---

## 1. 背景

ROSのノードは通常

```bash
rosrun パッケージ名 ノード名
```

で1つずつ起動できますが、ロボットアプリケーションはカメラ、SLAM、制御、可視化など**たくさんのノードを同時に動かす必要**があります。
毎回コマンドを1つずつ入力するのは面倒なので、それらをまとめて管理する仕組みが **launchファイル** です。

---

## 2. 役割

* 複数ノードを一括起動
* 引数（パラメータ）の設定
* 環境変数の指定
* ネームスペースの付与
* 条件分岐で起動可否の切り替え
* 他のlaunchファイルの呼び出し

---

## 3. 例（ROS1のXML版）

### `example.launch`

```xml
<launch>
  <!-- 1. パラメータを設定 -->
  <param name="use_sim_time" value="true"/>

  <!-- 2. カメラノードを起動 -->
  <node pkg="usb_cam" type="usb_cam_node" name="camera" output="screen">
    <param name="video_device" value="/dev/video0"/>
    <param name="frame_id" value="camera_link"/>
  </node>

  <!-- 3. 画像ビューアを起動 -->
  <node pkg="image_view" type="image_view" name="viewer">
    <remap from="image" to="/camera/image_raw"/>
  </node>
</launch>
```

起動コマンド：

```bash
roslaunch my_package example.launch
```

👉 これで **カメラノード** と **ビューア** が一発で立ち上がります。

---

## 4. ROS2の場合（Python版）

ROS2の`launch`はPython記法が主流です。

### `example_launch.py`

```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        # カメラノード
        Node(
            package='usb_cam',
            executable='usb_cam_node_exe',
            name='camera',
            parameters=[{'video_device': '/dev/video0'}]
        ),

        # ビューア
        Node(
            package='image_tools',
            executable='showimage',
            name='viewer'
        ),
    ])
```

起動コマンド：

```bash
ros2 launch my_package example_launch.py
```

---

## 5. まとめ

* **launchファイル = ノード起動スクリプト**
* **ROS1** → XMLベース（`.launch`）
* **ROS2** → Pythonベース（`.launch.py`）
* 複数ノード、パラメータ設定、リマップなどを一括管理できる


