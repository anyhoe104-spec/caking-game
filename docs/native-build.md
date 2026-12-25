# Android / iOS 開発ビルド

Capacitor 8.5.1で既存Reactゲームを同梱する構成。`android/` と `ios/` は生成済みで、カスタムアイコン・起動画面を含む。**署名ビルド・実機起動・課金は未検証**。ブラウザ版のセーブを自動的にネイティブ版へ移す機能はない。

## 共通手順

Node.js 22.12以上を使用する。依存関係はlockfileに固定。

```sh
npm ci
npm run native:sync
```

このコマンドはルートパス用Webビルドを作り、両プラットフォームにコピーする。通常の `npm run build` はGitHub Pages向けのため、その出力を直接ネイティブにコピーしない。生成したWeb資産や署名情報はGitに含めない。

ネイティブではService Workerを登録しない。同梱資産を直接使い、アプリ更新時の旧Webキャッシュとの混在を防ぐ。Web/PWAでは引き続きService Workerを使用する。

仮アプリ識別子は `io.github.anyhoe104spec.caking`。ストア登録前に所有者が確定する。変更時は `capacitor.config.json`、Android namespace/applicationId/Javaパッケージ、XcodeのBundle Identifierを同時に更新する。現時点ではストア上に商品やアプリを登録していない。

## Android

```sh
npm run native:android
```

Android Studioで `android/` を開く。現行生成プロジェクトはcompile/target SDK 36、min SDK 24。必要なSDKとJDK 21をAndroid Studio側で準備し、エミュレータまたは端末でRunする。リリースはAndroid Studioの署名付きBundle生成から行う。keystoreやパスワードはコミットしない。

## iOS

macOSのXcodeで以下を実行する。

```sh
npm run native:ios
```

`ios/App/App.xcodeproj` はSwift Package Manager構成。Signing & Capabilitiesで開発チームを設定し、依存パッケージを解決して実行する。iPhoneは縦画面、iPadは複数方向に対応。Archiveと配布はApple開発者アカウント側で行う。

## アイコン・起動画面

アイコンはミフィの表情シート（`art/characters/mify/mify-expressions-b-v1.png` の笑顔のコマ）、起動画面はタイトルロゴ（`art/branding/logo-v1.png`）から `scripts/process_branding.py` で作る（2026-11-08 から。それ以前はコードで描いたケーキ図形の SVG）。

```sh
npm run assets:icons
npm run native:sync
```

192/512px と maskable 512px の PWA アイコン、180px の apple-touch-icon、Android 各密度（通常・丸・アダプティブ前景と背景色）、iOS アイコン、両OSの起動画面を再生成できる。Pillow・numpy・scipy が要る（`python3 -m pip install pillow numpy scipy`）。

## 試遊用APK（GitHub Actions）

`.github/workflows/android-apk.yml` がデバッグ版APKを作る（2026-12-25 から）。main への push、関係するファイルを変えた PR、Actions 画面の「Run workflow」で動く。ストア配布用の署名付きAABではない。

1. GitHub の Actions →「Android debug APK」→ 成功した実行を開く
2. 下の Artifacts の `caking-debug-apk-<番号>` をダウンロードして展開し、`caking-debug-<番号>-<commit>.apk` をスマホへ送る
3. スマホで開き、「提供元不明のアプリ」のインストールを許可して入れる

`versionCode` は実行番号なので、新しいAPKほど番号が大きい。

**署名鍵について**：Secret `ANDROID_DEBUG_KEYSTORE_BASE64` が無いと、実行ごとに違う使い捨て鍵で署名される。その場合、新しいAPKを入れるには古いアプリのアンインストールが要り、**端末内のセーブが消える**。試遊者に更新を配るなら、デバッグ用の鍵を1つ作って Secret に入れる（本番の署名鍵とは別物。ストア提出には使わない）。

```sh
keytool -genkeypair -v -keystore debug.keystore -storepass android -alias androiddebugkey \
  -keypass android -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
base64 -w0 debug.keystore   # 出力をリポジトリの Settings → Secrets and variables → Actions に登録
```

鍵ファイルはコミットしない。共有鍵を使うのは main への push と手動実行だけで、PR の実行では使い捨て鍵になる（PR のコードに鍵を渡さないため）。試遊者に配るのは main か手動実行の APK にする。

## 実機で残る確認

- 営業開始→注文→製造→日報→次の日→エンディングを通す。
- 電話・ロック・アプリ切替で一時停止し、再開まで時間が減らない。製造中断でも材料・報酬は一度だけ。
- 完全終了と再起動、機内モード、音声の復帰、ノッチ/ホームインジケータ、Android戻る操作を確認する。
- 実課金は未接続。有料パーツは試着のみ。購入検証・復元・返金反映ができるまで課金ボタンを有効化しない。

## 今回の検証範囲

Linuxで両プロジェクトの生成、Webビルド、`cap sync`まで実行。XcodeとAndroid SDKはこの環境にない。Javaは17のため、ネイティブコンパイル成功・APK/AAB/IPA生成・実機60fpsは主張しない。

一次資料: [Capacitor導入](https://capacitorjs.com/docs/getting-started)、[開発環境](https://capacitorjs.com/docs/getting-started/environment-setup)。生成コードと固定したバージョンを優先して確認する。

## 残作業の実行手順

担当範囲・端末接続・実機17項目・課金/審査の順序は [release-runbook.md](release-runbook.md)、記録は [device-test-record.md](device-test-record.md) を使用してください。
