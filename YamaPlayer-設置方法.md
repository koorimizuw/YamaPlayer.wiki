YamaPlayerのUnity上での設置方法を説明します  
まだYamaPlayerを未導入の方は[YamaPlayer 導入手順](https://github.com/koorimizuw/YamaPlayer/wiki/YamaPlayer-%E5%B0%8E%E5%85%A5%E6%89%8B%E9%A0%86)を参照してください

## 目次
- [動作環境](#動作環境)
- [設置方法](#設置方法)
    - [メニューから追加する](#メニューから追加する)
    - [フォルダからprefabを追加する](#フォルダからprefabを追加する)
    - [各コントローラーの機能](#各コントローラーの機能)
- [基本設定](#基本設定)
    - [UI](#UI)
    - [デフォルト設定](#デフォルト設定)
    - [プレイリスト](#プレイリスト)
    - [権限](#権限)
- [高度な設定](#高度な設定)
    - [Audio Linkと連結する](#Audio-Linkと連結する)
    - [LTCGIと連結する](#LTCGIと連結する)
    - [ダイナミックプレイリスト機能を使う](#ダイナミックプレイリスト機能を使う)
    - [追加のサブスクリーンを設置する](#追加のサブスクリーンを設置する)
    - [追加のAudioSourceを設置する](#追加のAudioSourceを設置する)
- [バージョン管理](#バージョン管理)
- [よくあるご質問](#よくあるご質問)

## 動作環境
- Unity: 2022.3.22f1
- VRChat SDK: 3.6.0 以上
- LTCGI: 1.6.1 (オプション)
- AudioLink: 1.4.0 (オプション)
- YamachanWebUnit: 1.1.0 (オプション)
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
1. Package/YamaPlayerフォルダを開く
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

- ミュート  
デフォルトミュートになる

- 音量  
デフォルトの音量を設定する

- ミラー反転  
ミラーで見た動画の画面が左右反転になる(ミラー越しでも映像の文字が読める)

- 輝度  
画面の明るさを設定する
> [!NOTE]
> 「輝度」オプションはYamaPlayer付属のシェーダーを使用するときのみ有効です。

- ループ再生  
デフォルトループ再生になる。
> [!NOTE]
> プレイリストのループ再生は「プレイリスト - 再生間隔」で指定してください。

- 低遅延モード  
配信が低遅延で再生される
- Audio Link  
[Audio Linkと連結する](#Audio-Linkと連結する)を参考

- LTCGI  
[LTCGIと連結する](#LTCGIと連結する)を参考

### プレイリスト
「YamaPlayer - プレイリスト - プレイリストを編集する」ボタンからプレイリストエディタを開く。
- 手動で新規プレイリストを作成する  
<img src="https://github.com/user-attachments/assets/7a3a95d6-3471-44cf-b5d4-5e3a7046edfc" width="400"></br>
    1. 左側の「+」ボタンで新規プレイリストを追加する
    2. 「編集」ボタンを押し、プレイリストの名前を編集する
    3. 右側の「+」ボタンで新規トラック(曲)を追加する

- ほかの動画プレイヤーからプレイリストをインポートする  
    1. ほかの動画プレイヤーのプレイリストオブジェクトをプレイリストエディタの左側にドラッグする
    2. 「編集」ボタンを押し、プレイリストの名前を編集する

    以下の動画プレイヤーからインポート可能
    + IwaSync3
    + KineL Video Player
    + Vizvid

- YouTubeプレイリストからインポートする  
<img src="https://github.com/user-attachments/assets/45e2e1cc-b2dc-48ff-956d-fcfd8f7c6920" width="600"></br>
    1. 左側の「+」ボタンで新規プレイリストを追加する
    2. 「編集」ボタンを押し、プレイリストの名前を編集する
    3. 右側の一番下の入力欄にYouTubeプレイリストのUrlかIDを入れる
    4. 再生に使いたいプレイヤーエンジンを指定する
    5. 「プレイリストを読み込む」ボタンを押す
> [!IMPORTANT]
> プライベートとして設定されたプレイリストはインポートできません。プレイリストの公開状態は「公開」か「限定公開」であることを事前に確認してください。


### 権限
動画プレイヤーの権限を指定できる

- Owner: フル権限を持つ、この権限は変更することができない
- Admin: 動画プレイヤーの操作権限に加え、ユーザーの権限を編集することができる
- Editor: 動画の再生・停止など動画プレイヤーの操作はできる
- Viewer: 動画の視聴のみ可能

オーナーリストに入ってるユーザー名の人が動画プレイヤーのオーナー権限をもつ、ゲーム内でAdminを他人の権限を「Viewer」「Editor」「Admin」に変更することができる。オーナー未指定の場合は、インスタンスオーナー(インスタンスを立てた人)がオーナーになる。
> [!IMPORTANT]
> GroupとGroup+インスタンスはインスタンスオーナーが存在しないので、必ずオーナーを指定してください。

## 高度な設定
### Audio Linkと連結する
Audio Linkと連結したい場合は必ず事前にAudio Linkを導入してください。
- 自動設定を使う
    1. 「YamaPlayer - 設定 - 外部設定 - Audio Link」のチェックを入れる
    2. AudioLinkを設定するボタンを押す
    3. 複数動画プレイヤーでAudioLinkを使いたい場合はデフォルトで使いたくない動画プレイヤーのチェックを一旦外す
- 手動で設定する  
[Audio Link Wiki](https://github.com/llealloo/audiolink/wiki/setup)を参考する

### LTCGIと連結する
LTCGIと連結したい場合は必ず事前にLTCGIを導入してください。
- 自動設定を使う
    1. 「YamaPlayer - 設定 - 外部設定 - LTCGI」のチェックを入れる
    2. 関連のサブスクリーンも適用するかを選択する
    3. 反射させたいオブジェクトのマテリアルをLTCGI対応のものにする
> [!NOTE]
> 自動設定はCustomRenderTextrueの設定とスクリーンにLTCGIコンポーネントを付けることまでできますが、床のマテリアルはLTCGI対応のものじゃないとうまく反射しないです、ご注意ください。
- 手動で設定する  
[LTCGI Documentation](https://ltcgi.dev/Getting%20Started/Setup/Controller)を参考する

### ダイナミックプレイリスト機能を使う
v1.4.7以前のバージョンは、[YamachanWebUnit](https://github.com/koorimizuw/YamachanWebUnit)の導入は必須でしたが、v1.4.7からオプションになりました。YamachanWebUnitをプロジェクトに追加すると、ダイナミックプレイリスト機能は自動的に有効になります。VCCか[Github](https://github.com/koorimizuw/YamachanWebUnit/releases)から導入してください。
> [!WARNING]
> iOS版のAVProプレイヤーはrtspプロトコル対応してないため、iOS版ではダイナミックプレイリスト機能が使えません

### 追加のサブスクリーンを設置する
- サブスクリーンprefabを使う  
1. [こちらの手順](#メニューから追加する)でシーンにサブスクリーンのprefabを追加する
2. インスペクタから同期先の動画プレイヤーを選択する

- 手動で設置する  
<img src="https://github.com/user-attachments/assets/d447894a-43a6-4773-98ab-a1037cb2a9b5" width="400"></br>
1. 「YamaPlayer本体 - 設定」ページを開く
2. 一番下のスクリーンのリストの「+」ボタンを押す
3. 設置したいオブジェクトを選択する

追加できるオブジェクト:
- Renderer
- RawImage
- Material

### 追加のAudioSourceを設置する  
<img src="https://github.com/user-attachments/assets/0207aadd-bfb0-4ed8-8063-24aaecb6bead" width="400"></br>
1. YamaPlayer本体配下のAudioSourceをコピーする  
<img src="https://github.com/user-attachments/assets/cc1e9d90-7a39-420f-80c7-58cf8d0a763f" width="400"></br>
2. コピーされたオーディオソースに「YamaPlayerAudioSource」コンポーネントを付ける  
<img src="https://github.com/user-attachments/assets/2df0b4b4-c21b-4bff-8ce3-4db3bede0959" width="400"></br>
3. 「Controller」から同期先の動画プレイヤーを選択する

## バージョン管理
<img src="https://github.com/user-attachments/assets/3a21430f-a11f-44ed-9aa9-84fc6fd7de82" width="400"></br>  
バージョンとアップデートの確認はVCCと「YamaPlayer - バージョン」からできる。
- 自動更新  
Unity起動時に自動的に最新版に更新される

## よくあるご質問
- バージョン更新したら動画プレイヤーが壊れた

YamaPlayerのprefabがunpackされているかご確認ください、prefabをunpackすると、新しいバージョンのファイルが入った時に、新しい設定が自動的に反映されません。必要な時以外はunpackしないことがおすすめです。


