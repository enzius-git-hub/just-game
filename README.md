# 切水果（Vercel + Firebase）

單檔靜態網頁：`index.html`。不需要建置，Vercel 的 Framework Preset 選 **Other**，Build／Output／Install 都不要覆蓋。

## 部署步驟

1. 建立 Firebase 專案，新增 Web 應用程式，把 `firebaseConfig` 貼進 `index.html` 中間的 `window.FIREBASE_CONFIG`（目前已填入專案 `game-32eae`）。
2. Authentication → 登入方式：啟用 **Google** 與 **匿名**。
3. 建立 **Firestore Database**（不是 Realtime Database），到「規則」分頁貼上 `firestore.rules` 並發佈。
4. 部署到 Vercel 後，到 Authentication → 設定 → 已授權的網域，新增你的網域（例如 `just-play-game.vercel.app`，只填網域本身）。

## 管理員

管理員身分是看 Firestore 裡有沒有 `admins/<你的 uid>` 這份文件，只能在主控台建立，玩家和網頁都寫不進去。可以有多位。

1. 用要當管理員的帳號用 **Google 登入**遊戲一次。
2. Authentication → 使用者，複製該帳號的使用者 UID。
3. Firestore 建立集合 `admins`，文件 ID 貼上 UID，欄位隨便加一個（例如 `role`＝`admin`）。
4. 重新整理遊戲，選單會出現「🛠 管理」分頁。

管理員可以新增、修改、刪除排行榜玩家（不能刪除其他管理員的紀錄），也可以修改任何玩家的金幣。要提醒：Firebase 專案裡角色是 Owner 或 Editor 的人，在主控台可以改任何資料，只有你自己留 Owner，其他人給 Viewer 或不要加進專案。

## 資料結構

- `users/{uid}`：`name, coins, owned, equipped, xp, stats, ach, daily, best, coinsRev, updatedAt`
- `scores/{uid}`：`uid, name, best, updatedAt`（管理員手動新增的多一個 `manual: true`，文件 ID 以 `m_` 開頭）
- `admins/{uid}`：只能在主控台建立

## 遊戲內容

- 特殊水果：🌟金色（分數 x5、多 6 枚金幣）、❄️冰凍（5 秒時間變慢）、🔥狂熱（8 秒分數 x2）、💖愛心（補命，滿血給 +10 分 +3 金幣）。
- 連擊倍率：連續切中不漏，每 10 連擊倍率 +1（最高 x5），漏掉歸零。
- 單刀連斬：同一次揮動連切 2 顆以上，結束時一次發放獎勵（`n × (n-1)` 分，最多 40）。
- 階段：每 80 分升一階（最高 10），水果與炸彈變多，每 2 階換背景主題。
- 每日任務、14 個成就、玩家等級。
- 操作：遊戲中 Esc 或 P 暫停，切到背景自動暫停，繼續前 3 秒倒數；選單開著時 Enter／空白鍵開始。

## v3 重構重點

- **這次一定要重新發佈 `firestore.rules`**：玩家存檔多了格式與數值範圍檢查，玩家也不能再自己寫 `coinsRev`。沒更新的話，管理員改金幣的偵測不會運作。
- 存檔與上傳分數改用 Firestore 交易；管理員改金幣用交易加 `increment(1)`，兩位管理員同時改也不會互相蓋掉。玩家在管理員調整期間自己賺到或花掉的金幣會保留（以差額合併）。
- 登入時若這台裝置有尚未歸屬帳號的本機進度，而雲端也有存檔，會跳出「合併／使用雲端／保留本機」。登出時若雲端存檔失敗或是訪客帳號，會先確認，並在本機另存一份備份（`slice-backup`）。
- 主選單改成分頁：開始、排行榜、任務成就、商店、管理（只有管理員看得到）。

## 防作弊的限制

分數是在瀏覽器裡計算再上傳的，懂開發者工具的人可以直接送出假分數，規則只能擋住格式、範圍和「只能往上改」。要真的防作弊，建議方向：

1. 用 Cloud Functions 代替前端直接寫 `scores`，並限制寫入頻率。
2. 開啟 Firebase App Check，擋掉非官方網頁的請求。
3. 前端上傳每局的揮刀紀錄（種子、時間、切中序列），伺服器重播驗證分數是否可能。
4. 設定單局分數上限與單日上傳次數。
