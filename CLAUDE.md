# 腎臟科旺年會抽獎（nephro-lottery）

腎臟科旺年會用的抽獎網頁。整個 App 只有一個檔案 `index.html`，HTML、CSS、JS 都在裡面，沒有建置步驟，也沒有外部相依套件（只從 Google Fonts 載入字型，連不到網路時會自動改用系統字型）。

- GitHub repo：https://github.com/verybiggest80/nephro-lottery （公開）
- 線上網址（GitHub Pages，main 分支根目錄）：https://verybiggest80.github.io/nephro-lottery/
- 使用者：Jeffrey。請用繁體中文溝通，介面文字也一律用繁體中文。

## 上線流程
1. 修改 `index.html`。
2. 自我檢查（見下方「測試」）。
3. `git add -A && git commit -m "<簡短說明>" && git push origin main`
4. 等 1–2 分鐘讓 Pages 部署完成，再打開線上網址確認。

## 隱私規則（重要）
- repo 是公開的。**絕對不可以把真實名單 commit 進來**：包括員工姓名、員編，以及匯出的 CSV、Excel 檔。
- 程式內建的 `TEST` 常數是 120 人的虛構測試名單（其中有兩位同名的「陳怡君」，用來測試同名情況），只能放虛構資料。
- 真實名單是在當天從「名單設定」頁貼上的，只存在那台電腦瀏覽器的 localStorage 裡。

## 程式結構（全部在 index.html 裡）
- `<style>`：顏色 token 寫在 `:root`，有亮色、暗色兩套。抽獎舞台（`.stage`）固定用深色漆紅配金色。
- 分頁：報到 / 抽獎 / 中獎紀錄 / 名單設定，對應 `section#tab-*`，由 `setTab()` 切換。
- 狀態 `S` 存在 localStorage，key 是 `nephro-lottery-v1`，結構為 `{people, isTest, checked, absent, rounds, ui}`。
  - `ui` 包含 `count`、`roles`、`noRepeat`、`sound`、`vol`、`dur`、`anim`。
  - **改資料結構時，必須讓舊資料還能讀取**：保留原本的 key，或寫轉換程式。
- 亂數：`rnd()` 和 `shuffle()` 使用 `crypto.getRandomValues`，並做拒絕取樣避免偏差。
- 抽獎池 `pool()` 的條件：已報到、沒被標記不在場、（開啟「已中獎者不再抽」時）尚未中獎、符合所選職類。
- 抽獎流程：`go()`（開始／停止／回首頁）、`next()`（抽下一位）→ `startDraw()` → `showRound()`。
  - `plan()` 會建立 `ctl = {stopT, D, gap}`。`stopT` 是開始減速的時間點，手動模式下為 `null`，按「停止！」才會設定。
  - `MODES`：3 秒、6 秒、手動控制。
  - 動畫有兩種：`animMode()` 預設是腎元彩球 `nephron()`，另一種是名字滾動 `roll()`。
  - 「不在場，重抽」的 `redraw()` 一律使用名字滾動。
- 腎元動畫 `nephron()`：用 canvas 畫，座標系是 1000×580。
  - `NEPH` 定義腎絲球、入球／出球小動脈、腎小管的路徑。
  - 誘餌球在腎小管中途會「再吸收」後淡出。中獎球花 `NEPH_TW` 毫秒走完全程，從集尿管排出後變成金球，飛到右上角排好，接著才揭曉名字。
- 聲音與音樂：WebAudio 內建鼓聲和號角，另有三個可自訂的音樂檔欄位：`bgm` 等待時、`roll` 抽獎中、`win` 揭曉時。自訂音樂存在 IndexedDB 的 `nephro-lottery-audio`。
- 匯出：先嘗試 `claude.use("downloads")`（claude.ai artifact 環境），失敗時改用 Blob 加 `<a download>`（一般瀏覽器）。CSV 會加 BOM，讓 Excel 正確顯示中文。
- 會刪除資料的按鈕要加 `data-confirm`，做成按兩次才執行的確認。不要用 `confirm()`，因為在 artifact 環境裡無效。

## 已和 Jeffrey 確認的設計決定
- 畫面**不顯示獎項名稱**，只顯示「第 N 輪」，因為獎項要等當天才知道。
- **預設所有人都已報到**：套用名單或載入測試名單時，`fresh()` 會把每個人都標成已報到。只有已報到的人會進抽獎池；不在場的人可以在「報到」頁點一下取消報到，抽中但不在場的人則按「不在場，重抽」，移出抽獎池並當場補抽。
- 抽獎頁的控制區要精簡：「已中獎者不再抽」那張卡片只放勾選框，不加標題和說明；「手動控制」不加說明文字；抽獎音樂設定收在齒輪圖示裡（`details#musicSet`），點開才顯示。
- 滾動時間選項是 3 秒、6 秒、手動控制。秒數到了之後要很快揭曉，不要拖長。手動模式按停止後大約 1–2 秒揭曉。
- 作業系統的「減少動畫」設定**不可以**縮短抽獎時間。Jeffrey 的電腦有開這個設定，之前因此出過 bug。
- 揭曉後有兩個按鈕：「抽下一位」會直接開始下一輪，「回首頁」回到等待畫面。空白鍵在揭曉後等於「抽下一位」。
- 腎元動畫保持目前的風格，**不顯示結構名稱的文字**。

## 測試
- 語法檢查：把 `<script>` 的內容抽出來，用 `node --check` 檢查。
- 手動檢查清單：
  - 載入測試名單，確認所有人預設已報到。
  - 依序用 3 秒、6 秒、手動控制，各抽 1 人和 3 人。
  - 按「不在場，重抽」。
  - 按「抽下一位」、「回首頁」，再按空白鍵。
  - 匯出中獎紀錄的 CSV。
  - 重新整理頁面後，資料要還在。
- 如果有裝 Playwright，可以模擬 `reducedMotion: 'reduce'`，確認抽獎秒數不受影響。
- 瀏覽器測試要透過本機伺服器開啟：用 `file://` 開的預覽沒有 localStorage。`.claude/launch.json` 裡有名為 `lottery` 的設定，會用 `python -m http.server` 在 5500 埠啟動。這台電腦的 8765 埠被 Windows 擋住，不能用。`.claude/` 已列入 .gitignore。

## 其他副本（非主要版本）
- claude.ai 上有一份同名的 artifact（Cowork 時期建立）。
- `C:\Claude\雜事\旺年會抽獎_離線版.html` 是早期的離線副本。

從現在起，以這個 repo 為主要版本。
