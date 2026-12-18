# 3DViewer

iPad・タブレット・PCのブラウザで動く、OBJ / LAS / LAZ ビューア。

- OBJ：.obj と .mtl、テクスチャ画像をまとめて選択して開く
- LAS / LAZ：RGB・標高・反射強度・分類で色分け。LAZは複数コアで並列展開
- 断面オルソ：始点・終点をタップして、その面に正対したオルソ画像を作成。上方向は鉛直／画面の上から選択、回転・裏からの表示、手前・奥の範囲指定、PNG・縮尺付きSVG出力
- 2点計測（斜距離・水平距離・比高・座標）
- ファイルは端末内で処理し、外部には送信しない
- ライブラリをすべて index.html に含めているので、オフラインでも動作

GitHub Pages：https://sirpromenadeendo-source.github.io/3DViewer/
