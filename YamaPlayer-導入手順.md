すでにUnityに導入済みで、Unity上での設置方法を知りたい方は[YamaPlayer 設置方法](https://github.com/koorimizuw/YamaPlayer/wiki/YamaPlayer-%E8%A8%AD%E7%BD%AE%E6%96%B9%E6%B3%95)を参照してください

## 導入手順
### VCCを経由して導入する場合
- ブラウザからVCCに追加する方法
1. [Yamadev vpm packages](https://vpm.kwxxw.net)サイトを開く
2. 「ADD TO VCC」ボタンを押す
3. Yamadev packagesが自動的にVCCに追加される

- VCCの設定から追加する方法  
<img src="https://github.com/user-attachments/assets/ebf73565-d6e3-4e9b-bb39-a4582c51a66d" width="600"></br>

1. VCCから「Setting - Packages」を開く
2. 右側の「Add Repository」ボタンを押す
3. ```https://vpm.kwxxw.net/index.json```を追加する

- VPM CLIで追加する方法
  ```
  vpm add repo https://vpm.kwxxw.net/index.json
  ```
  [VPM CLI](https://vcc.docs.vrchat.com/vpm/cli/)の説明はこちらです。

> [!NOTE]
> アップデートの確認とバージョンの更新はVCCにてできますので、VCCから導入することを強くお勧めします

### UnityPackageを使用する場合（非推奨）  
こちらのサイトからYamaPlayerの.unitypackageファイルを入手できる
- [Github releases](https://github.com/koorimizuw/YamaPlayer/releases)
- [booth](https://yamadev.booth.pm/items/4768863)