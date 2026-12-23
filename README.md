# 啪！抽屁股模擬器

[直接遊玩](https://waynely-chen.github.io/smack-simulator/)

Wayne 和 Anthony Tsai 登上迷你擂台。點一下畫面，Wayne 會揮動皮帶，Anthony Tsai 會彈跳回應。角色採用原創卡通造型，情節為虛構的喜劇演出。

## 操作方式

- 手機或電腦點選擂台或「抽一下！」。連點會依序播放動作。
- 電腦也可在遊戲畫面按空白鍵。
- 「音效」可切換聲音，「歸零」會清空次數和待播放動作。

## 技術與執行環境

角色與擂台以 Blender 建模，Godot 4 負責 3D 動畫，網頁使用 Web Audio API 合成音效。建議使用支援 WebGL 2 和 WebAssembly 的瀏覽器。首次開啟需下載遊戲引擎，請等待載入完成。

此儲存庫包含 GitHub Pages 使用的網頁發布檔。首頁為 index.html，遊戲資源為 index.pck，執行引擎為 index.wasm 及相關 JavaScript 檔案。

## 授權

歡迎透過官方連結遊玩。原創內容保留所有權利，未經書面同意不得重製、改作、轉載或另行部署。詳見 [授權條款](LICENSE)。

[Godot 引擎授權](GODOT-LICENSE.txt) · [第三方元件聲明](GODOT-COPYRIGHT.txt)
