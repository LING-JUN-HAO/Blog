# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Antonio 的繁體中文技術部落格。原本是 Hexo，已改寫成 Nuxt 4 + Nuxt Content v3 的全靜態網站（`nuxt generate`），部署在 Vercel，正式網域 `https://antonio-ling.com`（DNS 在 Cloudflare；`www.antonio-ling.com` 與原本的 `ling-jun-hao-blog.vercel.app` 都在 Vercel 專案的網域設定裡 308 轉到根網域）。

## 環境與指令

- Node 版本看 `.nvmrc`（24.21）。`@nuxtjs/seo` v6 要求 Node `^22.22.3 || ^24.15.0`，太舊的 Node 會建置失敗；套件管理用 pnpm。
- 寫文章用類 Hexo 的 CLI（`scripts/blog.ts`）：
  - `pnpm blog new "標題" [--slug x]`：新增到 `content/_posts/YYYY-MM-DD-<slug>.md`
  - `pnpm blog new draft "標題" [--slug x]`：新增到 `content/_drafts/<slug>.md`
  - `pnpm blog publish <slug>`：草稿搬到 `_posts`，檔名補日期、front-matter 寫入 `date`
  - `pnpm blog server [--drafts]`：`nuxt dev`；`--drafts` 才會顯示草稿
  - `pnpm blog generate` / `pnpm blog preview`（預覽 `.output/public`，port 4173）/ `pnpm blog clean`
  - package.json 有對應的簡短寫法：`pnpm new`、`pnpm draft`、`pnpm publish:draft <slug>`、`pnpm dev:drafts`（`pnpm publish` 是 pnpm 內建指令，不能拿來當腳本名）
- 檢查：`pnpm lint`（`lint:fix` 自動修）、`pnpm typecheck`、`pnpm build`。沒有單元測試；建置時 `nuxt-link-checker` 會檢查所有連結，`failOnError: true`，壞連結或預渲染錯誤會讓建置失敗。
- 本機 `nuxt generate` 可能因防毒軟體（WithSecure）掃描上千個輸出檔而極慢甚至逾時；完整驗證改用 `vercel deploy`（preview，Vercel 遠端建置）。preview 有登入保護，用 `vercel curl <path> --deployment <url>` 檢查。
- 作者常自己開著 `nuxt dev`（:3000）；要另開測試用 `NUXT_IGNORE_LOCK=1 pnpm exec nuxt dev --port 3123`，不要停掉他的程序。
- `.vercelignore` 排除 `.output`、`.nuxt` 等本機產物：少了它，`vercel deploy` 會把本機舊的 `.output/public/llms.txt` 一起上傳並蓋掉新產生的檔案。
- Commit 由 Husky 檢查：pre-commit 跑 lint-staged（ESLint），commit-msg 跑 commitlint（`commitlint.config.mjs`：conventional 類型清單、禁止訊息出現 AI 相關字詞）。

## 架構重點

- **網址必須與 Hexo 時期相同**：文章是 `/<slug>/`（slug 是檔名去掉 `YYYY-MM-DD-`，可用 front-matter `slug` 覆寫，大小寫保留），標籤／分類是 `/tags/<slug>/`、`/categories/<slug>/`，slug 規則在 `app/utils/blog.ts` 的 `slugize`（與 hexo-util 相同）。因此 `seo.canonicalLowercase: false`、NuxtLink 一律補結尾斜線、link-checker 略過大寫與中文網址檢查。
- **內容管線**：`content.config.ts` 定義 `posts`、`pages`，以及只在 `BLOG_DRAFTS=1` 時才存在的 `drafts` collection，所以正式建置不可能輸出草稿。`modules/blog-content.ts` 在 `content:file:afterParse` 計算 `path`、`slug`、`draft`、把無時區日期轉成 `+08:00`、字數與閱讀時間、sitemap `lastmod`；新增衍生欄位時要同時加進 schema 才會存進資料庫。Hexo 舊文的巢狀 `- [X]` tags 由 schema 的 preprocess 攤平。
- **轉載文章**（iThome 鐵人賽 90 篇，`ithome-<年>-day-NN`）：front-matter 有 `canonical`（指向 iThome 原文）與 `series`。文章頁會覆寫 canonical，一樣有留言區；`nuxt.config.ts` 掃描 `content/_posts` 把有 `canonical` 的文章排除在 sitemap 外；首頁與 `/page/N` 的「最新文章」是一般文章加上每個系列最新的一篇（`latestStream()`），每頁 10 篇。
- **系列文章**：`usePosts.ts` 的 `groupSeries()` 依 `series.name` 分組、依 Day 排序（`series.day` 沒寫時由 `modules/blog-content.ts` 從檔名 `-day-NN` 推出）。`YYYY 鐵人賽` 標籤頁就是系列入口（`SeriesIndex`），文章頁有 `SeriesNav`；已讀與「繼續閱讀」存在讀者的 localStorage（`useSeriesReading`）。
- **nuxt.config.ts 在建置時讀檔**：`SITE_URL`（可用 `NUXT_SITE_URL` 覆寫，換網域改這裡）、轉載文章的 sitemap 排除、舊 `/archives/YYYY/MM/` 的預渲染路由，都是直接讀 `content/_posts` 產生的。
- **SEO 由 `@nuxtjs/seo` v6 處理**（sitemap、robots、schema.org、og-image）。AI Ready 子模組關閉（`aiReady: false`）：它在 Vercel 的 `vercel-static` 輸出下不會寫出檔案，所以 `llms.txt`／`llms-full.txt` 改由 `server/routes/` 自己產生並預渲染（共用 `server/utils/llms.ts`，全文來自 schema 的 `rawbody`）。注意：`seo.minify` 必須維持 `false`，否則建置時壓縮 HTML 內的 CSS 會讓 Content 輸出的 Shiki `<style>` 與客戶端不一致而 hydration 失敗。OG 圖用 Takumi renderer 的 `app/components/OgImage/*.takumi.vue`，`zeroRuntime: true`，字型較大所以 `renderTimeout` 調到 60 秒。
- **Content 資料庫**用 Node 內建的 `node:sqlite`（`content.experimental.sqliteConnector: 'native'`）；不要裝回 `better-sqlite3`，Vercel 建置環境編譯不了它。
- **RSS**：`server/routes/rss.xml.ts`、`atom.xml.ts` 共用 `server/utils/feed.ts`（最新 20 篇）。
- **留言**：用 Giscus（GitHub Discussions，`GiscusComments.vue`，設定在 `runtimeConfig.public.giscus`），以文章 slug 對應討論串（`data-mapping: specific`），換網域不受影響；捲到留言區附近才載入。原本的 Disqus 已移除（它載入的廣告與登入腳本會在頁面上產生錯誤）。
- **品牌**：頁首與 favicon／OG 圖用作者自己的商標（`public/images/logo.svg`，深色模式用 `logo-dark.svg`），首頁與錯誤頁的 3D 可愛鯨魚是 `app/three/createWhale.ts`（Three.js 幾何組成，由 `WhaleModel.vue` 在 `<ClientOnly>` 內載入）。
- **設計系統**：簡約風，色彩／字體 token 在 `app/assets/css/main.css`（`--paper`、`--ink`、`--accent` 等，`.dark` 覆寫），標題字 LXGW WenKai TC。中文網頁字型一頁近 2MB，`@theme` 預設只用系統字，`nuxt.config.ts` 的 head script 在 `load` 之後、瀏覽器閒置且畫面內圖片載完時才幫 `<html>` 加 `.fonts-ready` 換成網頁字型（同分頁載過就立即套用）；字型仍由 `@nuxt/fonts` 宣告，OG 圖也靠它取得字型，不要從 `fonts.families` 移除。圖示是專案自有的線條 SVG（`app/assets/icons/`，由 Codex 依設計規格繪製），透過 `<AppIcon name>` 使用；首頁有 GSAP 海平面線 `SeaLine.vue`；頁面轉場用 View Transitions API（`experimental.viewTransition`，文章標題以 `titleTransitionName()` 在列表與文章頁 morph）。互動邏輯優先用 VueUse。
- **載入策略**：NuxtLink 只在滑過／focus／觸控時預載（`prefetchOn.interaction`），`build:manifest` hook 關掉動態 chunk 的 prefetch；GSAP 與 Three.js 都在元件掛載後動態 import（鯨魚等到瀏覽器閒置）。文章圖片經 `optimizeImage()` 對 Cloudinary 網址加 `f_auto,q_auto`（回傳 AVIF／WebP），文內限寬 1600px，文章開頭的封面圖在 head preload 並用 `fetchpriority="high"`（`coverImage()`），其餘 lazy；GA 等網頁字型下載完（`fontsSettled()`）、瀏覽器閒置才載入。文章清單（`usePosts()`）來自預渲染的 `/posts.json`，不放 `useAsyncData`，否則每頁 `_payload.json` 都會重複帶一份；畫面上的文章 payload 由 `prefetch-posts` plugin 以低優先序 fetch 預載，指標碰到時取消背景那筆、改用 `loadPayload(path, { promoted: true })`（同網址的第二個請求會等第一個下載完）。分批渲染（文章頁、文章列表）用 `viewTransitionFinished()` 等轉場播完才補。
- 需要 template ref 的純前端元件不要用 `.client.vue`：放在預渲染頁面時 hydration 後 ref 會是 `null`。改成一般元件，在使用處包 `<ClientOnly>`（並給同尺寸 `#fallback` 避免版面跳動），參考 `WhaleModel.vue`。
- 網址不留 `#錨點`（作者要求）：`app/plugins/clean-hash.client.ts` 攔下同頁錨點連結（目錄、標題、站內連結）只捲動不改網址，帶 `#` 進來的（站內搜尋結果、外部連結）捲到段落後用 `replaceState` 拿掉 `#`；不要再用 `history.replaceState` 把錨點寫回網址。
- 新文章的 Giscus 討論串在第一則留言時才建立，之前 console 會有一則「Discussion not found」警告（不是錯誤）。
- 驗證頁面錯誤時，Playwright 無頭瀏覽器開 CodePen 會被 Cloudflare 回 403，WebGL 也會出現「GPU stall」提示，兩者都是自動化環境才有；以真實 Chrome 的 console 為準。
- 圖示、商標、favicon、OG 圖、3D 模型等視覺素材，作者要求一律請 Codex 產生（`codex exec -s workspace-write -C <暫存資料夾> --skip-git-repo-check -o <結果檔> - < brief.md`；prompt 要從 stdin 給，否則會卡在等待輸入），審稿後再整合。favicon PNG 由 `public/favicon.svg` 渲染出 32／180／192／512 四種尺寸；`public/favicon.ico`（16／32／48）由 `icon-512.png` 轉出，給直接抓 `/favicon.ico` 的工具用，換 favicon 時要一起重轉。
- **舊網址轉址**：舊站 `ling-jun-hao.github.io/Blog/` 由 `.github/workflows/redirect.yml` 建置網站後執行 `scripts/build-redirects.ts`，把每個頁面產生成轉址頁發布到 GitHub Pages（repo 的 Pages 來源須為 GitHub Actions，即 `build_type: workflow`）；網站本體在 Vercel 專案 `ling-jun-hao-blog`（已連結 GitHub，`master` 自動部署；`vercel.json`）。

## 作者偏好

文章撰寫：
- 避免「此時」、「換句話說」等制式、帶有 AI 腔的轉場語。能直接陳述內容時就直接陳述，不為了銜接段落額外補一句過場。
- 採用自然、偏口語的繁體中文，例如用「都」取代「皆」、用「就」取代「便」，避免不必要的書面語。
- 潤飾文章時保留作者原意，優先刪除冗語與重複內容，讓段落順序自然連貫。
- 同一個技術結論說清楚一次即可，不要換一組說法再重複一次。補充內容要能回答新的問題，否則直接刪除。
- 技術原理先用實際結果與因果關係口語說明，再補必要的精確術語。不要為了顯得完整，堆疊不影響主線的例外與補充。
- 卡片排版情境使用「中間的內容區塊」或「中間內容」，不要寫成「描述區」。
- 技術文章優先從實際情境或程式碼範例切入，語氣像作者帶著讀者一起看結果，再解釋背後原因。
- 文章開場先說清楚實務上常遇到的困難與限制，再帶到解法，不要一開始就介紹功能或下結論。
- 避免「值得注意的是」、「需要注意的是」、「事情沒有那麼簡單」、「假設……因此……」等制式教學句型，改成直接說明發生了什麼。
- 一般敘述不要用冒號帶出下一句，改用句號或自然的銜接。程式碼、front-matter 與引用來源不受此限制。
- 有直接對應的資料來源或延伸閱讀時，把連結放在相關段落，不要集中到文末。格式沿用 `> [文件名稱](連結)` 的引用區塊，文內已經出現過的連結，文末不再重複列出。
- 只有一兩句內容時不要另外建立章節，併入前後段落。列點順序要和後續章節及範例的出現順序一致。
- 保留作者原本的比喻、觀察與個人語氣，不要把文章改成教科書或制式摘要。
- 實戰問題文用第一人稱敘事（「我一開始以為……」「我改用……」），開場依序交代：專案需求或限制 → 最一開始的做法 → 實際等了多久或出了什麼狀況 → 一開始以為的原因 → 改了之後還是沒改善 → 最後才找到真正原因。專案需求或限制條列說明；前後懷疑過的幾個原因用編號列點，每點照「以為是什麼 → 怎麼改 → 結果」寫，順序與後面章節一致。
- 實戰問題文的最前面放一張這個案子的單線流程示意圖（Claude 先寫好劇本，再交給 Codex pane 產圖），問題發生的那一步用強調色；內文提到步驟時沿用圖上的步驟名稱。
- 章節標題寫「這個階段想做的事」（例如「壓縮卡片的底圖，縮短下載時間」「縮短 Canvas 轉成圖片的編碼時間」），全篇句型一致，不寫結論、不劇透結果。
- 不要用戲劇化或樣板化的說法：「一切正常」「就不一樣了」「麻煩的是」「麻煩在於」「兇手」「問題就出在」「換來的是」「先做的是緩解」「一般被當成」都不要，直接講做了什麼、結果如何。也不要對仗句（「手機多慢，產圖就多慢」）、刻意收尾的金句（「是在排隊，而不是在做事」），以及只是重複標題的引導句（「整理起來是這樣。」）。
- 不替作者補沒說過的背景、推論或心得（例如「使用者很多人用這種手機」「我大概就會覺得……就算了」「之後我會一開始就……」）；不確定就問，或照實寫成作者自己的情況。
- 結尾不寫作者的反省或之後的打算，改成給讀者一個能直接試的做法。
- 讀者看不到程式內部的頁面或元件名稱（「填表頁」「完成頁」），改用讀者看得到的步驟名稱。專有說法第一次出現時先講清楚（例如「卡片的背景插圖（後面簡稱底圖）」），素材和成品要分開說。
- 數字要交代在哪裡量、量的是哪一段（電腦模擬還是實機、含不含下載）；推算要寫出依據，不要只寫「照比例」。
- 讀者容易誤解的原理要講清楚（例如 html2canvas 不是真的截圖，而是照著頁面重畫），技術描述要精確（例如「未經使用者同意」不能截圖，而不是完全不能），但只講跟主線有關的部分。
- 一個數字讀起來和主線矛盾時（例如畫圖只要 28ms，卻還是要等 7 秒），直接把矛盾寫出來接到下一節，不要藏在括號裡。
- 用詞要具體：寫「輸出成 JPEG」而不是「轉成檔案」；語氣偏肯定時用「都必須」，不用「都得」。格式名稱照官方大小寫（JPEG、PNG、WebP）。提到畫面上的按鈕一律寫成「按下『X』按鈕」，不要只寫「按下『X』」。
- 同一件事在一段裡只講一次，前文已交代過的做法，後面章節不再重述，只補新的資訊（例如選擇的理由）。
- LINE 內建的瀏覽器一律寫「LINE 瀏覽器」，表格欄位與內文一致；只有講 LINE App 本身（官方帳號、LINE 改寫網址）才寫 LINE。
- 不影響結論的量測細節（跑幾次、第幾次不算），以及後文才會介紹的條件（例如輸出倍率），不要塞進句子或括號裡；也不要寫「（下一段會講）」這類預告。
- 技術動詞寫完整，不要縮成單字：寫「編碼」不寫「編」（「馬上編碼」「開始編碼」）；「編好」「編完」這類完整說法可以用。

設計風格：
- 簡約、有個人辨識度；討厭 AI 樣板感（emoji 裝飾、大圓角卡片、漸層、點點背景）。粉色只當克制的強調色。
- 中間內容區要寬、資訊密度高；要有自己的 icon 語彙。
- 品牌是自有商標＋Q 版可愛鯨魚，「我是一隻前端小蝦米，努力夢想有一天變成大鯨魚」一定保留。
- 互動（GSAP、Three.js、View Transition）點到為止，互動邏輯優先用 VueUse。
- 視覺素材（icon、商標、favicon、OG、3D 模型）一律請 Codex 產生，Claude 審稿後整合。
- SEO 要完整：sitemap、robots、schema.org、OG、RSS、llms.txt 都要能被讀到。

做事方式：
- 一律用繁體中文回覆；長時間工作主動回報每個階段的進度，不要等作者提醒。
- 改完先 lint、typecheck、build，用 Playwright 與 preview 驗收沒有錯誤才部署；部署後用真實 Chrome 打開檢查 console，外部服務的錯誤也要列出並說明是否要處理。
- 第三方服務會產生錯誤就換掉（例如 Disqus 換成 Giscus）。
- 每次發布文章前，檢查程式碼區塊以外有沒有殘留的 HTML 註解（`<!-- -->`），例如草稿備註、「實驗 N」量測待辦；有的話刪掉或先問作者，並順便掃一次已發布的文章。程式碼範例裡的註解是內容的一部分，不要動。
- 破壞性 git 操作（force push、刪分支）給可直接貼上的 `!` 指令（`!` 前不能有空格）由作者執行，並說明成功時會看到什麼。
