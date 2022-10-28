## 概要

本資料では、Flutterで作成したアプリケーションをGoogleおよびAppleに提出するまでの

手順を簡易的に簡潔に纏めることとする。

また、開発環境用のでファイル生成も纏めることとする

## 前提

Flavor対応を[Dart-defineでの切り分け手順](https://zenn.dev/riscait/articles/separating-environments-in-flutter)を用いて作成しているアプリであること

## 手順

### 📱 Android

[Flutter公式ドキュメント](https://docs.flutter.dev/deployment/android)に手順が書かれています。以下、まとめた内容。

1. Google Play Developerに登録
    - **[Play Console の使用方法](https://support.google.com/googleplay/android-developer/answer/6112435?hl=ja)**

2. GooglePlayコンソールにアプリを登録
    - **[アプリを作成して設定する](https://support.google.com/googleplay/android-developer/answer/9859152?hl=ja)**

3. GooglePlayコンソールより、以下の情報を入力する
    - アプリのコンテンツ
    - メインのストアの掲載情報
    - その等に必要な情報

4. 【アプリ側】リリース用のkeystoreを作成する。コマンドライン作成を推奨
    - [**Create an upload keystore**](https://docs.flutter.dev/deployment/android#create-an-upload-keystore)

    ```bash
    keytool -genkey -v -keystore ~/upload-keystore.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload
    ```

5. 【アプリ側】リリースビルド時に設定するようにandroid/app/build.gradleの設定をする
    - **[Reference the keystore from the app](https://docs.flutter.dev/deployment/android#reference-the-keystore-from-the-app)**

6. 【アプリ側】リリースビルドをする。app bundleで実施することを推奨
    - [**Building the app for release**](https://docs.flutter.dev/deployment/android#building-the-app-for-release)

    ```bash
    fvm flutter build appbundle --dart-define=FLAVOR=prod --release
    ```

7. 生成されたappbundleをGooglePlayコンソールにアップロードしてリリースノート等を整えた後に申請する。レビューが完了するとリリースする。

8. アプリ公開操作は申請後に自動公開か手動公開か設定できます。

#### 補足

商用環境用のファイルのテストはDeploygateで行う。

#### 開発用ファイルの生成に関して

下記コマンドを打ち、ファイル作成。Deploygateに上げ、関係者にバージョンアップデートを告知する

```bash
fvm flutter build appbundle --dart-define=FLAVOR=dev --release
```

### 📱 iOS

[Flutter公式ドキュメント](https://docs.flutter.dev/deployment/ios)に手順が書かれています。以下、まとめた内容です。

1. Apple Developer  Programに登録してDeveloperアカウント作成する
    - **[Apple Developer Appでアカウントの登録と管理を行う](https://developer.apple.com/jp/support/app-account/)**

2. App Store Connectにアプリを登録する
    - **[App Store Connect - サポート](https://developer.apple.com/jp/support/app-store-connect/)**

3. 証明書周りを整える、以下の記事がとても参考になる。
    - **[[iPhone] iOSアプリを登録、申請して公開するまで](https://i-app-tec.com/ios/app-release.html)**

4. アプリをアーカイブしてAppStore Connectへアップロードする
    - **[Create a build archive with Xcode](https://docs.flutter.dev/deployment/ios#create-a-build-archive-with-xcode)**

    ```bash
    fvm flutter build ipa --dart-define=FLAVOR=prod --release --export-options-plist="ios/ExportOptions.plist"
    ```

5. AppStore Connectより、以下の情報を入力する
    - iOS App 1.0.0
    - App情報
    - 価格および配信状況
    - Appのプライバシー

6. AppStore Connectへのアップロードが完了したらメールが届くので、iOS App 1.0.0内でアプリバイナリを追加して審査へ申請する。レビューが完了するとリリースされます。

7. アプリ公開操作はiOS App 1.0.0内の「バージョンのリリース」で自動公開か手動公開か設定できます。


#### 補足

初回の「ExportOptions.plist」作成に関しては[Qiitaの記事](https://qiita.com/uhooi/items/a17a5d0e5dd5a76191ac)を参照して作成すること

AppStore ConnectへのアップロードはTransporterを利用する

#### 開発用ファイルの生成に関して

証明書の整え作業まで完了すれば、「ExportOptionsDev.plist」作成作業を行う。

その際に`配布の種類`に関して、「App Store Connect」ではなく、「Development」を選択し、ファイルを作成

その後、下記コマンドを打ち、ファイル作成。Deploygateに上げ、関係者にバージョンアップデートを告知する

```bash
fvm flutter build ipa --dart-define=FLAVOR=dev --release --export-options-plist="ios/ExportOptionsDev.plist"
```
