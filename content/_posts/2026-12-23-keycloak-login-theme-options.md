---
title: Keycloak 登入頁客製化的五種做法
date: 2026-12-23 15:15:56
tags: [Keycloak, Keycloakify, FreeMarker, 登入, 多國語系, Weblate, SBOM]
categories: [前端開發]
ogCover: true
description: "認證換成 Keycloak 後，登入頁改由 Keycloak 產生。從 SBOM 與 CVE 檢查、升級 Keycloak 的成本、Weblate 多國語系三個角度，比較繼承 keycloak.v2、覆寫 FreeMarker 模板、Keycloakify React 與 Angular、自己寫串接五種登入頁客製化做法，標出官方或社群維護，並整理依需求挑選的方式。"
---

![左邊是伺服器產生的 HTML，Keycloak 用 FreeMarker 模板和 PatternFly 直接輸出登入頁，對應 ① 繼承 keycloak.v2 加 CSS 和 ② 覆寫模板，都是官方做法。右邊是 JS 畫出的畫面，Keycloak 只輸出空殼和頁面資料，由 React 或 Angular 畫出登入頁，對應 ③ Keycloakify React、④ Keycloakify Angular 兩種社群做法和 ⑤ 用官方機制自己寫串接，這一邊要另外掃描 lockfile](https://res.cloudinary.com/dseg0uwc9/image/upload/f_auto,q_auto,w_1200,h_630,c_fill/v1798010125/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/keycloak-login-theme-options/keycloak-login-theme-options-cover-dark.png)

假設原本的認證用的是 Ory Kratos，登入頁由前端用 Angular 畫。前端只呼叫自己寫的登入後端，由它去找 Kratos 跑登入流程，再把要顯示的欄位和錯誤訊息整理成 JSON 回傳。現在認證要換成 Keycloak，前端 App 改成把使用者轉到 Keycloak，由 Keycloak 直接回一整頁 HTML 登入頁。登入頁要換成自己的設計，就要改 Keycloak 的主題。

![上排是換之前，瀏覽器裡的 Angular 登入頁把帳號密碼送給自己寫的登入後端，登入後端和 Ory Kratos 跑完登入流程後回 JSON，告訴前端表單欄位和錯誤訊息，畫面完全由前端決定。下排是換之後，前端 App 把使用者轉到 Keycloak，Keycloak 用 FreeMarker 模板和主題回 HTML 登入頁，使用者送出帳號密碼後再帶著授權碼轉回前端 App，畫面要用 Keycloak 的主題機制改](https://res.cloudinary.com/dseg0uwc9/image/upload/v1798005503/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/keycloak-login-theme-options/login-before-after.png)

這篇比較下面五種做法。

1. 繼承內建的 `keycloak.v2` 主題，只換 CSS、logo 和文案
2. 覆寫 FreeMarker 模板
3. 用 Keycloakify 寫 React 主題
4. 用 Keycloakify 寫 Angular 主題
5. 自己寫串接，讓 FreeMarker 模板把資料交給自己的 Angular 畫面

## 整理登入頁的需求

> [Keycloak 文件：Secure applications and services with OpenID Connect](https://www.keycloak.org/securing-apps/oidc-layers)

> [RFC 9700：Resource Owner Password Credentials Grant](https://datatracker.ietf.org/doc/html/rfc9700#section-2.4)

前端 App 目前是 Angular 20。

- **畫面一致**：登入頁要跟其他系統用同一套設計系統的顏色、字型、圓角，深色模式也要跟著切換。
- **依來源切換畫面**：不同的應用（Keycloak 裡叫 client）來登入時，要顯示不同的機構名稱、logo 和第三方登入按鈕。
- **完整的登入流程**：除了登入頁，忘記密碼、OTP、Passkey、逾時和錯誤頁也都要套用同一套設計。
- **多國語系**：至少要有繁體中文和英文。

最接近原本的做法，是完全不用 Keycloak 的登入頁，照舊用 Angular 畫表單，再把帳號密碼直接送到 Keycloak 換 token。這在 OAuth 裡叫密碼授權流程（Resource Owner Password Credentials），Keycloak 後台叫 Direct Access Grants。

這個流程的問題是帳號密碼會先經過前端 App，不再只交給 Keycloak，能外洩的地方就變多了，使用者也會習慣在 Keycloak 以外的頁面輸入密碼。它的設計也只是一次送出帳號密碼，Passkey 這類要在瀏覽器裡多走幾步的驗證接不上，要轉到其他網站的第三方登入也一樣。

所以 OAuth 的安全實務文件 RFC 9700 直接寫明不可以使用，OAuth 2.1 草案也把它拿掉了。Keycloak 文件引用了 RFC 9700，client 預設也是關閉的。上面的需求裡有 Passkey 和第三方登入，這條路走不通，所以不列進比較。

## 列出比較時的三個考量

**CVE 檢查要涵蓋登入頁**

我們平常會產生 SBOM，再拿它去比對已知的 CVE。登入頁是使用者輸入密碼的地方，Keycloak 和登入頁用到的套件也要一起檢查。我要確認每種做法的套件會出現在哪一份 SBOM 裡，有沒有漏掉。

**升級 Keycloak 時要付出的成本**

> [Keycloak 發布紀錄](https://github.com/keycloak/keycloak/releases)

Keycloak 的修補版出得很頻繁，26.5 到 26.8 這四個系列，間隔的中位數大約兩週。小版本在 2026 年是 1 月、4 月、7 月、10 月各出一次。修補版有資安修正時要能盡快升，小版本和之後的大版本，則要知道每次升級要花多少時間。

**Weblate 能不能用同一份翻譯**

前端的多國語系放在 Weblate 管理，App 讀的是 JSON 語系檔，繁中是 `zh-Hant-TW.json`。Keycloak 主題的文案是 Java 的 properties 檔，繁中叫 `messages_zh_Hant.properties`。我想知道能不能只在 Weblate 維護一份翻譯，讓每種做法都用得到。

## 比較五種做法的運作方式

五種做法差在登入頁的 HTML 由誰產生。前兩種是 Keycloak 在伺服器端用 FreeMarker 模板產生完整的 HTML；後三種的模板只輸出一個空殼，把整理好的頁面資料交給瀏覽器裡的 JS，畫面由 React 或 Angular 畫出來。

我在本機抓了第一種和 Keycloakify React 版的登入頁來比。第一種回傳的 HTML 裡已經有完整的表單，JS 載入失敗或被擋，表單照樣能送出。React 版的 HTML 裡沒有表單，只有頁面資料和一支 JS，JS 一出錯就整頁空白。檔案大小反而是第一種比較大，要載入整包 PatternFly 的 CSS，在沒開壓縮的本機約 1.8 MB，React 版的 JS 約 144 KB。兩邊的資源網址都帶版本號，下載一次之後瀏覽器就會快取。

![左邊是 ① 繼承 keycloak.v2 和 ② 覆寫 FreeMarker 模板，Keycloak 容器映像檔裡的 FreeMarker 模板加上 PatternFly 5 樣式產生完整的 HTML，瀏覽器直接顯示登入頁。主題本身沒有新增套件，PatternFly 包在內建的 jar 裡，跟著 Keycloak 升級；覆寫模板時如果另外載入前端套件，也要列進 SBOM。右邊是 ③ Keycloakify React、④ Keycloakify Angular 和 ⑤ 自己寫串接，FreeMarker 模板只輸出 HTML 空殼和頁面資料，主題專案裡登入頁用到的 npm 套件在建置時打包進主題 jar，瀏覽器再用 React 或 Angular 畫出登入頁。用 Keycloakify React 實測，只掃 image 找到的 npm 套件是 0 個，改掃 pnpm-lock.yaml 才找到 React、keycloakify 等 7 個執行時套件，所以還要另外掃主題專案的 lockfile](https://res.cloudinary.com/dseg0uwc9/image/upload/v1798009107/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/keycloak-login-theme-options/render-paths.png)

### 繼承 keycloak.v2，只換 CSS、logo 和文案（官方）

> [Keycloak 文件：Working with themes](https://www.keycloak.org/ui-customization/themes)

> [Keycloak 文件：Client suggested identity provider](https://www.keycloak.org/docs/latest/server_admin/index.html#_client_suggested_idp)

Keycloak 26 預設的登入主題是 `keycloak.v2`，畫面用的是 Red Hat 的 UI 元件庫 PatternFly 5。自己的主題在 `theme.properties` 裡寫 `parent=keycloak.v2`，只放要改的檔案，其他都沿用父主題。

```properties
parent=keycloak.v2
import=common/keycloak

# 先載入父主題的 styles.css，再用自己的 CSS 覆寫
styles=css/styles.css css/custom.css
```

我們的試做版大約 220 行 CSS，做法是把設計系統的 token 對到 PatternFly 的 CSS 變數。登入、忘記密碼、OTP、Passkey、錯誤頁都會一起換色，深色模式也能跟著切換。文案只在 `messages_zh_Hant.properties` 放要改的幾個 key，其他沿用 Keycloak 內建的繁體中文。打包時把主題資料夾複製進官方的 Keycloak image 就好，不用建置。不過正式環境會開主題快取，改了主題一樣要換新的 image、重啟 Keycloak 才會生效。

依 client 換 logo 和文案也做得到。Keycloak 選主題時，先看這次登入的 client 有沒有指定登入主題，沒有就用 realm 設的，再沒有才用預設的 `keycloak.v2`。所以可以做一個共用的父主題，再替每個機構做一個只換圖和文案的子主題，到後台讓各機構的 client 選自己的那個。但每加一個機構就多一個主題資料夾，機構一多，改共用樣式時也要確認每個子主題都沒被影響。選到的主題找不到時，Keycloak 會直接改用預設主題，頁面不會報錯，只在伺服器的 log 留警告。

第三方登入也不用改模板。在後台的 Identity providers 加上 Google，登入頁的表單下方就會多一個「使用 Google 登入」的按鈕。Google、Microsoft、GitHub 這些內建的類型都有圖示，用通用的 OpenID Connect 類型接上的服務只有預設圖示。按鈕的名稱和順序在後台設定，樣式用 `#social-<alias>` 這個 id 在 CSS 裡調，alias 是在後台替這個登入來源取的代號。

要讓每個機構只出現自己的第三方登入，可以把按鈕放到前端 App 上。使用者在 App 按下「使用 Google 登入」按鈕，App 轉到 Keycloak 時在網址帶上 `kc_idp_hint=google`（google 是這個登入來源的 alias），Keycloak 就不顯示自己的登入頁，直接把使用者轉去 Google。每個 App 要放哪幾個按鈕自己決定。

不想讓按鈕出現在 Keycloak 的登入頁，可以在後台打開這個登入來源的 Hide on login page，`kc_idp_hint` 一樣能用。要在 Keycloak 的登入頁上依 client 列出不同的按鈕，就要覆寫模板。另外不管按鈕放在哪裡，使用者第一次用 Google 登入時，Keycloak 都可能顯示補填帳號資料的頁面，這些頁面一樣要套主題。

- **CVE 檢查**：主題只有 CSS、圖片和 properties，沒有新增任何套件。PatternFly 包在 Keycloak 自己的 jar 裡，掃 image 時只看得到那個 jar，看不到 PatternFly 的版本，它的漏洞要靠升級 Keycloak 處理。
- **升級成本**：修補版和小版本通常不用動 CSS，但小版本會調整頁面的 HTML 結構，升級後要把每一頁看過一遍。Keycloak 的 main 分支已經把登入介面升到 PatternFly 6，改用 `keycloak.v3` 當預設主題，並移除 `keycloak.v2` 的登入主題，預計在 Keycloak 27 發布。我用 Keycloak 27 的開發版（nightly）試過，`parent=keycloak.v2` 的子主題找不到父主題，整個載不進來，登入頁直接換回預設的 `keycloak.v3` 外觀，自己的 CSS 完全沒套上。所以升級前就要先改 `parent`，照 PatternFly 5 變數寫的 CSS 也要逐條對到 PatternFly 6。官方有 PatternFly 5 轉 6 的遷移腳本，可以先用它看要改哪些地方。
- **Weblate**：UTF-8 的 Java properties 可以直接放進 Weblate，另開一個元件管理。但這樣就有兩份翻譯，要只維護前端那份 JSON，就要在主題建置時用腳本轉成 properties。

### 覆寫 FreeMarker 模板（官方）

> [keycloak.v2 template.ftl 的修改紀錄](https://github.com/keycloak/keycloak/commits/26.8.4/themes/src/main/resources/theme/keycloak.v2/login/template.ftl)

一樣是繼承父主題，但把要改的頁面 `.ftl` 模板複製一份出來改，HTML 結構想怎麼改都可以。模板也讀得到 client 的屬性，可以在同一個主題裡依 client 決定要顯示什麼。第三方登入按鈕在 `keycloak.v2` 裡是獨立的 `social-providers.ftl`，只覆寫這一個檔案也行。

我試著把登入頁改成跟設計稿一樣的左右版面，只覆寫 `login.ftl`，不碰每一頁共用的外框 `template.ftl`。外框畫的頁首用 CSS 藏起來，再用 CSS 把外框排成設計稿的版面。開始改之前，先照抄官方的 `login.ftl`，用 Playwright 截圖跟原本的登入頁逐像素比過，確定覆寫的檔案真的有載入、畫面也一樣，之後每改一步就再比一次。

改的時候最容易漏掉的，是官方模板替特殊情況準備的東西。

- **重新驗證**：使用者逾時要再輸入一次密碼時，官方會把帳號顯示成唯讀，旁邊有「重新開始」。我第一版讓使用者自己打帳號，打成別的帳號，Keycloak 還是拿原本的帳號驗密碼，就會一直失敗。
- **改用其他方式登入**：這個連結由外框在特定流程才顯示。我一開始把外框整個藏起來，遇到這些流程使用者就會卡住，後來改成只用 CSS 調整外框的排版。
- **錯誤訊息**：Keycloak 把「查無此帳號」和「密碼錯誤」掛在不同欄位，照官方的做法合併成同一則顯示，才不會讓人從畫面或螢幕閱讀器分辨出帳號存不存在。
- **記住我、註冊、第三方登入**：照官方的條件輸出，後台打開就會出現。不想讓某個第三方登入出現在登入頁，就在後台勾 Hide on login page，不要從模板裡整段拿掉。

字型和 JS 我也都放進主題裡，登入頁不從外部載入，正式環境的 CSP 也不用為了這頁放寬。另外只覆寫登入頁的話，忘記密碼、OTP 這些頁還是原本的樣子，使用者點進下一步，畫面風格會突然變，要一致就要一頁一頁覆寫。

- **CVE 檢查**：跟第一種一樣，模板不會新增套件。如果在模板裡另外載入前端套件，就要自己把它們加進 SBOM。
- **升級成本**：覆寫了哪個檔案，那個檔案的上游修改就不會自動進來，資安修正也一樣，每次升級都要比對、手動搬。修補版也會動模板，例如 26.8.4 修了授權同意頁的一個安全問題，模板送出的欄位跟著改名，伺服器暫時還接受舊名稱。每一頁共用的外框 `template.ftl`（頁首、語系選單和表單外層）過去一年在 26.x 改了 5 次，其中兩次是加強輸出跳脫。1 月那次把部分訊息改成純文字顯示，4 月那次補上 JS 區塊裡的跳脫，還回補到修補版 26.6.2。到了 Keycloak 27，登入頁模板搬到 `base` 主題，結構也改了，覆寫的檔案要重做，`parent` 也要跟第一種一樣先改好。
- **Weblate**：跟第一種一樣是 properties 檔。只改幾個共用字串時，也可以在 Keycloak 後台的翻譯覆寫（Realm overrides）直接改，或用 Admin REST API 同步進去。

### 用 Keycloakify 寫 React 主題（社群）

> [Keycloakify 文件](https://docs.keycloakify.dev)

Keycloakify 讓你用 React 寫登入頁，建置時再打包成 jar。jar 是 Java 的壓縮檔，放進 Keycloak 的 `providers` 資料夾，Keycloak 啟動時才會載入，所以改了主題一樣要重新打包、重啟 Keycloak。它是社群專案，Keycloak 官網的 Extensions 頁有列出它，並註明是第三方維護。

需要改版面的頁面可以單獨拉出來用 React 改，其他頁面沿用 Keycloakify 的預設版本，一樣會套上自己的外框和 CSS。

我們的試做版只拉出了登入頁和外框兩個檔案，依 client 屬性切換機構名稱、logo 和第三方登入按鈕。client 屬性是在後台替 client 加的自訂欄位，例如 `org=campus`。App 轉到 Keycloak 時只帶自己的 `client_id`，Keycloak 查出這個 client 的屬性，連同頁面資料一起寫進 HTML，React 再照屬性決定要顯示哪個機構。因為屬性會整包出現在頁面原始碼裡，只能放要顯示什麼，不能放金鑰或內部網址。

屬性只負責選哪個機構，每個機構的名稱和 logo 還是寫在主題的程式碼裡。新的 client 沿用現有機構的樣子，或只是換顯示哪幾個第三方登入，改屬性就好，不用重新打包。要加一個有自己名稱和 logo 的新機構，還是要回主題專案加一筆、重新打包部署。開發時不用起 Keycloak，用假資料就能預覽每一頁。

試做時就遇過一次整頁空白，原因是有段程式在頁面資料準備好之前就先執行了。所以上線前要在真的 Keycloak 上把每個流程都走過一遍。

另外設計系統的 PrimeNG 元件是 Angular 寫的，React 不能直接用，畫面要照設計系統的 token 重刻。

- **CVE 檢查**：我用 syft 和 trivy 掃了放進主題 jar 的 Keycloak image，兩個工具都列出 500 多個 Java 套件，npm 套件是 0 個。jar 裡只有 Vite 打包壓縮過的 JS，沒有 `package.json`，工具找不到套件名稱和版本。改掃主題專案的 `pnpm-lock.yaml`，兩個工具都列出 React、keycloakify 等 7 個執行時用到的套件。Vite 只在建置時用到，所以不在清單裡。CI 要另外對這份 lockfile 跑 CVE 檢查。
- **升級成本**：修補版不一定要重新打包。我把同一個 jar 直接放到 Keycloak 26.8.4 上，畫面和密碼登入都正常。前面提到的授權同意頁，Keycloakify 還是送舊的欄位名稱，從原始碼看 Keycloak 也還接受，但這種改動每次都要檢查。小版本要先確認 Keycloakify 支援，再升套件、重新建置，把自己改寫的頁面點過一遍。Keycloak 27 的部分，Keycloakify 已經寫明要升到 11.16.7 以上、重新建置，舊版的主題會載不進來。我們試做用的就是 11.16.7，放到 Keycloak 27 的 nightly 上，主題能載入，登入、密碼錯誤和忘記密碼都正常。nightly 不是正式版，發布前還可能再改。
- **Weblate**：Keycloakify 自帶一套翻譯，自己的文案用 `withCustomTranslations` 覆寫。文件的範例把翻譯直接寫在呼叫裡，我實測在 `i18n.ts` 直接 `import` 前端的 JSON 傳進去，建置後畫面也正確顯示，不用轉檔。每個語系的 key 要一致，少一個 `tsc` 就會報錯。反過來，Keycloak 後台的 Realm overrides 對 Keycloakify 自己畫的介面文字沒有作用，實測登入頁只有兩個 key 是從伺服器帶過來的。Keycloakify 內建的繁中語系叫 `zh-TW`，比英文少了 16 個字串，例如 Passkey 登入的標題，試做時先用英文補上。

### 用 Keycloakify 寫 Angular 主題（社群）

> [keycloakify-angular](https://github.com/keycloakify/keycloakify-angular)

一樣是 Keycloakify，只是改用 Angular 寫。我們也試做了一版，設計系統的 PrimeNG 元件可以直接用，接法跟前端 App 一樣，登入和密碼錯誤的提示都正常。

試做時遇到三個問題。第一個是 Passkey。官方的 Angular 登入頁沒有 Passkey 按鈕，20 版和最新的 22 版都沒有，要自己接。我們照 React 版的做法接上後，在 26.8.3、26.8.4 和 Keycloak 27 的 nightly 上都能用 Passkey 登入。

但註冊 Passkey 的頁面會失敗。Keycloak 修 CVE-2026-8830 時，在註冊頁的模板加了一個隱藏欄位，註冊用的 JS 會寫值進去，Keycloakify Angular 的註冊頁到 22 版都還沒補上，JS 找不到欄位就整個失敗，要自己覆寫這一頁。React 版的 Keycloakify 已經補上了，這也是社群套件要跟上 Keycloak 資安修正的例子。

第二個是沒改寫的內建頁面，只套 PrimeNG 的 class 不會有樣式。PrimeNG 要元件真的用到才會載入它的 CSS，所以要在外框放一個隱藏的元件，讓 CSS 先載入。第三個是大小，打包出來的主題 jar 有 10.7 MB，React 版是 2.8 MB。

- **CVE 檢查**：跟第三種一樣要另外掃主題專案的 lockfile，套件換成 Angular。
- **升級成本**：修補版跟 React 版一樣，同一個 jar 直接放到 26.8.4 上，登入、密碼錯誤和忘記密碼都正常。放到 Keycloak 27 的 nightly 上也能載入、登入。除了 Keycloak，還要跟著 Angular 走。整合套件的支援表只有 Angular 22 標成有維護，Angular 20 那條線最後一次發布是 2025 年 11 月。試做版為了配合設計系統套件只能用 20，之後前端升 Angular，主題也要一起換版本線。
- **Weblate**：一樣用 `withCustomTranslations` 覆寫翻譯。我實測直接 `import` 前端的 JSON，登入頁和沒改寫的內建頁面都顯示 JSON 裡的文字，key 不一致時 `ng build` 一樣會報錯。

### 自己寫串接，讓模板把資料交給 Angular 畫面（官方機制，串接自己寫）

不用 Keycloakify，自己寫 `.ftl` 把頁面資料輸出成 JSON，再載入自己的 Angular 畫面。用的都是 Keycloak 的主題機制，但中間那層轉接要自己寫，等於做一個小型的 Keycloakify。

每一頁要傳哪些資料、輸出時怎麼跳脫、表單送回 Keycloak 的欄位、錯誤訊息、Passkey 要跑的腳本，都要自己接。這些都會跟著 Keycloak 版本變，畫面反而最簡單。

- **CVE 檢查**：跟第三、四種一樣，主題專案的 lockfile 要另外掃。
- **升級成本**：最高。修補版也要看自己用到的頁面有沒有改，例如 26.8.4 改名的那個欄位。
- **Weblate**：自己寫的文案直接讀前端的 JSON 語系檔，不用轉格式。

## 依需求挑選做法

| 做法 | 官方或社群 | 依 client 切換 | CVE 檢查 | 修補版 | 小版本、Keycloak 27 | Weblate |
| --- | --- | --- | --- | --- | --- | --- |
| 繼承 keycloak.v2 | 官方 | 每個機構一個子主題，再到後台替 client 選 | 主題沒新增套件 | 不用動 | 小版本要看過各頁，27 沒改 parent 會變回預設外觀 | 用腳本把 JSON 轉成 properties |
| 覆寫 FreeMarker 模板 | 官方 | 同一主題讀 client 屬性 | 主題沒新增套件 | 改過的檔案要比對 | 每次比對，27 要重做 | 用腳本把 JSON 轉成 properties |
| Keycloakify React | 社群 | 同一主題讀 client 屬性，新機構要加進主題 | 要另外掃主題 lockfile | 不用重新打包 | 等 Keycloakify 支援後重新建置，27 要 11.16.7 以上 | 直接 import JSON |
| Keycloakify Angular | 社群 | 同一主題讀 client 屬性，新機構要加進主題 | 要另外掃主題 lockfile | 不用重新打包 | 同 React，還要跟 Angular 版本線 | 直接 import JSON |
| 自己寫串接 | 官方機制，串接自己寫 | 同一主題讀 client 屬性 | 要另外掃主題 lockfile | 用到的頁面都要檢查 | 每次都要自己追 | 直接讀 JSON |

先看每個機構之間的差異有多大。如果只是換 logo、文案和配色，第三方登入也能改由前端 App 帶 `kc_idp_hint` 直接轉過去，那繼承 `keycloak.v2`、替每個 client 選一個子主題就夠了。這樣不用建置，也不用多掃 lockfile，只要預留 Keycloak 27 把 CSS 對到 PatternFly 6 的時間，而且要在升級前改好。

不過機構會一直增加的話，子主題也會跟著變多。加一個有自己 logo 的機構，五種做法都要重新部署，差別在第一種多一個主題資料夾，其他四種只在同一個主題裡加一筆。

各機構的版面或顯示內容不一樣，或要做到跟設計稿一模一樣，就是在覆寫模板和 Keycloakify React 之間選。只改一兩個檔案，例如登入頁或第三方登入按鈕，覆寫模板比較單純，代價是每次升級都要比對那幾個檔案，把上游的資安修正搬進來，所以最好避開 `template.ftl` 這種每頁共用的檔案。

要改的頁面多、機構之間差異大，就用 Keycloakify React，機構的差異集中在同一個主題裡，Keycloak 的資料格式也交給它追，CI 則要多掃一份 lockfile。只拉出真的要改的頁面，升級時要點過的頁面也比較少。

剩下的 Keycloakify Angular 和自己寫串接，我都不優先考慮。Angular 版雖然能用設計系統的元件，但要多跟一條 Angular 的版本線，Passkey 要自己接，註冊頁也要自己補上 Keycloak 資安修正加的欄位。自己寫串接則要自己追所有資料格式。

翻譯的部分，選哪一種都能讓前端的 JSON 當唯一來源。後三種直接讀 JSON，前兩種要在主題建置時用腳本挑出登入頁用到的 key，轉成 `messages_zh_Hant.properties`。Keycloak 伺服器帶過來的錯誤訊息，還是用 Keycloak 自己的翻譯。

![Weblate 只維護一份前端的 zh-Hant-TW.json，分成四條路。前端 App 直接讀這份 JSON；主題建置腳本挑出登入頁用到的 key 轉成 messages_zh_Hant.properties，給 ① 繼承 keycloak.v2 和 ② 覆寫 FreeMarker 模板用；③ React 和 ④ Angular 的 Keycloakify 都在 i18n.ts 直接 import JSON；⑤ 自己寫串接的 Angular 畫面也直接讀 JSON。Keycloak 伺服器帶過來的錯誤訊息，用 Keycloak 自己的翻譯](https://res.cloudinary.com/dseg0uwc9/image/upload/v1798014166/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/keycloak-login-theme-options/weblate-flow.png)

想自己動手試，最快的是繼承 `keycloak.v2` 做兩個子主題，在後台讓兩個 client 各選一個，然後切換繁中、英文和深色模式，把需求裡的每一頁都點過。對不上設計稿的那幾頁，分別用覆寫模板和 Keycloakify 各做一次，看哪邊要維護的檔案比較少。
