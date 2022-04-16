# 準備

PC と コンピューティング ユニットを tcp で adb 接続しておく。

# サンプルをビルドして試す

まず、Nreal SDK に含まれる ImageTracking シーンを Scenen In Build の 0 番シーンに指定し、ビルドして画像検出の動作を確認する。

実機でアプリを実行したら、**Nreal Light DevKit のグラスのカバーをはずし**、Assets/NRSDK/Demos/TrackingImage/Images の下にある画像を印刷したものを見る（グラスのカメラに映す）と、矢印のオブジェクトがそこに表示される。ある程度離れて数秒間見つめる必要があることに注意すること。

## ビルド時の注意

Nreal Light DevKit の SDK バージョンは 27 (8.１ - Oreo) であったが、ビルドしてみたら target version の SDK が入っていなかった。

そのような場合、Unity の Preference から SDK パスを見つけ、SDK パス/tools/bin/sdkmanager "platforms;android-27" を実行して追加すればよい。

コマンドの実行が完了したら追加したら SDK パス/platforms にフォルダが追加される。追加された後は **Unity の再起動をしてから**ビルドすればよい。

# 自分で画像検出のシーンを作ってみる

画像検出の仕組みを知るために、一度その機能を作ってみる。

1. [AssetsForImageTracking.unitypackage](https://github.com/dsuz/nreal2020/raw/master/UnityPackages/AssetsForImageTracking.unitypackage) をダウンロードしてプロジェクトにインポートする
2. インポートしたファイルの画像ファイル (logo) を選んだ状態でメニューの Asssets > Create > NRSDK > TrackingImageDatabase を選び、検出対象の画像のデータベースを作る
   - 複数の画像ファイルを選んだ状態でメニューを選択すれば、データベースに複数の画像を含められる
   - ということは、検出対象の画像は全て同じフォルダに置かなければならないという制限がある
3. メニューの Asssets > Create > NRSDK > SessionConfig を選び、作られたアセットに対して以下のように実行時の設定をする
   1. Image Tracking Mode を ENABLE にする
   2. Tracking Image Database に先の手順で作ったデータベースを設定する
4. 以上で画像検出を有効にして、検出対象の画像を設定することができた
   - なお、画像データベースと実行時の設定をしたアセットは ScriptableObject を使っている
5. 新しいシーンを作って開き、シーンに NRCameraRig, NRInput プレハブを置く
6. NRCameraRig オブジェクトの NR Session Behaviour コンポーネントの Session Config プロパティに、先の手順で作った実行時の設定 (SessionConfig) を割り当てる
7. 新しい GameObject を作って、先ほどインポートした ImageTracker コンポーネントをアタッチする
8. ImageTracker コンポーネントの Prefab に、先ほどインポートした Cube (Pivot) プレハブを割り当てる
9. 新しく作ったシーンを Scenes In Build の 0 番に割り当てて、ビルドして DevKit にインストールする
10. アプリを実行したら画像 (logo) を印刷したものを見ると、画像の上にキューブが表示される

## ImageTracker コンポーネント

最小のコードで画像検出をしているが、Nreal の以下の癖に注意する必要があると感じた。

1. NRFrame.GetTrackables メソッドのオプションを NRTrackableQueryFilter.New にすると、「データベースに登録した各画像を一回だけ検出する」という挙動になる
   1. つまり、一回検出した画像がカメラからはずれてもう一度検出されても GetTrackables メソッドでは検出できない
   2. 一度検出された後は、その時に取得された NRTrackableImage クラスのインスタンスを追跡する必要がある
   3. 取得したインスタンスの GetTrackingState() メソッドを呼んで状態を見ることにより、カメラから外れたかどうか、再検出されたかを追跡できる
   4. 取得したインスタンスの Pose.center.position（Pose は GetCenterPose() で取得できる）を追跡することにより、画像をトラッキングし続けられる
2. 上に書いたように getter メソッドを呼んで状態を取得するなど、プロパティを使った C# ライクな API ではなく C++ ライクな API となっている
3. 他にも NRFrame.GetTrackables メソッドのように C ライクな呼び出しをする関数がある

# DDMS を使って実機で出力されているログを見る

Android の実機で実行した時に（Unity のアプリケーションから出力した）ログを見る方法は知っておかなければならない。以下の要領で見ることができる。

- SDK パス/Tools/monitor.bat を実行して DDMS を起動する

- 実行ログは LogCat ウインドウに出力される

- ログが多すぎるのでフィルタするとよい。Tag = Unity でのフィルタは最低限必要だが、Nreal 上で他にも Unity のアプリが動いているようなので、Application Name でもフィルタしておくとよい。これで Unity アプリ内から Debug.Log で出力したものを実機で実行した際にも見ることができる。

# 参考資料

- [Nreal Light のイメージトラッキング(画像タグ)実装方法](https://shuyo.hatenablog.com/entry/2020/11/11/image-tracking)
- [Image Tracking](https://developer.nreal.ai/develop/unity/image-tracking)