---
title: "Angular 建置完的 3rdpartylicenses.txt 是什麼？"
date: 2026-12-22 15:57:42
tags: [Angular, 開源授權, webpack, Module Federation, Native Federation, pnpm]
categories: [前端開發]
ogCover: true
description: "Angular 建置產生的 3rdpartylicenses.txt 是什麼？從 Module Federation 升版後建置失敗、只好關掉 extractLicenses 說起，整理這份授權檔怎麼產生、為什麼要附上、怎麼用 pnpm patch 修好 license-webpack-plugin，以及改用 Native Federation 後漏掉的共用套件。"
---

![左邊是 Module Federation，rxjs 和 @angular/core 跟 app code 打包在同一個 bundle，3rdpartylicenses.txt 列出了它們的授權。右邊是 Native Federation，rxjs 和 @angular/core 放在另外打包的 shared，3rdpartylicenses.txt 裡這兩列是空的](https://res.cloudinary.com/dseg0uwc9/image/upload/f_auto,q_auto,w_1200,h_630,c_fill/v1797926245/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/angular-extract-licenses/angular-extract-licenses-cover-dark.png)

我們的專案用 webpack 的 Module Federation 拆成好幾個 Angular 應用。`@angular-devkit/build-angular` 從 20.3.40 升到 20.3.41 之後，production 建置開始失敗。這個 patch 版把內建的 webpack 從 5.105.0 換成 5.112.0。建置時負責整理授權資訊的 `license-webpack-plugin` 4.0.2 套件，讀不懂新版 webpack 給 Module Federation 共享模組的格式。為了讓建置先過，只能在 `angular.json` 的 production 設定把授權擷取關掉。

```json
"extractLicenses": false
```

關掉之後，建置完就不會再產生 `3rdpartylicenses.txt` 這份授權檔。我之前連這份檔案都沒注意過，所以想弄清楚它是怎麼產生的，又為什麼需要它。

## 3rdpartylicenses.txt 裡放了什麼

下面是修好外掛之後，我們的 App 建置產生的 `3rdpartylicenses.txt`，我挑了 RxJS 和 PrimeNG 這兩段。

```
rxjs
Apache-2.0
                               Apache License
                         Version 2.0, January 2004
                      http://www.apache.org/licenses/
...（完整授權條文）

primeng
SEE LICENSE IN LICENSE.md
# PRIMENG LICENSES

## PRIMENG COMMUNITY VERSIONS LICENSE

The MIT License (MIT)
...（完整授權條文）
```

一個套件一段，第一行是套件名稱，第二行是套件 `package.json` 裡 `license` 欄位的內容，下面接著條文。第二行有兩種寫法。

- **直接寫授權類型**：RxJS 寫的是 `Apache-2.0`，下面就是 Apache-2.0 的條文。
- **指定條文放在哪個檔案**：PrimeNG 寫的是 `SEE LICENSE IN LICENSE.md`，意思是條文請看套件裡的 `LICENSE.md`，下面接的就是這個檔案的內容，PrimeNG 用的是 MIT。

## 3rdpartylicenses.txt 是怎麼產生的

> [Angular 的 webpack 建置設定](https://github.com/angular/angular-cli/blob/main/packages/angular_devkit/build_angular/src/tools/webpack/configs/common.ts)
>
> [Angular application builder 的授權擷取](https://github.com/angular/angular-cli/blob/main/packages/angular/build/src/tools/esbuild/license-extractor.ts)
>
> [license-webpack-plugin](https://github.com/xz64/license-webpack-plugin)

跑 `ng build` 時，Angular CLI 會照 `angular.json` 裡 `build.builder` 的設定，找出負責建置的工具，這個工具就叫 builder。Angular 內建兩種 builder，打包工具不一樣，產生授權檔的方式也不一樣，但檔名都是 `3rdpartylicenses.txt`。

| | webpack builder | application builder |
|---|---|---|
| `angular.json` 的寫法 | `@angular-devkit/build-angular:browser` | `@angular/build:application` |
| 打包工具 | webpack | esbuild |
| 誰擷取授權 | 第三方的 `license-webpack-plugin` | Angular 自己寫的程式 |
| 怎麼知道打包了哪些套件 | 一個一個看 webpack 的模組 | 讀 esbuild 打包完的紀錄（metafile） |
| 授權檔位置 | 跟 JS 同一個資料夾 | `browser/` 的上一層 |
| 微前端的做法 | Module Federation，搭配 `ngx-build-plus` | Native Federation |

application builder 產生的授權檔格式不一樣，每個套件用 `Package:`、`License:` 標出來，套件之間用一排 `-` 隔開。預設的輸出資料夾長這樣。

```
dist/<專案名稱>/
├── 3rdpartylicenses.txt
└── browser/
    ├── index.html
    └── main-XXXX.js
```

網站實際對外提供的是 `browser/` 這個資料夾，例如 Nginx 的網站根目錄就指到這裡。授權檔不在裡面，瀏覽器就讀不到，要另外複製進去。

我們的微前端用的是 Module Federation，它是 webpack 的功能，esbuild 用不了，所以要留在 webpack builder。可是 Angular 內建的 webpack builder 不讓你加自己的 webpack 設定，我們就改用第三方的 `ngx-build-plus:browser`，它會把專案裡的 `webpack.config.js` 合併進 Angular 的 webpack 設定，底下打包的還是 Angular 的 webpack builder。

`extractLicenses` 打開時，這個 webpack builder 會多掛一個 `license-webpack-plugin`。webpack 打包完，它會一個一個看這次打包進去的模組，從模組的路徑找出它屬於 `node_modules` 裡的哪個套件，讀那個套件的 `package.json` 拿到名稱和授權類型。接著到套件資料夾裡找 `LICENSE` 開頭的檔案，把條文整段記錄進來。`license` 欄位寫了 `SEE LICENSE IN` 的套件，就改找它指定的檔案。最後全部寫成 `3rdpartylicenses.txt`。

因為是從打包進去的模組往回找，所以裝了沒用到的套件、只在開發時用的工具，都不會出現在這份檔案裡。反過來，有打包進去的都會列，連 Angular 自己的 `@angular/core`、`@angular/common`、`@angular/router` 也在裡面。

主應用和每個子應用各自建置，各自產生一份 `3rdpartylicenses.txt`。Module Federation 預設每個應用都會把共用套件各打包一份，RxJS 這種共用的套件就會在好幾份裡重複出現。

## 為什麼要附上授權條文

> [MIT 授權條文](https://opensource.org/license/mit)
>
> [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)

使用者打開網頁，瀏覽器就會下載我們打包好的 JS，裡面也有第三方套件的程式碼，這就算散佈。拿 MIT 來說，散佈套件的副本或大部分程式碼時，要保留它的版權聲明和授權聲明。

RxJS 用的 Apache-2.0 條件多一些。改過的檔案要標示有修改。有些套件除了 `LICENSE`，還會附一個 `NOTICE` 檔，裡面是作者要求一起散佈的署名，例如「This product includes software developed by ○○」，散佈時也要保留。

`3rdpartylicenses.txt` 就是 Angular 幫你把這些聲明整理在一起，跟著 App 一起部署出去。不過兩種 builder 都只記錄 `LICENSE` 檔，不會另外記錄 `NOTICE`，有附 `NOTICE` 的套件要自己補。

授權擷取關掉時，webpack builder 會把套件原始碼裡的授權註解留在 JS 裡。我用這個設定建置一次，到產出的 JS 裡找，有 Angular、Cropper.js、Tailwind CSS 和 Sentry 的授權註解，但沒有 RxJS 的 Apache-2.0 條文，PrimeNG、ngx-translate、dayjs 的檔案也沒寫這種註解。只靠 JS 裡留下的註解，補不齊 `3rdpartylicenses.txt` 那份清單。

## 找出擷取授權時建置失敗的原因

> [license-webpack-plugin#137：webpack 5.107 之後 provide module 解析失敗](https://github.com/xz64/license-webpack-plugin/issues/137)
>
> [webpack PR #20860：共享模組 id 改成每次建置都一樣](https://github.com/webpack/webpack/pull/20860)
>
> [angular-cli#34360：Angular 團隊對這個錯誤的回覆](https://github.com/angular/angular-cli/issues/34360)

我在自己負責的 App 用參數暫時打開授權擷取，建置一次就失敗了。

```bash
pnpm ng build --extract-licenses=true
```

```
An unhandled exception occurred: Cannot read properties of undefined (reading 'trim')
```

webpack 會用一串文字辨認每個模組。Module Federation 提供共享模組時，這串文字以 `provide module` 開頭，`license-webpack-plugin` 碰到它時，會從等號後面取出模組的路徑。

```js
// license-webpack-plugin 4.0.2，WebpackInnerModuleIterator.js
if (filename.indexOf('provide module') === 0) {
  return filename.split('=')[1].trim();
}
```

webpack 5.107.0 為了讓共享模組的 id 每次建置都一樣，改了這串文字，把 ` = ` 換成 `|`。

```
provide module (default) rxjs@7.8.2 = /path/to/rxjs   ← 5.107.0 之前
provide module (default) rxjs@7.8.2|/path/to/rxjs     ← 5.107.0 起
```

字串裡沒有 `=`，`split('=')[1]` 拿到 `undefined`，再呼叫 `.trim()` 建置就失敗了。開頭提到的 webpack 5.105.0 到 5.112.0，剛好跨過 5.107.0 這個改動，所以升了這個 patch 版就會遇到。

這串文字是 webpack 內部用的，本來就沒保證格式不變。`license-webpack-plugin` 最後一版 4.0.2 是 2022 年發佈的，修正的 PR #134 從 2026 年 8 月開到現在都還沒合。

Angular 團隊的回覆是，內建的 webpack builder 本來就不支援 Module Federation，他們不會自己改這個外掛，建議用 `pnpm patch` 在本機修正，或改用 application builder 搭配 Native Federation。

## 用 pnpm patch 修正外掛的兩個問題

> [license-webpack-plugin PR #134](https://github.com/xz64/license-webpack-plugin/pull/134)
>
> [license-webpack-plugin PR #125](https://github.com/xz64/license-webpack-plugin/pull/125)
>
> [pnpm patch](https://pnpm.io/cli/patch)

我用 `pnpm patch` 改外掛，一次修兩個地方。

第一個是建置失敗的那行。改法參考 PR #134，先找 `|`，找不到才用 `=`，切不出路徑就跳過這筆。

```diff
 if (filename.indexOf('provide module') === 0) {
-  return filename.split('=')[1].trim();
+  // 新版 webpack 用 "|" 分隔路徑，舊版用 "="
+  var separator = filename.indexOf('|') > -1 ? '|' : '=';
+  var providedPath = filename.split(separator)[1];
+  return providedPath ? providedPath.trim() : null;
 }
```

第二個是 PrimeNG 的條文。只修第一個地方時，建置過了，但 PrimeNG 那段只有前兩行，下面沒有條文。

```
primeng
SEE LICENSE IN LICENSE.md
```

這跟 webpack 升版無關，4.0.2 本來就會這樣。PrimeNG 的套件裡明明有 `LICENSE.md`，外掛照 `SEE LICENSE IN` 去找之前，會先確認檔案在套件資料夾裡。但它只拿檔名 `LICENSE.md` 去算位置，算出來的是專案根目錄底下的 `LICENSE.md`，不在 PrimeNG 的資料夾裡，就當成檔案不存在。這時它也不會改找其他授權檔，條文就空著。

PR #125 的改法是先把套件資料夾接在檔名前面再算，這個 PR 從 2022 年開到現在也還沒合。

```diff
 WebpackFileSystem.prototype.isFileInDirectory = function (filename, directory) {
-  var normalizedFile = this.resolvePath(filename);
+  var normalizedFile = this.resolvePath(this.join(directory, filename));
   var normalizedDirectory = this.resolvePath(directory);
```

`pnpm patch` 會把套件複製一份到暫存資料夾讓你改，改完用 `pnpm patch-commit` 存成 diff。

```bash
pnpm patch license-webpack-plugin@4.0.2
# 改暫存資料夾裡的 dist/WebpackInnerModuleIterator.js 和 dist/WebpackFileSystem.js
pnpm patch-commit <暫存資料夾路徑>
```

跑完之後，`pnpm-workspace.yaml` 的 `patchedDependencies` 會登記這份 patch 檔，之後每次 `pnpm install` 都會自動套上。

```yaml
patchedDependencies:
  license-webpack-plugin: patches/license-webpack-plugin.patch
```

如果直接改 `node_modules`，重新安裝就沒了，其他人的環境也不會套用。所以 patch 檔、`pnpm-workspace.yaml`、`pnpm-lock.yaml` 這三個檔案要一起送 MR。lockfile 裡有記 patch 的 hash，沒一起送的話，CI 用 `--frozen-lockfile` 安裝會直接失敗。

把 `extractLicenses` 打開再建置一次，這次 production 建置過了，輸出資料夾裡也有 `3rdpartylicenses.txt`，大約 257 KB，就是開頭那份。

## 比較 pnpm 從依賴樹產生的授權清單

> [pnpm licenses](https://pnpm.io/cli/licenses)

pnpm 也有內建的 `licenses` 指令，不用建置就能列出專案裝了哪些套件、各是什麼授權。我加了兩個參數。`--prod` 只算 `dependencies` 和 `optionalDependencies`，連它們再帶進來的套件也會列出來，`devDependencies` 不算。`--json` 會多給每個套件的安裝路徑，想看條文可以照路徑去找授權檔。

```bash
pnpm licenses list --prod --json
```

按套件名稱去重之後，pnpm 列出 216 個，建置產生的授權檔只有 73 個。pnpm 是沿著 `package.json` 的依賴樹找，建置是看這次實際打包了哪些模組，起點不同，差在兩個地方。

- **多列**：放在 `dependencies` 的套件不一定會打包進去。像 Angular 專案預設就把 `@angular/compiler` 放在 `dependencies`，但建置時就會先把範本編譯好（AOT），瀏覽器用不到編譯器，所以它不會出現在建置產生的授權檔裡。
- **少列**：`@angular-architects/module-federation` 放在 `devDependencies`，`@babel/runtime` 是建置工具帶進來的，加了 `--prod` 兩個都沒列出來。可是它們的程式碼會打包進 JS，建置產生的授權檔裡有。

多列只是清單變長，少列就是有打包進去的套件沒附上授權。所以要隨 App 附上的授權聲明，我會從建置產生的檔案開始查。pnpm 的清單比較適合拿來查專案裝了哪些套件，或在 CI 擋掉 GPL、AGPL 這類授權。

## 遷移到 Native Federation 後確認授權檔

> [native-federation/angular-adapter PR #193：把共用套件補進 3rdpartylicenses.txt](https://github.com/native-federation/angular-adapter/pull/193)

最後我們還是決定遷移到 Native Federation，改用 application builder。application builder 不用 `license-webpack-plugin`，不會遇到前面外掛的兩個問題，也就不需要那份 patch。PrimeNG 的部分我也用 20.3.42 版的擷取程式試過，輸出裡有 `LICENSE.md` 的 MIT 條文。

改完之後，我打開 `3rdpartylicenses.txt`，卻找不到 RxJS 和 `@angular/*` 這些共用套件。再看輸出資料夾，它們的 JS 明明都在。

之前用 Module Federation 時，webpack 會把這些套件跟應用的程式碼一起打包。`license-webpack-plugin` 找得到它們，所以每個應用的授權檔都會列出來。現在這些套件由 Native Federation 另外打包。Angular 打包應用時會跳過它們，整理授權時也就看不到。Native Federation 本身也不整理授權。上游已經有 PR #193 要把這些套件補進授權檔，但還沒合併，改的也是 Angular 22 對應的版本。在那之前要自己補上這些套件的授權聲明。
