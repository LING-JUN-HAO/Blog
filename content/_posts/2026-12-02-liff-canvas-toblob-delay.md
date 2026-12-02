---
title: "LIFF 產生分享圖片要等 7 秒？一路追到 canvas.toBlob 在 LINE 瀏覽器裡排隊"
date: 2026-12-02 15:36:53
tags:
  - LIFF
  - LINE
  - Canvas
  - Performance
categories:
  - 前端開發
ogCover: true
description: "LIFF 活動頁在入門 Android 手機上產生邀請卡要等 7～10 秒。換掉 html2canvas、壓縮底圖、改輸出 JPEG 都沒用，最後發現是 canvas.toBlob 在 LINE 瀏覽器裡等不到空檔、遲遲不開始編碼，改用 toDataURL 後按下按鈕 38ms 就出圖。"
---

![toBlob 先排進 idle task 等了 4.1 秒才出圖，toDataURL 直接編碼 38ms 就出圖](https://res.cloudinary.com/dseg0uwc9/image/upload/f_auto,q_auto,w_1200,h_630,c_fill/v1796197004/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/liff-canvas-toblob-delay/liff-cover-dark.png)

最近接了一個 LINE 官方帳號的活動。使用者在 LIFF 裡填幾個欄位、選一句想說的話，就會產生一張有自己頭貼和名字的邀請卡，可以長按存圖，也可以直接傳給親友。

![邀請卡 LIFF 的流程：打開 LIFF、填寫內容、預覽卡片、產生邀請卡、分享或存圖，全部在使用者的手機上完成，伺服器不留存](https://res.cloudinary.com/dseg0uwc9/image/upload/v1796196880/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/liff-canvas-toblob-delay/liff-flow.png)

這個專案的限制是圖片只能在前端產生，伺服器不留存。

- 卡片上有使用者的頭貼和名字，不能丟到後端合成，也不能先傳到圖床再拿網址分享。
- 從排版、合成到輸出成 JPEG，全部在使用者手機的 LINE 瀏覽器裡完成，分享時直接把圖交給 `navigator.share()`。
- 填的內容不另外存，每做一張卡，就要在手機上從頭產生一次圖片。

開發時我都在電腦上測，按下「產生邀請卡」按鈕，圖馬上就出來。拿手機用 LINE 瀏覽器打開，按下去卻只看到一個灰色框，要等 7～10 秒才變成圖片。測試機是我那支比較舊的入門 Android（Samsung A14），但使用者會用什麼手機打開，我沒辦法知道，所以還是要解決。

![左邊是電腦，按下「產生邀請卡」按鈕約 0.1 秒就出圖；右邊是手機的 LINE 瀏覽器，按下後只看到灰色佔位框在轉圈，要等 7～10 秒](https://res.cloudinary.com/dseg0uwc9/image/upload/v1796196879/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/liff-canvas-toblob-delay/liff-delay-compare.png)

一開始的做法是先用 HTML 和 CSS 排好卡片，再用 html2canvas 截成圖。後來我懷疑過三個原因，每次改完都還是慢。

1. 以為 html2canvas 太慢，改用 Canvas 直接畫，還是要等 7 秒。
2. 以為底圖太大，把底圖壓小，還是一樣慢。
3. 在程式裡埋點，看到卡片轉成 PNG 要 4.6 秒，以為是 PNG 編碼太慢。改成 JPEG、像素也減半，還是卡 4 秒多。

最後才發現，卡住的地方跟圖片大小、格式都沒關係。

> [本文範例程式碼：blog-labs](https://github.com/LING-JUN-HAO/blog-labs/tree/main/liff-canvas-toblob-delay)

## 換掉 html2canvas，改用 Canvas 直接畫

會先選 html2canvas，是因為版面只要寫一次，預覽和產出的圖一定長得一樣。

瀏覽器為了安全和隱私，不讓網頁偷偷截取畫面。Screen Capture API 雖然截得到，但每次都會跳出視窗請使用者選要分享哪個畫面，手機支援也有限，拿來做邀請卡不太實際。

> [Screen Capture API（MDN）](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Capture_API)

html2canvas 其實不是截圖，而是照著頁面重畫一次。它會先把整份頁面複製一份，再一個個元素讀出位置、顏色、字型和圓角，畫到 Canvas 上，還要等網頁字型載完，不然會畫成預設字型。這些事在電腦上一兩百毫秒就跑完，換到入門手機上就很吃力。

我先把這些工作提早做。使用者還在填內容時，就先下載卡片的背景插圖（後面簡稱底圖）、頭貼和 html2canvas；到了預覽那一步，就在背景先把邀請卡截好，按下按鈕直接拿來用。電腦上從按下按鈕到出圖剩 250ms 左右，手機上還是很慢，所以我乾脆拿掉 html2canvas，照卡片 CSS 的數值用 Canvas 直接畫。

```ts
const ctx = canvas.getContext('2d')!
ctx.drawImage(background, 0, 0, width, height)
ctx.font = `700 ${titleSize}px ${fontFamily}`
ctx.fillText(title, titleX, titleY)
// 頭貼、圓角、換行……照 CardDisplay 的 CSS 一一畫上
```

這樣做的代價是同一個版面要寫兩份。預覽卡片還是 HTML 和 CSS，產圖時再用數字把位置、字級、圓角在 Canvas 裡重畫一次，之後改版面兩邊都要改。Canvas 也不會自動換行，中文要一個字一個字斷、英文單字不能從中間切、emoji 不能拆開，都必須自己處理。

不過畫圖本身快很多。在我的手機上，底圖、頭貼和文字全部畫完只要 28ms。但按下按鈕後還是要等 7 秒，表示時間花在別的地方，像是下載圖片，或是把畫好的卡片輸出成圖片檔。

為了看清楚到底差多少，我另外寫了一個測試頁，用同一張邀請卡、同一支手機，兩種做法各跑 5 次。

| 做法 | LINE 瀏覽器 | 手機 Chrome |
| --- | --- | --- |
| html2canvas 截圖 | 1.1～1.5 秒 | 135～281ms |
| Canvas 直接畫 | 2～4ms | 2～3ms |

html2canvas 在 LINE 瀏覽器裡要一秒多，比手機 Chrome 還慢好幾倍；換成 Canvas 直接畫，兩邊都只要幾毫秒。測試頁的卡片內容比實際專案少，所以比前面量到的 28ms 還快。

## 壓縮卡片的底圖，縮短下載時間

我先在電腦上用 Playwright 模擬手機，把 CPU 調慢 6 倍、網速調慢，才發現時間都卡在下載底圖。那張 PNG 有 1.1MB，網路差一點就要等 5 秒以上。

底圖本來就放在 Cloudinary，網址加上 `f_auto,q_auto`，Cloudinary 就會看瀏覽器支援什麼格式，回傳壓縮過的 WebP。

```txt
https://res.cloudinary.com/<cloud>/image/upload/f_auto,q_auto/<底圖>.png
```

改完之後底圖從 1.1MB 變成 65KB 左右，不支援 WebP 的舊手機拿到的 PNG 也只有 300KB 左右。另外，要畫進 Canvas 的圖片一定要有 CORS 標頭，不然 canvas 會被標成污染（tainted），輸出圖片時直接報錯，換圖片網址後記得確認。

> [Optimizing images: f_auto and q_auto（Cloudinary）](https://cloudinary.com/documentation/image_optimization)

我在電腦上把網速壓到 1.6 Mbps（差不多是收訊不好的 4G），比較兩張底圖從開始下載到能畫進 Canvas 要多久。

| 底圖 | 檔案大小 | 要等多久 |
| --- | --- | --- |
| 原圖 PNG | 1051KB | 約 5.3 秒 |
| 加上 `f_auto,q_auto`（WebP） | 63KB | 約 0.3 秒 |

## 在手機上埋點，量每一步花多久

改到這裡，電腦上模擬已經零點幾秒就出圖，手機上卻還是要等 7 秒。在電腦上再怎麼猜也沒用，只能直接去手機上量。

LIFF 開在 LINE 瀏覽器裡，沒辦法像 Chrome 一樣接 DevTools 看效能，所以我在程式裡埋點。從下載底圖、畫卡片到輸出圖片，每做完一步就用 `performance.now()` 記下時間，最後印在頁面上，手機截圖就看得到。這塊計時面板只有網址帶 `?debug` 才會出現，一般使用者看不到。

```ts
const marks: string[] = []

const safeDecode = (s: string) => {
  try { return decodeURIComponent(s) } catch { return s }
}

// 網址可能還在 liff.state 裡被編碼過，解碼兩次再找 debug
const isDebug = () => /[?&#]debug\b/.test(safeDecode(safeDecode(location.href)))

export function perfMark(label: string) {
  if (isDebug()) marks.push(`${Math.round(performance.now())}ms ${label}`)
}
```

判斷要不要顯示面板時，不能直接用 `new URLSearchParams(location.search).has('debug')`。從 `https://liff.line.me/<LIFF ID>?debug` 打開時，LINE 會先把 `?debug` 編碼進 `liff.state` 參數，等 `liff.init()` 跑完網址才變回來。所以我每次記錄前都把整個網址解碼兩次再找 `debug`，`liff.init()` 前後都抓得到。

在每一步前後呼叫 `perfMark()`，就看得出哪兩個時間點之間差最多。

```ts
perfMark('底圖下載完成')
drawCard(ctx, data)
perfMark('繪製完成')
const blob = await new Promise<Blob | null>(resolve => canvas.toBlob(resolve, 'image/png'))
perfMark(`PNG 編碼完成 ${Math.round(blob!.size / 1024)}KB`)
```

下面是第一次在手機上量到的結果，時間從頁面打開開始算。

| 時間點 | 事件 |
| --- | --- |
| 6804ms | 卡片畫完（繪製只花 28ms） |
| 8342ms | 按下「產生邀請卡」按鈕 |
| 11373ms | PNG 編碼完成（1.6MB） |

卡片在預覽那一步就畫完了，接著馬上開始轉成 PNG。我看了 1.5 秒預覽才按下按鈕，PNG 卻還要再等 3 秒，從畫完算起一共 4.6 秒。底圖下載只花 11ms，字型也是從快取讀的，所以時間幾乎都卡在轉成 PNG。

這次按下按鈕後只等了 3 秒，沒有到 7 秒，是因為我在預覽多看的那 1.5 秒裡，PNG 已經在背景轉了一部分。一般人看到預覽就會直接按，這 4.6 秒就要整段等完，再加上前面下載素材、畫卡片的時間，才會等那麼久。

## 縮短 Canvas 轉成圖片的編碼時間

把畫好的 canvas 轉成 PNG 或 JPEG，這一步叫編碼，也就是把像素壓成圖片檔。PNG 是無損壓縮，圖越大壓越久。968×1271 的卡片壓成 1.6MB 的 PNG，入門手機跑 4 秒多聽起來很合理，所以我改了兩個地方，讓要壓的東西變少。

- 輸出改成 JPEG（品質 0.92）。JPEG 壓起來比 PNG 快，檔案也小很多，只是不支援透明，卡片圓角外面改填白色。
- 輸出尺寸固定 2 倍。原本 canvas 會照手機的裝置像素比放大，這支手機是 2.81 倍。固定 2 倍後像素少了快一半，分享和存圖還是夠清楚。

改之前我在電腦上把 CPU 調慢 6 倍試過，PNG 要 300ms 左右，JPEG 只要 86ms，快了 3 倍多。照這個比例，手機上 4.6 秒的 PNG 換成 JPEG 應該 1 秒多就好。結果手機上還是用 `toBlob` 輸出，實際量出來是這樣。

| 輸出 | 檔案大小 | 畫完到編碼完成 |
| --- | --- | --- |
| PNG、2.81 倍 | 1.6MB | 4.6 秒 |
| JPEG、2 倍 | 113KB | 4.1 秒 |

像素少了快一半，檔案剩不到十分之一，時間卻幾乎沒變。如果真的是編碼慢，圖越小應該越快，所以這 4 秒不是花在編碼，而是 `toBlob` 在等瀏覽器開始編碼。

那編碼本身到底要多久？我後來在同一支手機的 LINE 瀏覽器裡改用 `toDataURL` 量了一次。它一呼叫就馬上編碼，量到的就是單純編碼的時間。底圖用的是實際專案那張，但上面的頭貼和文字是測試用的，所以檔案大小跟前面不太一樣。

| 倍率 | PNG | JPEG（品質 0.92） |
| --- | --- | --- |
| 1 倍（484×636） | 66ms（512KB） | 20ms（72KB） |
| 2 倍（968×1271） | 97ms（1.7MB） | 58ms（185KB） |
| 2.81 倍（1361×1787） | 187ms（2.9MB） | 91ms（298KB） |

就算是最大的 2.81 倍 PNG，也不到 0.2 秒就編好了。

## 改用 toDataURL，不再等 toBlob 排隊

把 canvas 轉成圖片檔有兩個 API。

- `canvas.toDataURL(type, quality)` 是同步的，一呼叫就編碼，編完回傳 base64 字串。
- `canvas.toBlob(callback, type, quality)` 是非同步的，呼叫時只是跟瀏覽器說「編好再通知我」，什麼時候開始編碼由瀏覽器決定。

一般會選 `toBlob`，因為它不會卡住主執行緒，拿到的 Blob 也能直接包成 `File` 給 `navigator.share()`。我原本也是這樣寫，沒想到就卡在「什麼時候開始編碼」。

規範只說 `toBlob` 是非同步的，沒規定什麼時候開始編碼，交給各瀏覽器自己決定。LINE 瀏覽器在 Android 上用的是系統的 Android System WebView，跟 Chrome 一樣是 Chromium 做的，所以我去翻了 Chromium 的原始碼。在主執行緒呼叫 `toBlob` 輸出 PNG 或 JPEG 時，Chromium 不會馬上編碼，而是先排進「有空再做」的清單（idle task），等瀏覽器覺得主執行緒閒下來才開始。一直等不到空檔的話，時間到了就直接開始，電腦版（Windows、macOS、Linux）最多等 1 秒，Android 最多等 4 秒。不過這個上限只管「最晚什麼時候開始編碼」，不管什麼時候編完。

我原本以為是預覽那一步頁面還在切換、圖片還在解碼，主執行緒忙到沒空，才等滿 4 秒。實際測下去才發現，在 LINE 瀏覽器裡就算頁面什麼事都沒做，`toBlob` 照樣要等 4 秒。

我在測試頁上讓頁面維持不同狀態，再用 `toBlob` 輸出 2 倍 JPEG，同時用 `requestIdleCallback` 偷看瀏覽器有沒有給空檔。它跟 `toBlob` 排在同一個「有空再做」的清單，它被叫到幾次，就表示瀏覽器給了幾次空檔。

| 頁面狀態 | LINE 瀏覽器 `toBlob` | 給了幾次空檔 | 手機 Chrome `toBlob` | 給了幾次空檔 |
| --- | --- | --- | --- | --- |
| 什麼都沒做 | 2.9～4.1 秒 | 0～4 次 | 70～87ms（有 1 次 4.1 秒） | 0～1 次 |
| 每一幀都呼叫一個空的 `requestAnimationFrame` | 73～76ms | 3～4 次 | 66～79ms | 3～4 次 |
| 只有 CSS 動畫在跑 | 約 4.1 秒 | 0 次 | 68～83ms | 1～2 次 |
| 每一幀跑 8ms 的 JavaScript | 136～171ms | 6～7 次 | 168～216ms | 7～11 次 |
| 每一幀跑 14ms 的 JavaScript | 0.6～13 秒 | 26～47 次 | 1.3～2.9 秒 | 46～81 次 |
| 主執行緒完全沒空 | 約 4.2 秒 | 0 次 | 約 4.2 秒 | 0 次 |

- 頁面不動，或只有 CSS 動畫在跑（CSS 動畫不用主執行緒幫忙畫）時，LINE 瀏覽器幾乎一次空檔都不給，`toBlob` 只好等滿 4 秒。手機 Chrome 通常會給一段 50ms 左右的空檔，一下就編完了。
- 只要每一幀呼叫一個什麼都不做的 `requestAnimationFrame`，LINE 瀏覽器 20ms 內就給空檔，`toBlob` 75ms 就好。看起來 LINE 瀏覽器要先畫出新的一幀，才會覺得「現在有空」。
- 主執行緒完全沒空時，LINE 瀏覽器和 Chrome 都等滿 4 秒才開始編碼，這是 Android 版 Chromium 本來就有的上限，不是只有 LINE 瀏覽器這樣。
- 每一幀只剩 2～3ms 空檔的時候反而等最久。編碼 1 秒內就趁小空檔開始了，不會等到 4 秒，可是之後每次只分到 1ms 左右，只能一點一點編碼，在 LINE 瀏覽器裡最久等了 13 秒。

回頭看我的邀請卡，預覽那一步卡片畫完，頁面就停住不動，沒有新的一幀，`toBlob` 等不到空檔，就這樣等滿 4 秒。前面量到 PNG 4.6 秒、JPEG 4.1 秒，扣掉這 4 秒，剩下的才是真的在編碼。電腦版最多只等 1 秒，頁面不動時也會給空檔，難怪開發時完全沒感覺。

> [canvas_async_blob_creator.cc（Chromium 原始碼）](https://github.com/chromium/chromium/blob/main/third_party/blink/renderer/core/html/canvas/canvas_async_blob_creator.cc)
>
> [HTMLCanvasElement: toBlob() method（MDN）](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toBlob)

所以我改用 `toDataURL` 當場編碼，分享要用的 `File` 再從 dataURL 轉回來。

```ts
const dataUrlToBlob = (dataUrl: string) => {
  const [header, base64] = dataUrl.split(',')
  const type = /data:([^;]+)/.exec(header)?.[1] ?? 'image/jpeg'
  const binary = atob(base64)
  const bytes = new Uint8Array(binary.length)
  for (let i = 0; i < binary.length; i++) bytes[i] = binary.charCodeAt(i)
  return new Blob([bytes], { type })
}

export function canvasToFile(canvas: HTMLCanvasElement, baseName: string) {
  const dataUrl = canvas.toDataURL('image/jpeg', 0.92)
  const blob = dataUrlToBlob(dataUrl)
  // 瀏覽器不支援 JPEG 時會退回 PNG，副檔名跟著實際格式走
  const ext = blob.type === 'image/png' ? 'png' : 'jpg'
  return { dataUrl, file: new File([blob], `${baseName}.${ext}`, { type: blob.type }) }
}
```

同一支手機再量一次，JPEG 編碼只花 114ms，而且在預覽那一步就編完了，按下「產生邀請卡」按鈕到圖片出現只要 38ms。

測試頁也一樣，前面表格裡每一種狀態我都順便用 `toDataURL` 量了一次，2 倍 JPEG 在 LINE 瀏覽器裡是 35～72ms、手機 Chrome 是 33～83ms，頁面在做什麼都不影響。

`toDataURL` 編碼那一下會佔住主執行緒，畫面可能頓一下，但 2 倍 JPEG 只要一百毫秒左右，總比讓使用者白等 4 秒好。另外 base64 字串會比原始檔大三分之一，圖很大時要注意記憶體。

## 最後整理

| 懷疑的原因 | 改法 | 改完之後 |
| --- | --- | --- |
| html2canvas 重畫頁面太慢 | 改用 Canvas 直接畫，預覽時先在背景產圖 | 畫一張卡只要 28ms，還是要等 7 秒 |
| 底圖 1.1MB，下載太久 | 網址加上 Cloudinary 的 `f_auto,q_auto` | 底圖剩 65KB 左右，還是要等 7 秒 |
| PNG 編碼太慢 | 改成 JPEG、輸出固定 2 倍 | 檔案剩 113KB，還是要等 4 秒多 |
| `toBlob` 等不到空檔，一直沒開始編碼 | 改用 `toDataURL` | 按下按鈕 38ms 就出圖 |

前三個改動讓圖畫得更快、檔案更小，但真正讓使用者多等 4 秒的是 `toBlob`，而且在電腦上幾乎看不出來，要拿手機實際埋點才找得到。如果你也要在 LIFF 或其他 App 內建的瀏覽器裡把 canvas 輸出成圖片，發現 `toBlob` 慢得不合理，可以先換成 `toDataURL` 試試看。
