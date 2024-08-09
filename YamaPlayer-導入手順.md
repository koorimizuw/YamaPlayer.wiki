すでに導入済み、Unityでの設置方法を知りたい方は[YamaPlayer 設置方法](https://github.com/koorimizuw/YamaPlayer/wiki/YamaPlayer-%E8%A8%AD%E7%BD%AE%E6%96%B9%E6%B3%95)を見てください

## 導入手順
### VCCを使用する
- Yamadev vpms packagesサイトからVCCに追加
1. [Yamadev vpm packages](https://vpm.kwxxw.net)サイトを開く
2. 「ADD TO VCC」ボタンを押す
3. Yamadev vpm reposが自動的にVCCに追加される

- 手動でYamadev vpm repsリンクをVCCに追加  
<img src="https://github.com/user-attachments/assets/ebf73565-d6e3-4e9b-bb39-a4582c51a66d" width="600"></br>

1. VCCから「Setting - Packages」を開く
2. 右側の「Add Repository」ボタンを押す
3. ```https://vpm.kwxxw.net/index.json```を追加する

- VPM CLIでYamadev vpm reposを追加
  ```
  vpm add repo https://vpm.kwxxw.net/index.json
  ```
  [VPM CLI](https://vcc.docs.vrchat.com/vpm/cli/)の説明はこちらです。

> [!NOTE]
> アップデートの確認とバージョンの更新はVCCからできますので、VCCから導入することを強くお勧めします。

### UnityPackageを使用する  
こちらのサイトからYamaPlayerの.unitypackageファイルを入手できる
- [Github releases](https://github.com/koorimizuw/YamaPlayer/releases)
- [booth](https://yamadev.booth.pm/items/4768863)