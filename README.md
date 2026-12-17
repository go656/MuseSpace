# MuseSpace

Museで作成したインタラクティブな解説・デモのスペース集です。

**[スペース一覧ページで見る](https://go656.github.io/MuseSpace/)**

## スペース一覧

| スペース | 内容 |
| --- | --- |
| [コーネルボックス レイトレーシング](https://go656.github.io/MuseSpace/cornell-box-raytracing/) | C++によるコーネルボックスのパストレーシング解説とデモ |

## 構成

スペースごとにフォルダを分け、各フォルダの `index.html` がそのスペース本体です。
ルートの `index.html` が一覧ページです。

```
MuseSpace/
├── index.html                    # 一覧ページ
└── cornell-box-raytracing/
    └── index.html                # コーネルボックス レイトレーシング
```

新しいスペースを追加するときは、フォルダを1つ増やし、一覧ページにカードを1枚追加します。
