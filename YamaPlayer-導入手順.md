## 動作環境
- Unity: 2022.3.22f1
- VRChat SDK: >= 3.6.0
- LTCGI: 1.6.1 (オプション)
- AudioLink: 1.4.0 (オプション)
- YamachanWebUnit: 1.0.1 (オプション)
> [!NOTE]
> ダイナミックプレイリスト機能を使用するには、YamachanWebUnitの導入が必要です。

## 設置方法
ワールドにYamaPlayerとYamaPlayerのコントローラーを設置する。

### メニューから追加する  
<img src="https://github.com/user-attachments/assets/0f738bd1-6756-43c5-bb51-cb473217683b" width="350"></br>
1. Hierarchyの空白の部分を右クリック
2. YamaPlayerにカーソルを合わせる
3. シーンに追加したいコントローラーを選択する

### フォルダからprefabを追加する
1. Package - YamaPlayer フォルダを開く
2. フォルダ配下の.prefabを好きなところに設置する
> [!IMPORTANT]
> YamaPlayer v1.4.2以前のバージョンのフォルダのパスはAssets/Yamadev/YamaStreamになります。

### 各コントローラーの機能
<img src="https://github.com/user-attachments/assets/531b8d60-9fdf-46e0-8f0a-6fd417432a79" width="600"></br>
- Main  
YamaPlayerの本体、スクリーン、UIが含まれる。
- SubScreen  
スクリーンとUIが含まれる、ピックアップ可能。

<img src="https://github.com/user-attachments/assets/5d1cbafa-069e-4527-9f50-bf12e0f5ae6b" width="600"></br>
- Controller Bar  
シークバーと再生ボタンなどがある。

<img src="https://github.com/user-attachments/assets/d150dde1-a522-4a0e-b0ed-f54ca1768914" width="600"></br>
- Playlist Panel  
プレイリスト一覧、壁などに貼り付けられる。
> [!NOTE]
> 追加コントローラーの設置は、プレイヤー本体と連結する必要があります。

## 基本設定
### UI
- メインカラー  
主要な色
- セカンドカラー  
シークバーの背景の部分などに使われる
- フォント  
Noneの時は標準フォントが使われる、標準フォント以外のフォントを使いたいときはこちらの値を変える。
- プレイリストオープン  
ゲーム起動後(ワールドにjoinした直後)にプレイリストを表示する。
- 待ち受け画像  
動画が再生されてないときに表示される画像。
- ピックアップ中UIオフ  
QVPenなどピックアップオブジェクト持ってるときに、UIが非表示(操作不可)になる。

### デフォルト設定
- プレイヤー  
Unity Video PlayerとAVPro Video Playerが選択可能。Unity Video Playerは基本の再生しかできないが、AVPro Video Playerは配信、ストリーミングも再生できる。
> [!WARNING]
> 2024.7にYouTubeの仕様変更によるUnity Video Playerで動画再生不可になる不具合が発生しました、配信(Live)以外普通の動画再生もAVProを使うこと推奨です。
- 自動再生
    + プレイヤー  
    上記プレイヤーと同様
    + タイトル  
    動画のタイトル
    + Url  
    必須、動画のUrlを指定する、動画タイトル未指定の場合はこちらが大きく表示される。
    + 遅延  
    自動再生の遅延を指定する。時間までにほかの動画が手動で再生されたら自動再生されない。
> [!NOTE]
> VRChatは5秒に一回しか動画を再生できません、複数動画プレイヤーを設置、自動再生を複数指定した場合はこちらの値を変えることがおすすめです。

### プレイリスト

### 権限

## 高度な設定

## よくあるエラー
