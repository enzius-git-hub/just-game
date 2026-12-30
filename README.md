# 切水果(Firebase 登入 + 排行榜,部署到 Vercel)

三個檔案:

- `index.html`:整個遊戲(含音效、刀具商店、登入、排行榜),純靜態,不需要建置
- `firestore.rules`:Firestore 安全規則
- `README.md`:這份說明

沒填 Firebase 設定也能直接打開玩,只是沒有登入和排行榜。音效是用 Web Audio 即時合成的,不需要音檔,右上角 🔊 可以開關。

## 1. 建立 Firebase 專案

1. 到 [Firebase 主控台](https://console.firebase.google.com/) 建立專案(或用你現有的)。
2. 專案設定 → 你的應用程式 → 新增 **Web 應用程式**,複製 `firebaseConfig`。
3. 打開 `index.html`,把檔案中間 `window.FIREBASE_CONFIG = { ... }` 裡 `YOUR_` 開頭的值換成你的。
   apiKey 放在前端是正常的,真正的保護靠第 4 步的規則。

## 2. 開啟登入方式

Authentication → Sign-in method,啟用:

- **Google**
- **匿名**(讓玩家用「以訪客遊玩」,之後還能綁定 Google)

## 3. 建立 Firestore

Firestore Database → 建立資料庫(正式模式即可)。

## 4. 貼上安全規則

Firestore → 規則,貼上 `firestore.rules` 的內容並發佈。

- `users/{uid}`:只有本人能讀寫(金幣、刀具、暱稱)
- `scores/{uid}`:所有人可讀,只有本人能寫自己那一筆,而且最高分只能變高

## 5. 部署到 Vercel

任選一種:

- 把這個資料夾推到 GitHub,在 Vercel 匯入專案,Framework Preset 選 **Other**,不用 Build Command。
- 或安裝 Vercel CLI,在這個資料夾執行 `vercel --prod`。

## 6. 把 Vercel 網域加進 Firebase(重要)

Authentication → Settings → **Authorized domains**,新增你的網域,例如 `your-app.vercel.app`(有自訂網域也要加)。
沒加的話,Google 登入彈窗會報 `auth/unauthorized-domain`。
Vercel 的預覽網址(`*-git-xxx.vercel.app`)也各自需要加入才能登入。

## 管理員(手動新增、修改、刪除排行榜玩家)

可以有多位管理員。管理員身分不是在程式裡設定,而是 Firestore 裡有沒有一份 `admins/<你的 uid>` 文件,這份文件只能在主控台建立,玩家和網頁程式都不能寫入。

1. 先用你要當管理員的帳號(建議 Google)登入遊戲一次。
2. Firebase 主控台 → Authentication → Users,找到你的帳號,複製「User UID」。
3. Firestore Database → Data → 開始集合,集合 ID 填 `admins`,文件 ID 貼上剛複製的 UID,欄位隨便加一個,例如 `role`(字串)`admin`,儲存。
4. 重新整理遊戲並登入,帳號區會出現「管理員」標籤,排行榜下方出現新增玩家的面板。

使用方式:

- 新增玩家:輸入暱稱(最多 12 字)和分數,按「新增玩家」。這種玩家沒有帳號,只是排行榜上的一筆紀錄,管理員會看到「手動新增」字樣。
- 修改分數:按該列右邊的 ✎,輸入新分數後按 ✔。管理員可以把分數調低,一般玩家做不到。
- 刪除:按 🗑 變成「確定?」,3 秒內再按一次才會刪除。
- 修改金幣:管理面板的「玩家金幣」列出登入過並存過檔的玩家(含自己),按 ✎ 輸入新的金幣數再按 ✔。對方如果正在玩,畫面會立刻更新並跳出提示。管理員只能改金幣,動不了對方的刀具、分數或暱稱。
- 管理員之間不能互相刪除:其他管理員那一列會標「管理員」並顯示 🔒,規則也會擋下(刪自己的紀錄可以)。
- 管理員不能新增或移除管理員,那只能在 Firebase 主控台改 `admins` 集合。要避免別人在主控台刪掉你,請只把自己設為專案 Owner,其他人不要給 Owner 或 Editor 角色。

要換管理員或多一位管理員時,在 `admins` 集合刪除或新增對應 UID 的文件即可。換規則後記得到 Firestore → 規則 重新發佈 `firestore.rules`,沒更新的話新增會失敗。

## 資料結構

```
users/{uid}   { name, coins, owned[], equipped, best, updatedAt }
scores/{uid}  { uid, name, best, updatedAt }     ← 排行榜,每人一筆最高分
scores/m_xxx  { uid, name, best, updatedAt, manual: true }   ← 管理員手動新增的玩家
admins/{uid}  (任意欄位)                          ← 有這份文件的 uid 就是管理員,只能在主控台建立
```

排行榜查詢是單一欄位排序(`best` 由高到低,前 20 名),不需要建立複合索引。

## 注意:分數是在玩家的瀏覽器計算的

規則能擋住「改別人的分數」和「把自己的分數調低」,但擋不住有人用開發者工具直接送出一個很高的分數。
休閒用途這樣就夠了。要防作弊的話,需要改成由伺服器驗證:在 Vercel 加一個 serverless function,用 Firebase Admin SDK 寫入 `scores`,
並把規則改成 `allow write: if false`,讓前端只能讀。


## 遊戲內容(v2)

- **特殊水果**:🌟金色水果(分數 x5、多給 6 枚金幣)、❄️冰凍(5 秒時間變慢)、🔥狂熱(8 秒分數 x2,水果大噴發)、💖愛心(補一條命)。
- **連擊倍率**:連續切中不漏水果,每 10 連擊倍率 +1(最高 x5);漏掉水果或遊戲結束歸零。
- **階段與難度**:每 80 分升一階段(最高 10),水果變多、炸彈變多,每 2 階段換一個背景主題。
- **每日任務**:每天依日期產生 3 個任務,完成給金幣。
- **成就與等級**:14 個成就;每局分數累積為 XP,升級給金幣。
- 進度(xp、stats、ach、daily)存在 `users/{uid}`,Firestore 規則不用更新。
