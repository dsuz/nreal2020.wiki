# ボタン以外で操作をするには

参考にするサンプルは Input-Interaction シーン

中央の Cube をクリックすると色が変わるが、これをどう実現しているかを見ていく

実現しているのは Cube にアタッチされている Cube Interactive Test である。

スクリプトの中身を見ると、using UnityEngine.EventSystems; して IPointerClickHandler, IPointerEnterHandler, IPointerExitHandler を継承し各メソッドを実装している。

つまり Event System を使っている。参考: [Unity でのインターフェイスと実装](https://github.com/dsuz/csharp-2021/wiki/2nd-term-7th-week)

前回 EventSystem は必要ない、と言ったが、SDK のプレハブにより、EventSystem がない場合は勝手に作られる。既にある場合は既存の EventSystem に Nreal を制御するのに必要なコンポーネントが自動的にアタッチされる。

つまり Nreal ではインタラクションを検出するために Unity の EventSystem を拡張している。ということは、インタラクション検出に Event Trigger コンポーネントも使うことができる。

# オブジェクトをつかむ (grab) には

HandTracking シーンを参考にする

開くとテキストで説明があるが、これは実行すると消えてしまう。説明はコピペしておくか、InstructionsView オブジェクトの Delay Auto Destroy Self コンポーネントの Trigger Destroy On Awake のチェックを外せば消えなくなる。

シーンを実行して Space + マウスで右を向くと、Cube が宙に浮いている。Shift + マウスで手を動かして左ドラッグすると、オブジェクトをつかんで動かすことができる。

## ゼロからオブジェクトをつかむ機能を作るには

1. 新しいシーンに NRCameraRig と NRInput を置き、NR Input の Emulate Virtual Display In Editor のチェックを外す。これは前回と同じ。
2. NR Input の Input Source Type を Hands に設定する。
3. Cube を空間に置き、NR Grabbable Object コンポーネントを追加する。
4. 空の GameObject を作り、Collector という名前を付け（名前は何でもよい）、Items Collector コンポーネントを追加する。
5. Collector オブジェクトの子オブジェクトとして Right という名前の空のオブジェクトを作り、NR Grabber コンポーネントを追加する。
6. NR Grabber コンポーネントの設定は、Grab Button = TRIGGER, Hand Enum = Right とする。
7. Right に適当な Collider (3D) を追加して Trigger に設定する。この Trigger の範囲に入ったものをつかむことができる。
8. Right を複製 (Duplicate) して Left という名前に変え、NR Grabber の Hand Enum = Left とする。
9. Collector オブジェクトの Items Collector コンポーネントの Right Grabber, Left Grabbler, Items Arr にそれぞれ Right, Left, Cube オブジェクトをアサインする。

全て設定すると以下の画像のようになる。この状態でシーンを実行すれば、Cube に近づいていき掴んで動かすことができる。

![](https://user-images.githubusercontent.com/4126881/161414532-4b2e6b9a-dd60-4cee-867c-5a0719e63146.png)

# その他

次回は画像（マーカー）検出を扱う予定。ここまでやれば初期に提案されたようなことは実現できる。
