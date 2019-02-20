# エクレアの導入方法

## ざっくり

1. UnrealEngine 4.19.2をインストール
2. Wwise 2018.1.4.6807をインストール
3. GitHub Desktopをインストール
4. Eclair3リポジトリをクローン
5. Windows 8.1 SDKをインストール
6. UE4から開く

## Unreal Engine 4.19.2をインストール
[UE4のページ](https://www.unrealengine.com/ja/what-is-unreal-engine-4)にアクセスし右上のダウンロードをクリック、  
アカウントを作りEpic Games Launcherをダウンロード、そして起動  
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
クローンとは、ざっくり言うとダウンロードのことです
GitHub Desktopで自分のGitHubアカウントでログインしたら`BeatItOtaku/Eclair3`が出てくると思うのでそれクリックして画面の指示に従って下さい

## Windows 8.1 SDKをインストール

Visual Studio Installer(既にインストールされてる)を立ち上げる  
「変更」->「個別のコンポーネント」を開く  
以下にチェックを入れる

* [x] Windows 8.1 SDK
* [x] Windows ユニバーサル CRT
* [x] Windows Universal CRT SDK

「変更」を押す

# Eclair could not be compiledって言われて開けないときは
1. Gitで変更中のファイルを事前にすべてコミットor破棄
2. Wwise LauncherのUNREAL ENGINEタブを開く
2. Eclairの下にあるModify Wwise... を押す[画像1]  
必要な場合は"Use Wwise install"を使ってSDK filesを正しいディレクトリに直す[画像2]
3. Modifyを押してしばらく待つ
4. UE4を起動したら今度は成功するのでGitで変更ファイルをすべて破棄

![画像1](images/fail-to-compile1.jpg)
![画像2](images/fail-to-compile2.jpg)

# それでもダメなときは

ないとは思うけど…上記を全部やっても開けないときの対処法

1. Eclair.uprojectを右クリックして、"Generate Visual Studio Project"
2. Eclair.slnというファイルが出来るので、ダブルクリック
3. 再生ボタンを押すと、ビルドが失敗し何らかのエラーメッセージが出るので中身をわらびに教える

# Tips

### コンソールコマンドを実行する
ウィンドウ>デベロッパー>アウトプットログからログ画面を開く  
「コンソールコマンドを入力する」と表示されているところにコンソールコマンドを打ち込んでEnter
### カメラをプレイヤーから分離する
コンソールコマンド`ToggleDebugCamera`を実行