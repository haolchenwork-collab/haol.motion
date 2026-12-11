# 浩辰 HaoChen 作品集網站

這是不需要 Wix 的獨立網站，只有 HTML、CSS 和一點 JavaScript，不用安裝任何東西。直接用瀏覽器打開 `index.html` 就能看。

## 資料夾

```
index.html            首頁：Reel、精選 6 件、合作單位、精選 4 件個人創作、簡介
work/index.html       作品列表：全部作品，可依類型篩選
work/tiaf-2023.html   案例頁（新增作品時複製這個檔）
lab/index.html        CREATIVE 個人創作（網址仍是 /lab/）：大小格混排的作品牆，點開播放
about/index.html      About：自介、專長、經歷、客戶、履歷
css/style.css         所有樣式；換強調色改 --accent
js/main.js            滑過播放、點了才載入影片
js/intro.js           首頁開場（Reel 全螢幕 → 往下滑縮回首頁）
images/               放圖片（LAB 的圖放 images/lab/）
videos/               放滑過卡片時播放的短循環 mp4（LAB 的放 videos/lab/）
files/                放履歷 PDF
```

## 換上你的作品

1. **圖片**：用 HTML 裡寫好的檔名放進 `images/`，例如 `images/reel-cover.jpg`、`images/tiaf-2023.jpg`。還沒放的位置會顯示斜線底。
   - 作品卡片用 16:9，建議寬 1600px
   - LAB 用正方形
   - 個人照用 4:5
2. **Reel 和成片**：先上傳到 Vimeo，網址最後那串數字就是影片編號，例如 `vimeo.com/123456789`。把編號填進 `data-vimeo=""`。
3. **滑過預覽**：從每支片剪 3 到 5 秒的無聲循環，存成 mp4（寬 960px 左右，1 到 2 MB 以內），用卡片上寫的檔名放進 `videos/`。不想要這個效果，就刪掉卡片上的 `data-loop`。
4. **首頁 Reel 和開場**：首頁一打開，Reel 就會全螢幕靜音自動播放，下方是 AE 時間軸。訪客往下滑、按方向鍵或按「進入網站」，Reel 才縮回首頁的格子，並繼續播放。換 Reel 時，要改 `index.html` 裡 Reel 的 iframe 網址和按鈕 `data-vimeo` 的編號。Vimeo 免費帳號可能會在畫面上顯示播放控制列；付費帳號（Plus 以上）才能完全隱藏。
5. **方括號 `[ ]`** 的地方都是還需要補的資料。

## 影片從哪裡來

作品的完整影片都用 Vimeo 播放。原本從 Wix 讀的短循環、GIF 和圖片，已經全部下載進本站：影片在 `videos/wix/`（GIF 已轉成無聲循環 mp4，檔名開頭 `g_`），圖片在 `images/wix/`。現在網站不再依賴 Wix。

## 分享預覽與搜尋

- 主要網址是 https://haol-motion.pages.dev/ ，每頁的 canonical、分享預覽（og:image）都指向這裡；GitHub Pages 的網址還能用，但 Google 會把它當成副本。
- 首頁、About、Work、Creative 用 `images/og-image.jpg`；每個作品頁用 `images/og/<檔名>.jpg`（1200×630）。新增作品時記得也做一張。
- `sitemap.xml` 列出所有頁面，新增作品時加一行；`robots.txt` 擋掉 /admin/。
- `404.html` 是找不到頁面時顯示的頁面。

## 新增一個作品

1. 複製 `work/tiaf-2023.html`，改名，例如 `work/gogoro.html`。
2. 改標題、資料、影片編號、圖片和 Credits。
3. 在 `work/index.html` 把那張卡片的 `href="#"` 改成 `gogoro.html`；如果它也在首頁精選裡，首頁那張改成 `work/gogoro.html`。
4. 卡片的 `data-tags` 決定它出現在哪個篩選：brand（品牌宣傳）、event（典禮與活動）、title（片頭與識別）、exhibition（展覽）。
5. 記得更新案例頁底部「上一個／下一個」的連結。

## 新增一件 CREATIVE 個人創作

1. 打開 `lab/index.html`，複製最上面那一件，貼在它前面。
2. 改 id（例如 lab-009）、日期、標題和 `data-film`（vimeo:編號 或 mp4 網址）。
3. class 加 `cr-big` 是大格（2×2），加 `cr-wide` 是橫的寬格，適合 16:9 的作品；不加就是一般方格。
4. 想在點開時多一段說明，在 h3 後面加 `<p class="lab-note">一兩句</p>`。
5. 首頁的 Creative 區塊放 4 件精選，想換就改 `index.html` 裡的 lab-tile。

## 免費上線（擇一）

**Netlify（最簡單）**
1. 到 app.netlify.com/drop
2. 把整個資料夾拖進去，馬上就有網址
3. 註冊帳號後可以改網址名稱，之後更新也是重新拖一次

**GitHub Pages**
1. 建一個 GitHub repository，上傳所有檔案
2. Settings → Pages → 選 main branch
3. 網址會是 `你的帳號.github.io/repository名稱`

**自己的網域**（例如 haochen.studio，一年約數百到一千多元台幣）：在 Netlify 或 GitHub Pages 的網域設定裡填入，再照它的指示到網域商設定 DNS。

## 上線前檢查

- 手機打開看一次
- 點 Email，確認寄到正確的信箱
- 每張圖有沒有出現、每支影片能不能播放

## 作品頁（work/*.html）

15 個作品頁用的是這個網站自己的作品頁版型（標題與資訊、完整影片、概念、各素材區塊、Credits），素材和文字取自舊 Wix 作品頁。素材（GIF、圖片、背景影片）目前直接連 Wix 的檔案。

- 版面資料在 `notes/wix-pages/*.json`，產生程式是 `notes/build_work_pages.py`，執行 `python3 notes/build_work_pages.py` 會重寫 `work/` 裡的 15 頁（`work/index.html` 不會動）。
- 要改某一頁的字或圖，改對應的 json 再重新產生，不要直接改 html，否則下次產生會被蓋掉。
- 版面樣式在 `css/project.css`。Wix 頁面上小的裝飾 GIF 不放進作品頁；Element 區只放 Wix 上 Element 標題下的素材。
