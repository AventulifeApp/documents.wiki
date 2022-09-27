1.作業ディレクトリにて、githubからAventulifeApp/nexpot-mobile-appをcloneしてくる

2.「`flutter doctor -v`」にてすべての項目でチャックが入っているか確認

※足りないものなどはインストールをしてください

<img width="300" alt="スクリーンショット 2022-09-26 9 43 25" src="https://user-images.githubusercontent.com/78087395/192201842-b6cee2dd-d609-4962-bfde-dcd5d7d88e44.png">    

<br>3.「`flutter pub get`」にてパッケージをインストール

### ■Android(特に設定なく立ち上がる)
4.Androidのエミュレータを立ち上げる(AndroidStudio、ターミナルなどを使用して)

5.下記コマンドにて、ビルドをし、各環境のアプリが立ち上がるかを確認  
・`flutter run --dart-define=FLAVOR=dev`  
・`flutter run --dart-define=FLAVOR=prod`

### ■iOS
6.Xcodeを開き、下記iosディレクトリを開く  
aventulifeapp/nexpot-mobile-app/ios

※下記7〜13の手順に関して
https://zenn.dev/riscait/articles/separating-environments-in-flutter#firebase%E5%AF%BE%E5%BF%9C-(ios)
を参照しています

7.「Runner」を選択 > 一番下の「+」からAdd File to "Runner"...選択

<img width="392" alt="スクリーンショット 2022-09-26 10 31 34" src="https://user-images.githubusercontent.com/78087395/192202179-efaf3954-fc11-408d-aad8-fb1a13157e37.png">

<br>8.「aventulifeapp/nexpot-mobile-app/ios/dev/GoogleService-info.plist」を選択し、赤枠の項目にチェックをし、addをする  


<img width="500" height="450" alt="スクリーンショット 2022-09-26 10 36 11" src="https://user-images.githubusercontent.com/78087395/192202290-434632a6-9734-4cca-8b1f-db80692747fe.png">  

<br>9.「Runner」 > 「TargetsのRunner」 > 「Build Phases」 > 表示されている項目内の「+」を押す > 「New run script」を選択

10.追加した「Run Script」の名前を「Select GoogleService-Info.plist」に変更

11.下記スクリプトを記載  
「`\cp -f ${SRCROOT}/${FLAVOR}/GoogleService-Info.plist ${SRCROOT}/GoogleService-Info.plist`」

12.「Output Files」に 「`$(SRCROOT)/GoogleService-Info.plist`」を記載

<img width="851" alt="スクリーンショット 2022-09-26 15 04 26" src="https://user-images.githubusercontent.com/78087395/192204530-f4f3e88c-f408-4d5a-a76d-6932586a3d2c.png">



<br>13.既存Scriptである「Copy Bundle Resources」より上に「Select GoogleService-Info.plist」を移動※1

※1 下記エラーが表示される場合がある

・エラー1  
添付※2のとおりに順番を変更したところ解消<br>ーーーーー
Error (Xcode): Cycle inside Runner; building could produce unreliable results. This usually can be resolved by moving the shell script phase 'Select GoogleService-Info.plist' so that it runs before the build phase that depends on its
outputs.
<br>
Cycle details:
<br>
→ Target 'Runner': CodeSign /Users/XXXX/developer/aventulifeapp/nexpot-mobile-app/build/ios/Debug-iphonesimulator/Runner.app
<br>
○ That command depends on command in Target 'Runner': script phase "[CP] Embed Pods Frameworks"
<br>
○ Target 'Runner' has copy command from '/Users/XXXX/developer/aventulifeapp/nexpot-mobile-app/ios/Flutter/AppFrameworkInfo.plist' to
'/Users/XXXX/developer/aventulifeapp/nexpot-mobile-app/build/ios/Debug-iphonesimulator/Runner.app/AppFrameworkInfo.plist'
<br>
○ That command depends on command in Target 'Runner': script phase "Select GoogleService-Info.plist"<br>ーーーー

※2

<img width="400" height="400" alt="スクリーンショット 2022-09-26 10 48 00" src="https://user-images.githubusercontent.com/78087395/192203125-d894302e-a8de-46f7-a517-b471fc837158.png">

<br>
<br>
・エラー2<br>
`Error (Xcode): Multiple commands produce '/Users/shogo/Documents/developer/aventulifeapp/nexpot-mobile-app/build/ios/Debug-iphonesimulator/Runner.app/GoogleService-info.plist'`

<br>対応法：<br>
https://zenn.dev/razokulover/articles/93ac8c9d7b4146

<br>14.「Runner」 > 「TargetsのRunner」 > 「Build Settings」を選択し、表示されるタブを
「All」と「Combined」にする

15.「Assets Catalog Compiler - Options」のSettingn内の「Primary App Icon Set Name」の値を「`AppIcon-$(FLAVOR)`」に変更
<br>
<img width="500" alt="スクリーンショット 2022-09-26 11 03 25" src="https://user-images.githubusercontent.com/78087395/192205130-5595e518-4c25-45a2-9cf5-442a11e05e88.png">

<br>
16.iOSのエミュレータを立ち上げる(AndroidStudio、ターミナルなどを使用して)  
<br>
<br>
17.下記コマンドにて、ビルドをし、各環境のアプリが立ち上がるかを確認<br>
・flutter run --dart-define=FLAVOR=dev
<br>
・flutter run --dart-define=FLAVOR=prod
