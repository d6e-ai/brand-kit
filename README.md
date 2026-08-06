# D6E Brand Kit

D6Eのロゴを、用途別に選びやすく整理したリポジトリです。Webサイトや資料などで利用する場合は、まずSVGを選び、用途に合うマークまたはロックアップを使ってください。

## まず使うファイル

| 用途 | ファイル |
| --- | --- |
| 標準のロゴマーク（明るい背景） | [`logos/mark/d6e.svg`](logos/mark/d6e.svg) |
| 白抜きのロゴマーク（暗い背景） | [`logos/mark/d6e-white.svg`](logos/mark/d6e-white.svg) |
| 白背景の512×512ロゴ | [`logos/mark/backgrounds/d6e-on-white.svg`](logos/mark/backgrounds/d6e-on-white.svg) |
| インク背景の512×512ロゴ | [`logos/mark/backgrounds/d6e-on-ink.svg`](logos/mark/backgrounds/d6e-on-ink.svg) |
| グレー背景の512×512ロゴ | [`logos/mark/backgrounds/d6e-on-gray.svg`](logos/mark/backgrounds/d6e-on-gray.svg) |
| ライトグレー背景の512×512ロゴ | [`logos/mark/backgrounds/d6e-on-light-gray.svg`](logos/mark/backgrounds/d6e-on-light-gray.svg) |
| GLOBALの縦組みロックアップ | [`logos/lockups/global/d6e-global.svg`](logos/lockups/global/d6e-global.svg) |
| GLOBALの横組みロックアップ | [`logos/lockups/global/d6e-global-horizontal.svg`](logos/lockups/global/d6e-global-horizontal.svg) |
| JAPANの縦組みロックアップ | [`logos/lockups/japan/d6e-japan.svg`](logos/lockups/japan/d6e-japan.svg) |
| JAPANの横組みロックアップ | [`logos/lockups/japan/d6e-japan-horizontal.svg`](logos/lockups/japan/d6e-japan-horizontal.svg) |

## ディレクトリ構成

```text
logos/
├── mark/
│   ├── d6e.svg
│   ├── d6e-white.svg
│   ├── d6e-gray.svg
│   ├── d6e-light-gray.svg
│   ├── d6e-mark-512x512.png
│   └── backgrounds/
│       ├── d6e-on-white.svg
│       ├── d6e-on-ink.svg
│       ├── d6e-on-gray.svg
│       └── d6e-on-light-gray.svg
└── lockups/
    ├── global/
    │   ├── d6e-global.svg
    │   └── d6e-global-horizontal.svg
    └── japan/
        ├── d6e-japan.svg
        └── d6e-japan-horizontal.svg
```

各ファイルの機械可読な一覧は [`brand-kit.json`](brand-kit.json) にまとめています。

ここでいう「ロックアップ」は、ロゴマークと `GLOBAL` / `JAPAN` の表記を組み合わせたロゴです。

## 使い分け

- 基本はSVGを使用してください。拡大縮小しても品質を保てます。
- 明るい背景には `d6e.svg`、暗い背景には `d6e-white.svg` を使用します。
- 背景色込みでそのまま使いたい場合は `logos/mark/backgrounds/` の512×512版を使用します。これらは新しいロゴではなく、既存マークを中央配置した背景付きバリエーションです。
- `d6e-on-ink.svg` と `d6e-on-gray.svg` は白抜き、`d6e-on-white.svg` と `d6e-on-light-gray.svg` はインク色のマークです。
- 横幅が限られる場所では `*-horizontal.svg`、縦方向に配置できる場所では通常版のロックアップを使用します。
- `d6e-gray.svg` と `d6e-light-gray.svg` は、モノクロや控えめな表示が必要な場合の既存バリエーションです。
- PNGは512×512pxの白背景画像です。アプリアイコンや固定サイズの用途に使用し、透過が必要な場合はSVGを優先してください。

## 使用上の注意

- ロゴの縦横比を変更しないでください。
- パスの一部を削除したり、回転・変形・装飾・無断の色変更を加えないでください。
- ロゴの周囲には、文字や他の要素が接触しない十分な余白を確保してください。
- 正式なブランドガイドラインや個別の利用指示がある場合は、そちらを優先してください。

## 収録色

以下は、現在収録されているロゴファイルの塗りから読み取れる参照値です。正式なカラーパレットを定義するものではありません。

| 参照 | HEX | 主な収録ファイル |
| --- | --- | --- |
| Ink | `#231815` | 標準マーク、GLOBAL/JAPANロックアップ |
| Gray | `#8A9296` | `d6e-gray.svg` |
| Light gray | `#C7CCCF` | `d6e-light-gray.svg` |
| White | `#FFFFFF` | `d6e-white.svg` |

## 旧ファイル名からの移行

ルート直下にあったファイルは、用途が分かる名前に整理しました。

| 旧ファイル名 | 現在のファイル |
| --- | --- |
| `d6e.svg` | `logos/mark/d6e.svg` |
| `d6e-white.svg` | `logos/mark/d6e-white.svg` |
| `d6e-1.svg` | `logos/mark/d6e-gray.svg` |
| `d6e-2.svg` | `logos/mark/d6e-light-gray.svg` |
| `d6e-512x512.png` | `logos/mark/d6e-mark-512x512.png` |
| `d6e-global.svg` | `logos/lockups/global/d6e-global.svg` |
| `d6e-global-horizontal.svg` | `logos/lockups/global/d6e-global-horizontal.svg` |
| `d6e-japan.svg` | `logos/lockups/japan/d6e-japan.svg` |
| `d6e-japan-horizontal.svg` | `logos/lockups/japan/d6e-japan-horizontal.svg` |

## 利用条件

このリポジトリには、ロゴの利用許諾やライセンス条件の明示はありません。公開・商用利用・改変・第三者への提供を行う前に、権利者へ確認してください。
