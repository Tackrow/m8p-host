# M8P Host

M8P Host は、iPhone・iPad・Mac の M8P から自分の Mac に接続して、画面の表示とリモート操作を行うためのホストアプリです。
このリポジトリでは Mac App Store を経由しない直接配布版を提供します。

## ダウンロード

配布準備中です。初回リリース公開後は [Releases](https://github.com/Tackrow/m8p-host/releases) からダウンロードできます。

公開後のインストール手順:

1. `M8P-Host-latest.dmg` をダウンロードして開く
2. `M8P Host` を `Applications` へドラッグ
3. アプリを起動し、画面収録・アクセシビリティなどの必要な権限を許可する

配布するアプリと DMG は Developer ID で署名し、Apple の公証を受けます。同じリリースの ZIP はアプリ内アップデート用です。手動インストールには DMG を使用してください。

## アップデート

直接配布版は Sparkle によるアプリ内アップデートに対応します。アップデート情報と署名付き ZIP を配布し、署名検証後に更新する仕組みです。手動確認は M8P Host の画面またはメニューバーの「アップデートを確認」から行えます。
Mac App Store 配布版の更新は App Store で行います。

## 動作環境

- macOS 14 以降
- 接続元には M8P が必要です

詳しくは [M8P 製品ページ](https://www.atureal.com/products/m8p) をご覧ください。

## このリポジトリについて

M8P Host の公式配布専用リポジトリです。公開リリースには DMG、ZIP、`appcast.xml` を掲載します。ソースコードは非公開リポジトリで管理しています。

## 不具合報告・お問い合わせ

- [GitHub Issues](https://github.com/Tackrow/m8p-host/issues)
- [サポート](https://www.atureal.com/products/m8p/support)
- [プライバシーポリシー](https://www.atureal.com/products/m8p/privacy)
