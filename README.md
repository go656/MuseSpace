# MuseSpace

Museで作成したインタラクティブな解説・デモのスペース集です。
グラフィックス、物理シミュレーション、地形生成のデモを厳選して掲載しています。

**[スペース一覧ページで見る](https://go656.github.io/MuseSpace/)**

## スペース一覧

| スペース | 内容 |
| --- | --- |
| [粒子法の水 解説付きデモ](https://go656.github.io/MuseSpace/particle-water/) | 2次元WCSPHによる流体シミュレーション。圧力・密度・粘性を変えて確認できる |
| [コーネルボックス レイトレーシング](https://go656.github.io/MuseSpace/cornell-box-raytracing/) | C++によるコーネルボックスのパストレーシング解説とデモ |
| [マイクロファセット・シェーダー](https://go656.github.io/MuseSpace/microfacet-shader/) | Cook-Torrance GGXによる物理ベースシェーディング |
| [地形生成とトレイルのデモ](https://go656.github.io/MuseSpace/terrain-generation-trail/) | 高さマップ地形の生成と、遺伝的アルゴリズムによるトレイル候補の進化 |
| [ストリーミングとLODのデモ](https://go656.github.io/MuseSpace/streaming-lod/) | オープンワールドのチャンク読み込み・破棄と距離によるLOD切り替え |
| [逐次インパルス法デモ](https://go656.github.io/MuseSpace/sequential-impulse/) | 剛体シミュレーションの反復解法と収束の様子 |
| [2Dアクションのデモ](https://go656.github.io/MuseSpace/2d-action/) | 移動・ジャンプ・衝突判定を学ぶ遊べる2Dアクション |

## 構成

スペースごとにフォルダを分け、各フォルダの `index.html` がそのスペース本体です。
ルートの `index.html` が一覧ページです。

```
MuseSpace/
├── index.html                    # 一覧ページ
├── particle-water/               # 粒子法の水 解説付きデモ
├── cornell-box-raytracing/       # コーネルボックス レイトレーシング
├── microfacet-shader/            # マイクロファセット・シェーダー
├── terrain-generation-trail/     # 地形生成とトレイルのデモ
├── streaming-lod/                # ストリーミングとLODのデモ
├── sequential-impulse/           # 逐次インパルス法デモ
└── 2d-action/                    # 2Dアクションのデモ
```

新しいスペースを追加するときは、フォルダを1つ増やし、一覧ページにカードを1枚追加します。
