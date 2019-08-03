[EclairConversationEditor](https://github.com/wararyo/EclairConversationEditor)のREADME.mdも参考にしてください

## インストール

* [Releases](https://github.com/wararyo/EclairConversationEditor/releases)から最新版をダウンロードします
* Windowsの場合は.exeファイルを適当なフォルダに配置、macOSの場合は.appファイルをアプリケーションフォルダに配置します

## 初期設定
一番の難所です

初回起動時には設定画面が現れます

![初期設定](images/conversation-preference.png)

Eclairプロジェクト内の `ConversationProject` ディレクトリへのパスを入力します  
**パスの最後はWindows: `\` Mac: `/` で終わるようにしてください**

記入例

Windowsの場合 `C:\Users\hoge\Documents\GithubDesktop\Eclair3\ConversationProject\`  
Macの場合 `/Users/hoge/GithubDesktop/Eclair3/ConversationProject/`

左ペインにファイル一覧が現れたら成功です

## 編集

なんか適当に編集してください

### メタデータの項目

* **概要** eclairconversationファイルの大まかな説明(ゲームには反映されません)
* **キャラクター** 右の入力欄には右に出るキャラクターを、左の入力欄には左に出るキャラクターを入力します
* **会話送りタイプ**
    * **Automatic** 会話の時間設定にしたがって自動で会話が進みます
    * **Manual** ユーザーがAボタンで会話を進めます
    * **Driven by Events** シネマティックシーケンスと同期して会話を進めたい場合に使用します

## UE4へのインポート

1. 左ペインで右クリックすると `Reveal in Finder` の項目が現れるのでクリックしてFinderを開きます
2. UE4も開きます
3. `.eclairconversation` ファイルをUE4のフォルダビューにD&Dします
4. インポートされます

![D&D](images/conversation-import.gif)

インポートする先は、ステージに依存した会話の場合は `Level` フォルダ内の該当するフォルダに入れます
アーカイブは `Contents/Base/EclairConversation/Archive/` に入れてください

UE4にインポートした後に再びConversationEditorで編集した場合は
UE4のフォルダビューから該当する会話を選んで「再インポート」を押します

## インポートした会話の使用方法

### ConversationTriggerを使う方法
ステージ上の場所を通過したときに会話を起こしたいときはConversationTriggerを配置します  
なんか適当にやっちゃってください

### ArchiveActorを使う方法
ステージ上に配置された `ArchiveActor` をConversationと紐づけることができます  
なんか適当にやっちゃってください

### シーケンスのイベントで制御する方法
ConversationのTypeを `Driven by Events`にすることで、シーケンスのイベントを使って会話を進めることができます

1. レベルシーケンスを作り `ConversationPlayer`アクターを配置します
2. シーケンスエディターにて、追加したConversationPlayerをトラックに追加します
3. イベントトラックも追加します(「会話」などと分かりやすいトラック名をつけておくとよいでしょう)
4. 追加したイベントトラックを右クリックしプロパティ>Event ReceiversにConversationPlayerを追加します
5. `Next` という名前のイベントを適宜配置していきます

ConversationPlayerのAuto Playをオフにした場合は、 `Play` イベントを先頭に配置する必要があります。

分からなかったらValley_Sequenceを見るとよろし