# エクレアの導入方法

## ざっくり

1. UnrealEngine 4.19.2をインストール
2. Wwise 2018.1.4.6807をインストール
3. GitHub Desktopをインストール
4. Eclair3リポジトリをクローン
5. UE4から開く

## Unreal Engine 4.19.2をインストール
[UE4のページ](https://www.unrealengine.com/ja/what-is-unreal-engine-4)にアクセスし右上のダウンロードをクリック、アカウントを作りEpic Games Launcherをダウンロード、そして起動
Unreal Engine → ライブラリから4.19.2を選択してインストールを押す(4GBくらい食うのでPCの容量は確保しよう！)

## Wwise 2018.1.4.6807をインストール
これは何かというと、サウンド周りを強くするソフトです。エクレアのプロジェクトを開くためには必須です　ごめんね
[ここ](https://www.audiokinetic.com/download/)からWwise Launcherをダウンロードしてインストール
Wwise Launcherを起動するとログイン画面が出てくるのでログイン（IDとパスワードはLINEのノートに書いてあります）
WWISEタブのINSTALL NEW VERSIONへ移動
LatestではなくAllを選択、2018.1.4.6807を選択
インストール画面が現れる

左ペインはSDK(C++)のみを選択、右ペインはmacOSとWindows→Visual Studio 2015とVisual Studio 2017を選択
次の画面に進むと追加プラグインが選べるが、**全て切る**
各種インストールディレクトリは変更しないようにお願いします

## GitHub Desktopをインストールする
これは何かというと、タイムマシーンです
[ここ](https://desktop.github.com/)からダウンロード、インストールしてください　あんまり迷わないはず

## GitHub Desktopを使ってEclair3リポジトリをクローン


# Tips

### コンソールコマンドを実行する
ウィンドウ>デベロッパー>アウトプットログからログ画面を開く
「コンソールコマンドを入力する」と表示されているところにコンソールコマンドを打ち込んでEnter
### カメラをプレイヤーから分離する
コンソールコマンド`ToggleDebugCamera`を実行