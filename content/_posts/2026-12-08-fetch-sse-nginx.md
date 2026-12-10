---
title: "用 fetch 接 SSE 推播，我踩到的三個連線問題"
date: 2026-12-08 14:47:02
tags:
  - SSE
  - Fetch API
  - Nginx
  - HTTP/2
categories:
  - 前端開發
ogCover: true
description: "推播 API 要在 Authorization header 帶 token，瀏覽器內建的 EventSource 加不了 header，所以我直接用 fetch 接 SSE。接上之後遇到三個問題，連線閒置被 Nginx 關掉、重連時帶著過期的 token、連線每 120 秒被 Oathkeeper proxy 切斷。這篇記錄我怎麼一個一個處理，還有斷線後隔多久再連、漏掉的訊息怎麼補、要不要改用現成的套件。"
---

![推播的完整流程，① 瀏覽器帶 token 連線，之後打算在重連時再帶上 Last-Event-ID（規劃中），② Nginx Gateway 轉給 Oathkeeper proxy，③ token 有效才放行到推播服務，token 只在連線時檢查；④ 訊息中心（公告與通知的後端服務）發布公告或通知，存進資料庫後發出事件到 Kafka，⑤ 推播服務（維持 SSE 連線的後端服務）收到事件，⑥ 找出要通知的連線，送出 messageId 並標明是公告還是通知，⑦ 瀏覽器用 messageId 向訊息中心抓這則訊息](https://res.cloudinary.com/dseg0uwc9/image/upload/v1796891004/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/fetch-sse-nginx/sse-architecture.png)

先模擬一個你在實務上可能會遇到的情境。使用者開著系統的時候，只要有新的公告或通知發給他，不用重新整理頁面，收件匣就要馬上出現這則訊息，個人通知還要跳出提示。

前端可以每隔幾秒去問後端一次，但大部分時間都問不到東西，所以後端開了一支 SSE（Server-Sent Events）的推播 API。前端連上去之後連線就一直開著，有新訊息時後端從這條連線通知前端。

瀏覽器寫一行 `new EventSource(url)` 就能接 SSE。可是推播 API 跟其他 API 一樣，要在 `Authorization` header 帶 access token，`EventSource` 卻加不了 header，所以我直接用 `fetch` 讀串流。

接上之後，我前後踩到三個問題。

1. **連線閒置被 Nginx 關掉**：沒有新訊息的時候，連線上一直沒有資料，過一陣子就被 Nginx 當成閒置連線關掉。
2. **重連時帶著過期的 token**：token 只在一開始拿一次，放在記憶體裡。斷線重連時還是拿這一顆，常常已經失效了，一直拿到 401。
3. **連線每 120 秒被 Oathkeeper proxy 切斷**：加了心跳之後，連線還是每 120 秒左右斷一次，每斷一次，Console 就多一筆紅字 `Failed to load resource: net::ERR_HTTP2_PROTOCOL_ERROR`。

這篇照這個順序講我怎麼處理。後面再補幾件設計重連時想過的事，包括斷線後隔多久再連、漏掉的訊息怎麼補、要不要改用現成的套件，還有連上之後 token 才失效會怎樣。

## 了解推播怎麼從後端送到瀏覽器

最上面那張圖是推播的完整流程，照實際情況簡化成模擬架構，服務名稱和網址都換過了。圖上①的 `Last-Event-ID` 是之後打算加的補發機制，目前重連後還是重抓整個收件匣，後面會再講。圖裡有兩個後端服務。

- **訊息中心**：管理公告和個人通知。公告、通知都從這裡發布、存進資料庫，前端收件匣的資料也是跟它拿。
- **推播服務**：專門維持 SSE 連線，只負責告訴前端「有新訊息」，自己不存訊息。

**建立連線**

1. 瀏覽器帶著 token 發出請求，要連到推播服務（①）。
2. 請求先經過 Nginx Gateway，再交給 Oathkeeper proxy 檢查 token（②）。
3. token 有效，Oathkeeper proxy 才把請求轉給推播服務。連線建立後就一直開著（③）。

**有新訊息時**

4. 有人發布公告或通知，訊息中心先把訊息存進資料庫，再發一個「有新訊息」的事件到 Kafka（④）。
5. 推播服務從 Kafka 收到這個事件（⑤）。
6. 推播服務找出要通知的使用者，從他們開著的連線送出 messageId，並標明是公告還是通知（⑥）。
7. 推播不帶訊息內容，瀏覽器拿到 messageId 之後，再去跟訊息中心抓這則訊息（⑦）。公告和通知是兩支不同的 API，所以前端要靠第 6 步的標記決定去哪一支抓。

推播服務在這兩段各做了一件事。

- **瀏覽器連進來時**：推播服務驗一次 token，從 token 拿出使用者是誰，以及他所屬的集團、組織和部門，跟這條連線一起記在記憶體裡。同一個人開好幾個分頁就記好幾條，連線斷了就刪掉。
- **收到 Kafka 的事件時**：事件裡會寫收件對象，可能是指定的幾個人，也可能是整個集團、組織或部門。推播服務拿收件對象逐一比對記憶體裡的每條連線，符合的就送出 messageId。每條連線只送一次，沒送到也不會重送。

以前經過 Nginx Gateway 和 Oathkeeper proxy 的都是一般 API，拿到回應就結束了。推播連線卻要在使用者開著頁面的這段時間一直開著，所以我從來沒碰過這兩層對長時間連線的限制，三個問題裡有兩個就出在這裡。

## 用 fetch 接推播，把 token 放在 header

`EventSource` 可以靠 Cookie 帶身分，但我們的 API 都是用 `Authorization` header 帶 access token 驗證。要讓 `EventSource` 帶 token，就只能把 token 放到網址上，我們不想這樣做，主要是因為 log。照我們現在的 log 設定，請求經過 Nginx 和 Oathkeeper proxy 時都會留下紀錄。

- **Nginx Gateway**：會記下完整網址，連 `?` 後面的查詢字串都會記，但不記 header。
- **Oathkeeper proxy**：會記下 header，但 `Authorization` 的值會換成下面這段遮蔽提示。

```text
Value is sensitive and has been redacted. To see the value set config key "log.leak_sensitive_values = true" or environment variable "LOG_LEAK_SENSITIVE_VALUES=true".
```

所以在我們的環境裡，token 放在 header，兩邊的 log 都看不到；放在網址上，Nginx 就會原封不動記下來，誰看得到 log，就能趁 token 還有效時拿去冒用使用者。

![如果用 EventSource 連線，token 只能放在網址上，Nginx 的存取紀錄會記下完整網址 GET /notify?token=…，token 跟著寫進 log；實際的做法是用 fetch 連線，token 放在 Authorization header，Nginx 只記下網址 GET /notify、不記 header，Oathkeeper proxy 記下 header 但 Authorization 的值被遮蔽，兩邊的 log 都沒有 token](https://res.cloudinary.com/dseg0uwc9/image/upload/v1796712405/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/fetch-sse-nginx/sse-scenario-header.png)

第一版我用 `fetch` 打這支 API，自己讀回應的 `ReadableStream`，一行一行把 `data:` 拆出來。要關掉連線時，用 `AbortController` 就好。

專案是 Angular 20，新舊寫法混著用，所以保留了 zone.js。在 zone.js 底下讀串流，每讀到一段資料都可能讓整個 App 重新檢查一次畫面要不要更新（變更偵測），就算讀到的只是心跳也一樣。我把連線放在 `runOutsideAngular` 裡跑，讀到資料時就不會觸發變更偵測，有新訊息要顯示時才更新畫面。

## 讓閒置的連線不被 Nginx 關掉

一開始後端沒有送心跳，沒有新訊息的時候，連線上完全沒有資料。那時前端也還沒處理重連，連線被 Nginx 關掉之後就再也收不到推播，只能重新整理頁面，所以我先補上斷線重連。這樣斷了至少連得回來，但連線為什麼會被關掉，還是要查清楚。

Nginx 判斷閒置看的是 `proxy_read_timeout`，它算的是多久沒收到後端的資料，不是整條連線開了多久。預設是 60 秒。假設我們的 Nginx Gateway 沒有另外調，只要後端 60 秒內送一點東西過來，連線就不會因為閒置被關掉。後端改成每 15 秒送一次 `event: heartbeat`，這個事件沒有內容，前端收到直接跳過。

![原本連上之後沒有新訊息，連線上沒有資料，最後被 Nginx 當成閒置連線關掉；改了之後每 15 秒送一次心跳，連線持續開著](https://res.cloudinary.com/dseg0uwc9/image/upload/v1796712406/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/fetch-sse-nginx/sse-scenario-idle.png)

同一層還要注意緩衝。Nginx 預設會先把後端回來的資料存進緩衝區，再轉給瀏覽器，推播訊息可能就卡在 Nginx，沒辦法馬上送到前端。假設我們的 Nginx Gateway 沒有設定 `proxy_buffering off`，就要靠後端處理。推播服務用的是 NestJS，它回 SSE 時會自動帶上 `X-Accel-Buffering: no`，Nginx 看到這個 header，就不會緩衝這個回應。我在測試環境量過，心跳每 15 秒準時送到瀏覽器，沒有卡住。如果你的後端不會自動帶這個 header，就要自己加，或在 Nginx 設定 `proxy_buffering off`。

> [Nginx 文件：ngx_http_proxy_module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)

## 重連時帶上有效的 token

補上重連之後，常常一重連就拿到 401。第一版的 token 只在一開始拿一次，存在記憶體裡，之後每次重連都拿這一顆。可是 token 過一段時間就會失效。假設我們的驗證服務只要有一個分頁換了新 token，就會馬上撤銷舊的那顆，失效得就更快了。

其他 API 都是透過 `HttpClient` 發的，被擋下來時，Angular 的 HTTP 攔截器會在背後換新 token 再重送。推播用的是 `fetch`，不經過 HttpClient，攔截器管不到，失效的 token 也就沒人幫它換。

我分兩步改。

1. **每次重連都重新讀目前存著的 token**：不再沿用推播自己記住的那顆。只要其他 API 換過 token，推播重連時就會讀到新的。可是如果這段時間使用者沒操作畫面，沒有 API 去換 token，存著的那顆可能已經過期，推播讀到的還是過期的 token。
2. **拿到 401 時自己換 token**：先看其他 API 是不是剛好已經換過了，換過就拿新的再連一次；沒有的話，推播自己換一次 token 再連。

專案裡的 token 都交給登入套件管，前面說的攔截器也是它提供的。換新 token 要用 refresh token。假設我們的驗證服務會輪替（rotate）refresh token，用過一次就換一顆新的給你，舊的馬上不能用。要是推播和其他 API 剛好同時拿同一顆 refresh token 去換，先到的換到了，後到的拿的是已經不能用的那顆，就會被拒絕，直接被當成登入失效。

所以同一個頁面裡，同一時間只能有一個地方在換 token。推播換 token 也是叫登入套件的同一個方法，大家同時要換，它只會去換一次，其他人等它換好，拿新的就好。這只管得到同一個分頁，使用者開好幾個分頁時，分頁之間一樣可能同時換 token。這是所有 API 都會遇到的問題，跟推播無關，這篇先不處理。

如果連換 token 都被拒絕，就代表登入已經失效了。登入套件會清掉 token 並通知我們，我們再跳出「登入已失效」的提示，把使用者帶回登入頁。

![原本其他 API 走 HttpClient，攔截器會在背後換新 token，推播用 fetch 不經過攔截器，斷線重連時帶著過期的 token，拿到 401；改了之後，斷線重連時先讀當下的 token，帶這個 token 連線，拿到 401 就換一次 token，最後連上](https://res.cloudinary.com/dseg0uwc9/image/upload/v1796712408/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/fetch-sse-nginx/sse-scenario-token.png)

推播自己換 token 之後，會遇到兩種結果。

- **換 token 被拒絕**：我們的驗證服務在 refresh token 不能用時會回 401，代表服務本身正常，是這個登入已經不能用了，例如使用者已經登出。這是我們驗證服務自己的規則，OAuth 2.0 規格裡，refresh token 無效時是回 400 加上 `invalid_grant`，接別的驗證服務時要看它回什麼。這時跳出「登入已失效」的提示，推播也不再重連。如果換 token 是遇到斷網或 5xx，登入套件不會當成登出，推播等一下再試。
- **換 token 成功，連線還是 401**：推播這條路上，驗證沒過會回 401，驗證服務一時連不上也會回 401，推播分不出是哪一種。要是這時就把人登出，驗證服務只是斷了幾秒，使用者也會被登出。所以推播不登出，等一下再重連。登入是不是真的失效，等使用者操作畫面、其他 API 去換 token 時就知道了，換 token 被拒絕，一樣會跳出「登入已失效」的提示。

也不是每次重連都要換 token。驗證服務如果出狀況一分鐘，推播每次重連拿到 401 就換一次，驗證服務會被多打好幾次，而且每換一次，其他分頁手上的舊 token 就失效一次。所以換過一次之後，只要還沒成功連上，再拿到 401 就不換了，跟一般斷線一樣，隔一段時間再重連。重連時一樣會讀當下的 token，其他 API 換過的話，就能用新的連上。

如果後端把這兩種 401 分開，驗證服務連不上時改回 503，前端就不用猜，當成一般的暫時錯誤重連就好。

> [RFC 6749 第 5.2 節：Error Response](https://www.rfc-editor.org/rfc/rfc6749.html#section-5.2)

## 搶在 Oathkeeper proxy 切斷之前結束連線

加了心跳之後，連線還是每 120 秒左右就斷一次。我在測試環境統計了 435 次斷線，有 340 次落在 115～125 秒。連線上一直有心跳還是會斷，可見這次卡住的不是多久沒資料，而是一條連線最多能開多久。

Nginx 的 log 寫著 `upstream prematurely closed connection`，upstream 是 Oathkeeper proxy，所以先斷的是 Nginx 後面那一層。Oathkeeper proxy 寫回應的時間有上限，由 `serve.proxy.timeout.write` 設定，預設是 120 秒。假設我們的 Oathkeeper proxy 沒有另外設定，一個請求從進來開始算，最多只有 120 秒能把回應寫完。推播的回應會一直寫下去，就算一直有心跳，時間一到還是被切掉。這跟 Nginx 的 `proxy_read_timeout` 不一樣，後者看的是多久沒資料，這個看的是請求開了多久，心跳不會讓它重新計時。

```yaml
serve:
  proxy:
    timeout:
      write: 120s
```

> [Oathkeeper 設定檔 schema](https://github.com/ory/oathkeeper/blob/master/spec/config.schema.json)

斷線本身不要緊，前端會自己重連。只是每斷一次就多一筆紅字，看起來像出了什麼錯。這跟瀏覽器到 Nginx Gateway 這段走 HTTP/2 有關。HTTP/2 在同一條連線上同時跑很多個請求，每個請求是一條 stream。Oathkeeper proxy 在回應還沒寫完時就把連線切掉，Nginx 沒辦法正常結束這個回應，就用 `RST_STREAM` 把這條 stream 異常中止，Chrome 印出的就是 `ERR_HTTP2_PROTOCOL_ERROR`，Nginx 也會留下錯誤紀錄。如果是後端自己把回應寫完，Nginx 會用帶 `END_STREAM` 標記的 frame 結束回應，代表正常結束，前端只會讀到「沒有資料了」，不會報錯。

所以我們改成讓推播服務主動結束。連線開到 100 秒時，推播服務自己把串流結束掉，搶在 Oathkeeper proxy 的 120 秒之前。前端讀到串流結束，就照平常的流程重連。改了之後，在測試環境就沒有再看到這筆紅字。

另一個做法是把 Oathkeeper proxy 的 write timeout 調長，讓連線開更久。不過這個設定是整個 proxy 共用的，其他 API 也會跟著變。每 100 秒主動結束一次，不用動 Gateway，代價是重連和重抓收件匣的次數變多，好處是每次重連都會重新檢查 token。要選哪一種，看你能不能改 Gateway 的設定，以及同時有多少條連線。

![原本連線上每 15 秒有一次心跳，到 120 秒時被 Oathkeeper proxy 切斷，Nginx 對瀏覽器送 RST_STREAM，Console 出現紅字 ERR_HTTP2_PROTOCOL_ERROR；改了之後推播服務在 100 秒時自己結束串流，Nginx 對瀏覽器送 END_STREAM，前端照常重連](https://res.cloudinary.com/dseg0uwc9/image/upload/v1796891006/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/fetch-sse-nginx/sse-scenario-120s.png)

## 判斷什麼時候重連、隔多久再連

推播斷掉的原因很多，網路不穩、伺服器重開、中間的 proxy 把連線關掉都有可能。可是用 `fetch` 讀串流時，斷線不一定會報錯。後端好好地把串流結束掉，前端只會讀到「沒有資料了」（`reader.read()` 回傳 `done: true`），如果只靠 `catch` 抓錯誤，這種斷線就漏掉了。所以我把斷線分成三種來看。

- **後端自己把串流結束掉**：前端讀到「沒有資料了」，不會報錯。這也算斷線，要重連。
- **連線被中途切斷**：例如網路斷了，或被 proxy 硬切掉。前端還在等下一段資料，結果等到的是錯誤，`reader.read()` 會丟出 `TypeError`，我在 Chrome 看到的是 `TypeError: network error`。這也是斷線，一樣重連。
- **前端自己把連線關掉**：登出、換使用者或離開頁面時，前端會呼叫 `AbortController.abort()` 把連線關掉，這時一樣會收到錯誤。不過這是自己關的，不用重連。

斷了也不能馬上重連。後端真的掛掉時，每個分頁都不停重連，會一起把後端打爆。所以我用指數退避（exponential backoff），重連失敗越多次，下一次就等越久。第一次等 1 秒，之後每次加倍，2 秒、4 秒、8 秒，最多等 30 秒。後端只是短暫出狀況的話，前幾次就連回來了；掛比較久的話，就會隔越來越久才重連一次，不會一直打過去。

只有退避還不夠。後端重啟或部署時，所有分頁會在同一刻斷線，接著大家都在 1 秒後、2 秒後、4 秒後一起重連，還是同時擠進來。我再加上隨機抖動（jitter），讓每次等的時間帶一點隨機。例如這次本來要等 4 秒，就改成在 2～4 秒之間隨便挑一個，每個分頁重連的時間就錯開了。

```ts
function reconnectDelayMs(failures: number): number {
  const base = Math.min(1_000 * 2 ** Math.max(0, failures - 1), 30_000);
  return base / 2 + Math.random() * (base / 2);
}
```

照這個寫法，第一次實際會等 0.5～1 秒，第二次 1～2 秒，到了上限之後是 15～30 秒。

等待時間什麼時候從 1 秒重新算，也要想清楚。如果每次斷線都重算，遇到後端一接受連線就馬上關掉，就會變成每秒重連一次。我的做法是連線要撐過 10 秒才算真的連上過，之後再斷線，等待時間才從 1 秒重新算。

也不是什麼錯誤都要重連。401 照前面講的方式處理，其他的只有 5xx、408、429 和網路錯誤才重連。403、404 通常不是重試就會好的錯誤，遇到就停止自動重連。

使用者切到別的頁籤時，Chrome 會把背景頁籤的計時器放慢，在背景待超過 5 分鐘，最慢可能一分鐘才跑一次，原本等 30 秒會拖得更久。正在等重連的時候，只要頁籤切回來，我就不等了，馬上重連。馬上重連前要先清掉原本在等的計時器，不然計時器時間到又會再連一次，同時開出兩條連線。

## 評估用 Last-Event-ID 補回斷線期間的訊息

推播服務只會送給當下連著的連線。從斷線到重連之間剛好有人發了公告或通知，推播服務找不到這條連線，這則就送不到了。

目前的做法是每次重連之後，前端重抓一次整個收件匣來補。可是推播服務每 100 秒就會結束一次連線，每個分頁大約每 100 秒就要多抓一次整份收件匣。如果同時開著 1,000 個分頁，每個分頁大約 100 秒重連一次，平均每秒就多出大約 10 次重連和 10 次收件匣請求，而且大部分都補不到新東西。

SSE 規格本來就有處理這件事的設計。後端每送一則事件都加上一行 `id:`，前端記住最後收到的 id，重連時放進 `Last-Event-ID` header，後端就知道前端收到哪裡。

```text
id: 0193a5c2-...
data: {"messageId":"0193a5c2-...","interactionType":"notification"}
```

實際送出時，每則事件最後都要多一個空行，前端看到空行才會把這則事件交出來，後面的範例也一樣。

瀏覽器內建的 `EventSource` 重連時會自動帶上 `Last-Event-ID`，用 `fetch` 自己接的話，就要自己記住最後一個 id，重連時放進 header。

不過 `Last-Event-ID` 只是告訴後端前端收到哪裡，把漏掉的事件找出來再補送，要後端自己做。我們的推播服務收到事件送完就丟，沒有存下來，所以光是前端帶上這個 header，什麼也補不回來。要支援的話，推播服務要先把事件存起來，補送時也要確認這些事件是這個使用者收得到的，因為 `Last-Event-ID` 是前端送的值，使用者可以自己改。在那之前，重連後還是重抓收件匣。

> [HTML Living Standard：Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)

## 比較自己解析串流和現成的套件

自己解析串流要顧的細節不少。一則事件的 `data:` 可能分成好幾行，之後要用 `Last-Event-ID` 的話，`id:` 也要自己記。所以我去找能傳自己的 `fetch` 進去的套件，header 由我帶，解析交給套件，找到三個。

- `@microsoft/fetch-event-source`
- eventsource
- eventsource-client

三個最大的差別在斷線之後怎麼處理。下面把它們跟自己寫的版本放在一起，一項一項對照重連時要處理的事。

| | 自己寫 | fetch-event-source | eventsource | eventsource-client |
| --- | --- | --- | --- | --- |
| 串流結束會重連嗎？ | 會 | 要在 `onclose` 丟錯誤 | 會 | 會 |
| 重連前等多久？ | 退避加隨機抖動 | 自己決定，預設 1 秒 | 固定 3 秒 | 固定 2 秒 |
| 會照 `retry:` 等嗎？ | 要自己解析 | 會 | 會 | 會 |
| 拿到 401、403 呢？ | 自己決定 | 自己在 `onopen` 檢查 | 停止，5xx 也停 | 照目前的間隔重連 |
| 會帶 `Last-Event-ID` 嗎？ | 要自己帶 | 會 | 會 | 會 |
| 切到背景頁籤呢？ | 等重連時切回來就馬上連 | 預設先斷線，切回來再連 | 不處理 | 不處理 |
| 最近一次發版 | － | 2021 年 4 月 | 2026 年 12 月 | 2025 年 9 月 |
| 過去一年發版幾次 | － | 0 次 | 10 次 | 0 次 |
| 每週下載量 | － | 約 514 萬 | 約 1.16 億 | 約 51 萬 |

表格裡的 fetch-event-source 是 `@microsoft/fetch-event-source`。發版和下載量是 2026 年 12 月初在 npm 上查的，下載量取 11/29～12/5 這一週。

「固定 3 秒」「固定 2 秒」是後端沒送 `retry:` 時的預設值。`retry:` 也是 SSE 規格裡的欄位，跟 `id:`、`data:` 一樣寫在串流裡，用來告訴前端斷線後要等多久再連，單位是毫秒。

```text
retry: 5000
id: 0193a5c2-...
data: {"messageId":"0193a5c2-...","interactionType":"notification"}
```

像上面這樣送，照 `retry:` 等的話，斷線後就會等 5 秒再連。重連還是前端自己動手，後端只是先跟前端講好：「斷了的話，等 5 秒再來。」

不過 `retry:` 只能趁連線還通的時候送。後端整個掛掉，或一開始就連不上，前端收不到新的秒數。如果只照 `retry:` 等，就只能照上次講好的秒數一直重試（從沒收到就用預設值），沒辦法失敗越多次等越久，也沒辦法讓每個分頁錯開時間重連。

三個套件裡，只有 fetch-event-source 讓前端自己決定要等多久。斷線時它會呼叫 `onerror`，在裡面回傳這次要等幾毫秒就好，沒回傳才照 `retry:`。eventsource 照瀏覽器 `EventSource` 的規格做，規格沒有讓前端程式改等待時間，只有後端能用 `retry:` 調整。eventsource-client 也只能等 `retry:`，README 雖然把「自己設定重連方式」列成功能，但這項還在待辦清單裡。

> [@microsoft/fetch-event-source - npm](https://www.npmjs.com/package/@microsoft/fetch-event-source)

> [eventsource - npm](https://www.npmjs.com/package/eventsource)

> [eventsource-client - npm](https://www.npmjs.com/package/eventsource-client)

所以三個都沒有現成的退避和隨機抖動。fetch-event-source 可以自己寫退避，可是 2021 年之後就沒再發版。

我本來想先試 eventsource，它還在持續更新，遇到 401 也會停下來。看了原始碼才發現，它不只遇到 401 會停，只要回應不是 200 就關掉連線、不再重連，503 也一樣。推播服務部署時只要回一次 503，推播就停了，使用者要重新整理頁面才會恢復。

要用它，就要在外面再包一層，自己處理這三件事。

- **連線被關掉時**：看狀態碼，401 就換 token，5xx 就照退避等一下，再自己 new 一個 `EventSource`。
- **它自己要重連時**：沒收到 `retry:` 時它只會等 3 秒。想照退避的秒數等，就要先把它關掉，再自己 new 一個。
- **自己 new 的連線**：不記得上一條收到的 id，`Last-Event-ID` 要自己記、自己放進 header。

包到最後，重連幾乎都是自己寫的，套件只剩下解析串流，還要另外寫程式繞過它內建的重連。

我想交給套件的只有解析。eventsource 本身就是用同一個作者的 eventsource-parser 解析串流。這個套件只做解析，把讀到的文字丟給它，它把事件拆好交給你，不發請求，也不管重連。

| | eventsource | eventsource-parser |
| --- | --- | --- |
| 誰發請求？ | 套件，可以傳自己的 `fetch` 進去 | 自己的 `fetch` |
| 誰解析 `data:`、`id:`、`retry:`？ | 套件 | 套件 |
| 斷線後要不要重連、等多久？ | 套件決定 | 自己決定 |
| 誰帶 `Last-Event-ID`？ | 套件自動帶 | 自己記、自己帶 |

所以重連、退避、換 token 都照原本自己寫的，只把讀串流的那段換掉。

```ts
import { EventSourceParserStream } from 'eventsource-parser/stream';

const reader = response.body
  .pipeThrough(new TextDecoderStream())
  .pipeThrough(new EventSourceParserStream())
  .getReader();

for (;;) {
  const { done, value } = await reader.read();
  // 後端結束串流，交給外面的迴圈重連
  if (done) return;
  if (value.event === 'heartbeat') continue;
  if (value.id !== undefined) lastEventId = value.id;
  onMessage(JSON.parse(value.data));
}
```

讀到的 `value` 已經拆成 `event`、`id`、`data`，分成好幾行的 `data:` 也接好了。原本自己切空行、拆 `data:` 的程式都可以刪掉。沒有 `data:` 的心跳，parser 會直接略過、不交出來；如果心跳有帶內容，就看事件名稱跳過。

不過只換解析的話，使用者感受不到差別。推播現在只送單行 JSON 和心跳，自己寫的解析都處理得了，換了反而多一個依賴要審查、要升版。真正用得上它的是 Last-Event-ID，每則事件的 `id:` 都要記下來，這時候再自己解析就不划算了。所以我打算等後端能用事件 id 查回漏掉的事件，再跟 Last-Event-ID 一起換。

> [eventsource-parser - npm](https://www.npmjs.com/package/eventsource-parser)

## 確認連上之後 token 失效會怎樣

前面處理的都是重連那一刻的 token。後來我想到，如果是連上之後 token 才失效呢？

token 失效有兩種。

- **自然過期**：時間到了，token 就不能用了。
- **被撤銷**：使用者登出，或其他分頁換了新 token，手上這顆就會被撤銷。使用者常常一次開好幾個分頁，所以這種情況很常見。

一般的 API 每發一次請求，Oathkeeper proxy 就檢查一次 token，token 失效了，下一個請求就會被擋下來。推播只在連上的那一刻發一次請求，之後都是後端從這條連線把資料推過來，沒有新的請求，Oathkeeper proxy 也就沒機會再檢查。推播服務也一樣，只在連上時看一次 token，之後送訊息就不再看了。

我在測試環境試了兩次，一次是在 token 快到期時連上，等它自然過期；一次是開著推播直接登出。兩次結果一樣。

- **拿這顆 token 發新的請求**：打一般的 API 馬上拿到 401，重新連推播也是 401。
- **已經開著的那條連線**：完全沒受影響，每 15 秒照樣收到心跳，一直到連線結束才停。

所以 token 失效之後，推播還是收得到。好在推播只送 messageId 和訊息類型，不送內容，訊息本身不會從這條連線送出去。不過有沒有新訊息、什麼時候來的，還是看得出來。前端收到後，要先拿 messageId 去訊息中心把內容抓回來，才會跳提示、放進收件匣，抓不到就直接略過這則。抓內容走的是一般的 API，Oathkeeper proxy 會再檢查一次 token。token 失效的話，攔截器會先換新 token 再重送，抓不抓得到，就看是哪一種失效。

- **token 過期，或被別的分頁換掉**：抓內容時換得到新 token，內容抓得到，通知照常跳出來。
- **使用者已經登出**：其他還開著的分頁一樣收得到 messageId，但抓內容時換 token 被拒絕，內容抓不到，不會跳通知，也不會放進收件匣，接著跳出「登入已失效」的提示，推播也不再重連。

![token 在連線途中失效：9:59:50 連上，10:00 token 過期或使用者登出，連線還開著，沒有人檢查 token，10:01 推播照樣送出 messageId；前端拿 messageId 走一般 API 抓內容，會重新檢查 token，過期就先換新 token 再抓，已經登出就換不到、不顯示這則訊息，並跳出「登入已失效」；連線結束後，過期的情況帶新 token 重連，登出的情況不再重連](https://res.cloudinary.com/dseg0uwc9/image/upload/v1796891008/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/fetch-sse-nginx/sse-scenario-expiry.png)

從 token 失效到這條連線結束，這段空窗最多 100 秒左右。推播服務在 100 秒時就會主動結束連線，重連時會重新檢查 token。

如果之後想讓連線一直開著，就不能只靠重連來檢查 token。推播服務可以在連上時記下 token 什麼時候到期，時間一到就自己結束串流，讓前端帶新 token 重連。不過這只擋得住自然過期，登出或換 token 這種撤銷，推播服務不會知道，還是要等連線結束才會發現。想要一登出就斷線，就要驗證服務在撤銷時發出事件，推播服務收到後找出這個使用者的連線關掉。

## 總結

如果你也要讓 SSE 經過 Nginx 或 Oathkeeper 這類驗證 proxy，上線前可以先檢查這幾件事。

- **Nginx 閒置逾時**：連線太久沒資料，Nginx 會把它關掉，看的是 `proxy_read_timeout`，預設 60 秒。後端送心跳的間隔要比它短，中間如果還有別層 proxy，要比最短的那一層還短。
- **Nginx 緩衝**：回應要帶 `X-Accel-Buffering: no`，或在 Nginx 設 `proxy_buffering off`，不然訊息可能卡在 Nginx。打開 DevTools 的 Network，看心跳有沒有準時送到。
- **Angular 的攔截器管不到 fetch**：Angular 的 HTTP 攔截器只會攔 `HttpClient` 發出的請求，自己用 `fetch` 發的不會經過它，token 過期了也沒人幫你換。所以推播每次重連都要重新讀當下的 token，拿到 401 時自己換一次再連。
- **Oathkeeper proxy 回應時間上限**：一個回應最多能寫多久，看的是 `serve.proxy.timeout.write`，預設 120 秒。開著推播什麼都不做，看幾秒後斷線，如果每次都斷在差不多的秒數，Console 還跳出 `ERR_HTTP2_PROTOCOL_ERROR`，就是有一層在切連線，讓後端在那之前自己結束串流就好。
