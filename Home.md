# Nreal Light Developer Kit メモ

## ハードウェア

Nreal Light Developer Kit の機器は グラス・コンピューティング ユニット・コントローラーで構成されている。

### グラス

ノーズパッドは変えた方がよい。メガネがかなり上に来る（下が見えてしまうくらい）ようにするとよい。

ツルについている２つのボタンはブライトネスを調節する。

### コントローラー

コンピューティング ユニットと Bluetooth 接続する。

下（ライトが付いていない方）を長押しすると、キャリブレーションされる。

### コンピューティング ユニット

1. USB micro B 端子 - 電源（充電）のみ使用可能
2. USB type C 端子 - 電源（充電）、PC との接続、グラスとの接続に使う。グラスを差し込むと Nreal Light のランチャーが起動する。
3. ボリューム - 側面についている２つペアのボタンで音量を調節する
4. 電源ボタン - 短く押すとスリープ/復帰、長く押すと再起動/電源オン。電源オフのやり方は不明。
5. LED - 緑色で速く点滅している時は OS 起動/シャットダウン中。ゆっくり点滅している時、緑色で点灯している時は使用可能（違いは不明）。点灯していない時はスリープ状態。

## コンピューティング ユニットとの VNC 接続

[scrcpy](https://github.com/Genymobile/scrcpy/releases/tag/v1.23) を使ってコンピューティング ユニットと接続する。scrcpy には adb コマンドが含まれているので、それを使う。

### USB 接続を使う

まずは USB 接続を使う。コンピューティング ユニットの USB type C 端子を PC と接続する。

adb devices コマンドを実行して adb 接続を確認できたら、scrcpy.exe を起動する、または scrcpy -d（-d は明示的に USB 接続を指定するオプション）を実行してコンピューティング ユニットに接続する。

コンピューティング ユニットに接続できたら、ユニットを Wifi に接続し、IP アドレスを控えておく。次は Wifi での接続を試みる。

### ネットワーク接続を有効にする

adb tcpip 5555 コマンドを実行してコンピューティング ユニットの 5555 番ポートでリッスンさせる。

adb connect <IP アドレス>:5555 コマンドを実行して Wifi 経由での ADB 接続をさせる。

adb devices コマンドを実行して、指定した IP アドレス・ポートに対して adb 接続が確立されていることを確認する。Wifi 経由で adb 接続されていたら、USB type C ～ PC 間の USB 接続は抜いてよい。

scrcpy.exe を起動するか scrcpy -e（-e は明示的に tcp 接続を指定するオプション）を実行してコンピューティング ユニットに接続する。

### コンピューティング ユニットのリスニングをやめる

adb kill-server コマンドを実行するとリスニングは停止する。

## Unity 上での操作方法

Unity の空のプロジェクトを作り、[Nreal Unity SDK](https://developer.nreal.ai/download) をインポートしておく。

Input-Interaction シーンで説明する。

### 実行する前に

NRInput オブジェクト - NR Input コンポーネント - Emulate Virtual Display In Editor のチェックを外しておく。このプロパティはチェックが入っている時はスマホでの操作を、チェックが入っていない時はコントローラーでの操作をエミュレートする。スマホをエミュレートした状態での操作は難しいので、まずはコントローラーで慣れた方がよいでしょう。

### シーン実行中の操作（コントローラー）

以下は「コントローラーでの操作をエミュレートしている」時の操作方法です。

1. Shift + マウス移動 - コントローラーを傾けてポインターを動かす
2. マウス左クリック - コントローラーの中央ボタンを押す
3. マウス右クリック - コントローラーのランプ側のボタンを押す
4. マウスホイールクリック - コントローラーのホームボタンを押す
5. WASD - 視点の平行移動
6. スペース + マウス移動 - 視点を回転させる
7. カーソルキー - 上下左右にコントローラーをスワイプする

### シーン実行中の操作（スマホ）

仮想デバイス上をドラッグ

仮想デバイス上で左クリック

## 最低限のシーンを作る

1. 新しいシーン (Empty) を作る
2. NRCameraRig, NRInput プレハブを配置する
3. NRInput の Emulate Virtual Display In Editor はチェックを外しておく
4. Canvas と Button を作る
5. Canvas を以下のように設定する
   - Render Mode - World Space
   - Pos X, Pos Y, Pos Z = 0, 0, 10（※）
   - Scale X, Y, Z = 0.01, 0.01, 0.01
   - Graphic Raycaster コンポーネントを無効にするか削除する
   - Canvas Raycast Target コンポーネントを追加する
6. EventSystem オブジェクトは使わないので削除する

（※）Pos Z は 15 を超えたあたりから Ray が届かず反応しなくなる。

以上ができたら、実行して Shift + マウスで Ray を動かし、クリックでボタンが反応することを確認してみましょう。

ボタンの反応がわかりにくいので、以下のように Button の Highlighted Color, Pressed Color, Selected Color に鮮明な色を割り当てておくとわかりやすいでしょう。

![](https://user-images.githubusercontent.com/4126881/160242399-e8697a5f-e588-48d4-b7a9-641345212841.png)

## ビルドする時の注意

デフォルトのグラフィック API が Vulkan になっていると、グラフィックが表示されない。[『Unity初心者でも分かるNreal Lightの開発準備』の「環境設定」](https://zenn.dev/alucky7th/articles/3c59edaa9d3b32#%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)を参照して Project Settings を適切に構成する必要がある。

## 参考

- [Nreal Light Controller](https://developer.nreal.ai/develop/unity/controller)





