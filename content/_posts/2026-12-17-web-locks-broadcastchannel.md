---
title: "微前端的跨分頁溝通：用 Web Locks 和 BroadcastChannel 換 refresh token"
date: 2026-12-17 11:55:44
tags:
  - 微前端
  - Web Locks
  - BroadcastChannel
  - SharedWorker
  - CloudEvents
categories:
  - 前端開發
ogCover: true
description: "多個分頁同時拿同一顆 refresh token 去換，被驗證服務當成外洩而一起登出。這篇記錄我怎麼用 Web Locks 讓分頁排隊換 token、用 BroadcastChannel 把新 token 分給其他分頁、評估 SharedWorker 的取捨，以及跨應用怎麼統一名稱和訊息格式，把兩個 API 包成共用的介面。"
---

![分頁 A 拿到 navigator.locks 的鎖，帶 refresh token 去驗證服務換 token，分頁 B、C 排隊等鎖，換好的 token 用 BroadcastChannel 分給 B、C](https://res.cloudinary.com/dseg0uwc9/image/upload/f_auto,q_auto,w_1200,h_630,c_fill/v1797479720/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/web-locks-cover-dark.png)

我們發現，使用者一口氣開了幾個分頁之後，所有分頁都會被登出，只能重新登入。下面是我查這個問題的紀錄。

假設我們的前端是微前端架構，主應用管登入、選單和版面，各功能是獨立的子應用，各自一個 repo、各自部署，使用者點到哪個功能才載入哪個。子應用雖然分開部署，使用者用起來還是同一個系統，常常一次開好幾個分頁。

![子應用 X、Y、Z 各自一個 repo、各自部署，使用者點到子應用 Y 的功能，主應用才把 Y 載入進來](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479637/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/mf-architecture.png)

## 確認子應用和分頁之間會不會互搶 token

我先確認同一個分頁裡的子應用會不會互搶 token。假設登入套件在 Module Federation 的共用設定裡設成 `singleton`，同一個分頁裡的子應用就會共用一份套件、一套攔截器和同一份 token。不論是哪一個子應用的 API 遇到 401，攔截器換好 token 之後，其他子應用也可以拿得到。

可是 `singleton` 只管得到同一個分頁。使用者另開一個分頁，就是另一個 JavaScript 環境，會再載入一份登入套件。原本的登入套件沒有跨分頁協調，兩個分頁各換各的 token，誰也不知道對方正在換。

![一個瀏覽器裡有兩個分頁，分頁 1 的主應用、子應用 X、子應用 Y 共用一份登入套件，分頁 2 的主應用和子應用 Z 用另一份登入套件，兩個分頁各換各的 token，彼此不知道](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479638/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/mf-scope.png)

## 找出多個分頁一起被登出的原因

> [RFC 9700 OAuth 2.0 Security Best Current Practice - Refresh Token Protection](https://www.rfc-editor.org/rfc/rfc9700#name-refresh-token-protection)

我先回頭看驗證服務怎麼換 token。access token 是打 API 時帶的憑證，效期很短，過期就拿 refresh token 換新的。refresh token 效期比較長，被偷走的話，對方可以趁它還沒過期，一直拿它換 access token 冒充使用者，這叫重放攻擊（replay attack）。

假設驗證服務為了防這種攻擊，會輪替（rotate）refresh token，每次換 token 都發一顆新的，舊的就作廢。驗證服務看到舊的又被拿來換，分不出是使用者還是攻擊者，就當成外洩，把整串 refresh token 都作廢。

![沒有輪替時，攻擊者偷到 refresh token，拿它換到新的 access token，過一陣子再拿同一顆去換，還沒過期就一直換得到，冒充使用者；有輪替時，使用者換 token 後舊的 refresh token 作廢，攻擊者拿舊的去換，驗證服務發現舊的被重複使用，整串 refresh token 作廢](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479642/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/replay-attack.png)

假設我們的 refresh token 放在 HttpOnly cookie，所有分頁共用。access token 則各自留在分頁的記憶體。原本的登入套件遇到下面兩種情況就會換 token。

1. 開新分頁或重新整理，記憶體裡還沒有 access token。
2. 打 API 拿到 401，攔截器去換，換好再重送。

分頁之間不會互相協調。只要連開幾個新分頁，或幾個分頁剛好一起拿到 401，就可能同時帶著同一顆 refresh token 去換。

我在測試環境重現了一次。先登入，開 10 個分頁放進同一個分頁群組，再另外開一個分頁，一樣是登入狀態。接著把分頁群組關掉，在另外那個分頁按下「登出」按鈕，這次登入就失效了，cookie 裡的 refresh token 也不能再用。然後重新登入，拿到一顆新的 refresh token，接著一次打開分頁群組。10 個分頁同時重新載入，記憶體裡都沒有 access token，就同時帶著這顆新的 refresh token 去換，結果全部被導回登入頁。

下面這張圖用兩個分頁同時拿到 401 來畫，跟重新載入一樣，都是帶著同一顆 refresh token 去換。

![分頁 A 和分頁 B 的 access token 同時過期，都拿到 401，帶著同一顆 refresh token 去換。分頁 A 換到新的 refresh token，分頁 B 被拒絕，驗證服務當成外洩，把整串 refresh token 作廢，分頁 A 剛換到的新 refresh token 也跟著作廢，所有分頁都被登出](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479640/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/refresh-race.png)

## 讓分頁排隊換 token，換好分給其他分頁

> [Web Locks API - MDN](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API)

> [BroadcastChannel - MDN](https://developer.mozilla.org/en-US/docs/Web/API/BroadcastChannel)

新版登入套件用了 Web Locks 和 BroadcastChannel。BroadcastChannel 只會在同源、同一個儲存分區，而且用同一個名稱開頻道的分頁或 worker 之間傳送。

下面的圖和說明把 access token 簡稱 AT、refresh token 簡稱 RT，後面的數字是第幾顆。假設三個分頁都帶著 AT1 打 API，也都拿到 401。換到的新 access token 是 AT2，新的 refresh token 是 RT2，會寫進共用的 cookie。

![分頁 A、B、C 都帶 AT1 打 API，收到 401。分頁 A 拿到鎖，換到 AT2，cookie 更新成 RT2，B、C 排隊等鎖。A 用 BroadcastChannel 把 AT2 廣播給 B、C，放鎖後用 AT2 重送請求。B 拿到鎖時手上已經是 AT2，直接用 AT2，放鎖後重送，接著 C 也一樣](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479635/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/lock-broadcast.png)

1. **三個分頁都去拿鎖**：換 token 之前，先拿同一把鎖，一次只有一個分頁拿得到。
2. **A 先拿到鎖**：A 帶著 cookie 裡的 refresh token 去換，B、C 在後面排隊。
3. **A 廣播 AT2**：A 換好之後，用 BroadcastChannel 廣播 AT2，然後放鎖。
4. **B、C 輪流拿到鎖**：B 拿到鎖時，手上已經是 AT2，跟剛才收到 401 的那支請求帶的 AT1 不一樣，就知道有人換過了，直接拿 AT2 重送，不用再換。C 也一樣。

開新分頁時記憶體裡沒有 access token，一樣要先拿這把鎖，所以像重現實驗那樣一次打開 10 個分頁，也會一個一個排隊。輪到它時如果已經收到新的 access token，就直接用。

廣播送出去之後，對方不一定馬上收到。B 拿到鎖時如果還沒收到 AT2，就會再換一次。A 換 token 的回應已經讓瀏覽器把 cookie 更新成 RT2，B 拿到鎖才送出請求，用的就是 RT2，換到 AT3 和 RT3。RT2 只用過這一次，不會被當成外洩。B 換好也會廣播 AT3，A 收到後換上。

![分頁 A、B 都帶 AT1 打 API，收到 401。A 拿到鎖，用 RT1 換到 AT2，cookie 更新成 RT2，接著廣播 AT2、放鎖，用 AT2 重送請求。廣播晚到，B 拿到鎖時手上還是 AT1，就用 RT2 換到 AT3，cookie 更新成 RT3。B 把 AT3 廣播給 A，A 收到後換上，B 放鎖後用 AT3 重送請求。這時 B 才收到 AT2，AT2 比 AT3 舊，就丟掉](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479634/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/lock-broadcast-late.png)

假設驗證服務每次換 token，都會讓同一串之前的 access token 失效。B 換到 AT3 後，AT2 就不能用了，所以晚到的 AT2 不能拿來蓋掉 AT3。新版套件換到 token 時，會記下收到回應的時間，跟著 token 一起廣播，收到比手上舊的就丟掉，下面程式裡的 `issuedAt` 就是這個時間。這個時間只用來比先後，不是 token 本身的簽發時間。兩次時間剛好一樣，或電腦的時間被往回調時，還是可能判斷錯。要嚴格保證先後，就要改用驗證服務提供的序號。

所以廣播是讓大家盡量同步最新的一顆，沒跟上的分頁頂多多換一次；讓分頁不會撞在一起的是 Web Locks。

```ts
// 分頁啟動時執行一次
const channel = new BroadcastChannel('auth');

channel.onmessage = ({ data }) => {
  // 比手上舊的就丟掉，免得晚到的 AT2 蓋掉 AT3
  if (data.type === 'token' && data.issuedAt > issuedAt) {
    accessToken = data.accessToken;
    issuedAt = data.issuedAt;
  }
};

// 收到 401 才執行，tokenUsedForRequest 是那支請求送出時帶的 access token
const token = await navigator.locks.request('token-refresh', async () => {
  if (accessToken && accessToken !== tokenUsedForRequest) {
    return accessToken; // 已經換過了
  }
  accessToken = await refreshToken();
  issuedAt = Date.now();
  channel.postMessage({ type: 'token', accessToken, issuedAt });
  return accessToken;
});
return retryRequest(token);
```

換 token 不管成功還是失敗，callback 回傳的 Promise 一結束，瀏覽器就會放鎖。拿著鎖的分頁被關掉，鎖也會跟著放掉。登入套件換 token 的請求逾時設成 30 秒，逾時就取消、當成失敗，callback 結束後鎖也就放掉。這樣就算驗證服務一直沒回應，後面排隊的分頁也不會一直等下去。

不過逾時不代表驗證服務沒換。假設分頁 A 帶著 RT1 去換，驗證服務已經換出 RT2、把 RT1 作廢，但回應過了 30 秒還沒回到瀏覽器。A 取消請求後，就收不到這個回應，cookie 裡還是 RT1。下一個拿到鎖的分頁帶著 RT1 去換，驗證服務看到用過的 RT1 又被拿來換，就會當成外洩。後面評估的 SharedWorker 也一樣會遇到。

## 評估把換 token 交給 SharedWorker

> [SharedWorker - MDN](https://developer.mozilla.org/en-US/docs/Web/API/SharedWorker)

我也想過把換 token 交給 SharedWorker。SharedWorker 是同源分頁可以共用的背景程式，分頁用同一個腳本網址和名稱建立 SharedWorker，連到的就是同一個 worker。

### 把 access token 和換 token 集中到 SharedWorker

> [Comlink - GitHub](https://github.com/GoogleChromeLabs/comlink)

現在的做法是每個分頁各存一份 access token，用 Web Locks 決定誰來換，再用 BroadcastChannel 同步結果。改用 SharedWorker 的話，由 worker 保管 access token、負責換 token，分頁要用就跟它拿。refresh token 還是在 cookie 裡。

![左邊是 Web Locks 加 BroadcastChannel，分頁 A、B 各存一份 access token，換 token 前都先拿同一把鎖，換好用廣播同步。右邊是 SharedWorker，分頁 A、B 都連到同一個 SharedWorker，由它保管 access token、去找驗證服務換 token](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479645/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/sw-runtime.png)

worker 只有一個，但換 token 要等網路回應，等的時候還是會收到其他分頁的請求。所以 worker 要記住正在進行的那次換 token，同時進來的請求都等同一個結果，這種做法常叫 Single Flight。

```ts
// SharedWorker 裡（簡化過，沒有登入、登出和錯誤處理）
let accessToken: string | null = null;
let refreshing: Promise<string> | null = null;

function refresh(tokenUsedForRequest: string | null): Promise<string> {
  if (refreshing) return refreshing; // 正在換，等同一個結果
  if (accessToken && accessToken !== tokenUsedForRequest) {
    return Promise.resolve(accessToken); // 已經換過了
  }
  refreshing = requestNewToken()
    .then((token) => (accessToken = token))
    .finally(() => (refreshing = null));
  return refreshing;
}
```

分頁和 worker 之間靠 MessagePort 傳訊息，請求和回覆要自己配對。用 Comlink 可以把它包成一般的非同步函式來呼叫。

交給 worker 之後，大家都跟同一個 worker 拿 token，就不會再遇到廣播晚到、多換一次的情況。不過有三個地方會跟著改變。

- **平常拿 access token**：現在分頁直接從自己的記憶體拿。改成 SharedWorker 之後，每次都要送訊息問 worker，等它回覆才拿得到。
- **新開分頁**：現在新分頁要先排隊拿鎖，輪到它時還沒有能用的 access token，才自己去換。改成 SharedWorker 之後，直接跟 worker 要現成的，要換也是 worker 去換。
- **當掉**：現在分頁當掉，瀏覽器會把它拿著的鎖放掉，其他分頁接著拿就好。改成 SharedWorker 之後，worker 一當掉，連著它的分頁都要重新連一次，才拿得到 access token。

worker 裡也不能用 `window`、`document`、`localStorage`，不能操作路由。登入失效要導回登入頁時，還是要通知各分頁自己處理。

### 處理部署後新舊版同時開著的情況

不管選哪一種做法，部署新版之後，都會有一段時間新舊版的分頁同時開著，兩版送的訊息要彼此讀得懂。例如新版把 token 改放在 `data.accessToken`，舊版還放在最外層的 `accessToken`，新版只看 `data` 就拿不到舊版換到的 token。兩版就算都會排隊，新版分頁輪到時還是只能自己再換一次。

SharedWorker 多出來的問題，是新舊版可能連到不同的 SharedWorker。打包出來的檔名通常帶著內容的雜湊值，worker 的程式一改，腳本網址就會換。部署之後新開的分頁連到新的，還沒重新整理的分頁還連著舊的。兩個 SharedWorker 如果同時換 token，就會帶著 cookie 裡同一顆 refresh token 去換，又回到一開始搶著換的情況。

Web Locks 和 BroadcastChannel 就沒有這個問題。瀏覽器是看名稱來對應，跟程式是從哪個檔案載入的無關。新舊版只要都用了 Web Locks 和 BroadcastChannel，名稱也對得上，就還是會一起排隊，也收得到彼此的廣播。

![部署新版後，舊版分頁 A 和新版分頁 B 同時開著。用 Web Locks 和 BroadcastChannel 時，兩個分頁用名稱對應，還是同一把鎖、同一個頻道，換 token 一次一個。用沒加鎖的 SharedWorker 時，兩個分頁的腳本網址不同，連到兩個 SharedWorker，可能同時帶著同一顆 refresh token 去換](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479644/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/sw-deploy-split.png)

把腳本放在固定網址，新舊版的分頁就會連到同一個 SharedWorker。不過伺服器上的腳本換成新版之後，新開的分頁還是會連到正在跑的舊版 SharedWorker，要等舊的關掉、下次重新建立才會跑新版。這段期間新版分頁呼叫舊版沒有的功能，就會失敗，所以新舊版的呼叫方式也要相容。

另一個做法是 SharedWorker 裡面也用 Web Locks，換 token 前先拿同一把鎖，換完才放。就算部署後同時有兩個 SharedWorker，換 token 一樣要排隊，不會撞在一起。只是兩個 SharedWorker 之間的 access token 還是要靠廣播同步，晚收到的也可能多換一次，跟只用 Web Locks 和 BroadcastChannel 的情況差不多。

![部署新版後同時有兩個 SharedWorker，舊版分頁 A 連到舊的，新版分頁 B 連到新的。兩個 SharedWorker 輪流拿同一把鎖，拿到才送出換 token 的請求，換到的 access token 再用廣播同步給對方](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479647/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/sw-with-lock.png)

舊版分頁如果本來就有版本檢查，發現不相容時可以請使用者重新整理，縮短新舊版並存的時間，但沒辦法讓並存完全消失。

只處理換 token 的話，各分頁要同步的只有 access token，用 Web Locks 和 BroadcastChannel 就夠了，不用另外管 SharedWorker 的版本和生命週期。

## 跨應用先約定好名稱和訊息格式

> [Communication Between Micro Frontends](https://dev.to/florianrappl/communication-between-micro-frontends-41fe)

換 token 的 Web Locks key 和頻道名稱都定義在登入套件裡，子應用不用自己取名，也就不會對不上。可是要跨分頁處理的事情不會只有 token，像通知已讀、跨應用的即時通知，也都可能用到 Web Locks 和 BroadcastChannel。這些功能如果由各專案自己寫，名稱和格式就容易各寫各的。

假設你在團隊裡看到好幾個專案都用了 BroadcastChannel，名稱的前綴各不相同，廣播的版本欄位有的叫 `protocolVersion`，有的叫 `version`，有的沒帶。這樣名稱可能撞在一起，接收端也分不出收到的是哪一版的格式。

微前端之間溝通，最重要的是低耦合，也就是不要直接呼叫彼此，其中一個改了名稱或沒載入，另一個才不會跟著壞掉。放到換 token 上，登入套件換好 token 就廣播出去，不用知道有哪些子應用在聽。子應用照約定的格式讀訊息，也不用管 token 是怎麼換的。兩邊要先對齊的，就是名稱和訊息格式。

### 統一 Web Locks key 和 BroadcastChannel 的命名

命名先選一套說得通的規則，例如「功能.用途」。換 token 的 Web Locks key 用 `auth.token-refresh`，同步 token 的 BroadcastChannel 用 `auth.token-sync`。

前面用的是 `token-refresh` 和 `auth`。另一個功能如果也用 `token-refresh` 當 Web Locks key，就會跟換 token 的程式排在同一個隊伍裡，互相等對方放鎖。如果它也在聽 `auth`，就會收到登入套件送出的 access token。

已經上線的名稱就先沿用。直接改 Web Locks key，新舊分頁會各自換 token。直接改 BroadcastChannel 名稱，兩邊就收不到彼此的廣播。

### 約定廣播的訊息格式

> [CloudEvents 規格](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md#required-attributes)

廣播要帶哪些欄位，由送出和接收的程式一起約定。與其自己想欄位名稱，可以直接照 CloudEvents 的格式寫。CloudEvents 是描述事件的共通格式，每個事件都要帶 `specversion`、`id`、`source` 和 `type`，記下規格版本、識別碼、來源和類型，事件本身的內容放在 `data`。同一個 `source` 送出的事件，`id` 不能重複。換 token 的廣播照這個格式寫，會像這樣。

```ts
type TokenMessage = {
  specversion: '1.0';         // CloudEvents 規格版本，固定是 1.0
  id: string;                 // 每則訊息一個新的識別碼
  source: string;             // 哪個分頁送的，例如 /tabs/tab-a
  type: 'auth.token-updated'; // 什麼訊息
  data: {
    accessToken: string;
    issuedAt: number;         // 比先後用，舊的丟掉
  };
};
```

每個分頁啟動時用 `crypto.randomUUID()` 產生自己的識別碼，組成像 `/tabs/<識別碼>` 這樣的 `source`，只放在記憶體裡。不要存進 sessionStorage，複製分頁時 sessionStorage 也會跟著被複製，兩個分頁就會用同一個 `source`。

每發一則新訊息就配一個新的 `id`，重送時沿用原本的 `source` 和 `id`。收到後，先檢查 `specversion`、`type` 和 `data` 的欄位。接收端會記下處理過的 `source` 和 `id`，同一組又收到一次，就是同一則訊息送了兩次，直接略過。第一次收到的訊息，才用 `data.issuedAt` 判斷要不要更新 token。

只要能用同一個名稱開頻道，其他程式也看得到 `data`。所以一般功能的廣播，`data` 只放識別資料，像通知已讀只傳通知的 `notificationId`，要看內容再去查。換 token 是例外，其他分頁本來就需要新的 access token 才能繼續送請求，所以登入套件會把它放進廣播。

![一則照 CloudEvents 格式寫的 TokenMessage 分成兩層。上層是描述事件的 Context Attributes，specversion 是 CloudEvents 規格版本 1.0，id 是這則訊息的識別碼 event-001，source 是哪個分頁送的 /tabs/tab-a，type 是什麼訊息 auth.token-updated。下層是事件內容 data，accessToken 是新的 access token AT2，issuedAt 是收到回應的時間。接收端用 source 和 id 判斷是不是重複收到，用 type 確認看得懂，格式不相容時改成 auth.token-updated.v2，用 issuedAt 決定要不要換上，比手上舊就丟掉](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479628/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/cloudevents-format.png)

### 讓新舊版都讀得懂廣播

> [CloudEvents 入門文件：Versioning of CloudEvents](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/primer.md#versioning-of-cloudevents)

前面的程式只認得 `type: 'token'`，換成新格式時不能一次換掉。先讓新版兩種格式都收得下，送出時還是用舊的 `{ type: 'token', accessToken, issuedAt }`。等所有分頁都看得懂新格式，也確定新開的分頁不會再載入只認舊格式的版本，再改送 `auth.token-updated`。

訊息裡的 `specversion` 一直都是 `'1.0'`，它說的是這則訊息照 CloudEvents 1.0 的規格寫，跟我們自己的格式改過幾次無關。我們的格式版本要另外記，CloudEvents 的入門文件建議直接寫在 `type` 裡。

要不要換 `type`，看舊版分頁還讀不讀得懂。只是在 `data` 多加一個可以不帶的欄位，舊版用不到會直接略過，`type` 維持 `auth.token-updated` 就好。如果新加的欄位一定要有，或是原本的欄位改了意思，新舊版就會讀錯對方的訊息，這時候改成 `auth.token-updated.v2`。舊版不認得 `.v2`，所以新版要把新舊兩種一起送一段時間，等開著的分頁都換成新版，再停掉舊的。

### 把 Web Locks 和廣播包成共用的介面

一個 `BroadcastChannel` 物件用 `postMessage()` 送出訊息，其他同名的 `BroadcastChannel` 物件都會收到 `message` 事件，不管是在別的分頁，還是同一個分頁裡另外建立的。只有送出的那個物件自己收不到。送出的一方不用知道有誰在聽，聽的一方只要用同一個名稱建立頻道就收得到，這種做法叫發布和訂閱（pub/sub）。訊息的類型和格式瀏覽器不管，由使用的程式自己決定。

其他功能要跨分頁同步時，例如下面這兩種，子應用如果直接用 BroadcastChannel，就要自己建立頻道、檢查格式、判斷類型、處理新舊版，不用時還要把頻道關掉。

- **通知已讀**：頻道 `notification.sync`，類型 `notification.read`
- **語系切換**：頻道 `settings.sync`，類型 `settings.locale-changed`

同樣的邏輯每個子應用寫一份，寫法也會越來越不一致。可以把這些邏輯抽成一個共用 API，測試時也能換成假的。現在每個子應用自己取 Web Locks key、自己開 BroadcastChannel，子應用又分散在不同 repo，要確認有沒有撞名就得每個 repo 都搜一遍。抽出來之後，名稱和訊息類型都可以定義在共用的這一層。

![左邊是各子應用自己處理，分頁 A 裡的子應用 X、子應用 Y、子應用 Z 各自建立頻道、檢查格式、判斷類型、處理新舊版，再各自接到 BroadcastChannel，傳到分頁 B、C 的子應用，同樣的邏輯寫了三份，也看不出誰用了哪個名稱。右邊是共用 event bus，分頁 A 裡的子應用 X、子應用 Y、子應用 Z 都透過 emit 和 on 使用同一份共用的通訊套件，頻道名稱（notification.sync、settings.sync）以及建立頻道、檢查格式、判斷類型、處理新舊版、分派給訂閱者都在這一層。通訊套件透過 BroadcastChannel 傳到分頁 B、C 的通訊套件。邏輯只寫一份，名稱集中定義在一個地方](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479625/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/bus-before-after.png)

下面用 BroadcastChannel 包一個 event bus。子應用只要用 `emit` 發布、用 `on` 訂閱，建立頻道和分派訊息都交給這一層。

```ts
// 簡化過，沒有格式檢查、錯誤處理和關閉頻道
type Handler<T> = (message: T) => void;

function createEventBus<T extends { type: string }>(channelName: string, type: T['type']) {
  const channel = new BroadcastChannel(channelName);
  const listeners = new Map<Handler<T>, string>(); // 訂閱的函式和訂閱者名稱
  const dispatch = (message: T) => listeners.forEach((_, handler) => handler(message));

  // 收到的廣播只在本地分派，不再廣播出去；範例只比對 type
  channel.onmessage = ({ data }: MessageEvent<T>) => {
    if (data?.type === type) dispatch(data);
  };

  return {
    on(name: string, handler: Handler<T>) {
      const subscription: Handler<T> = (message) => handler(message);
      listeners.set(subscription, name);
      return () => { listeners.delete(subscription); }; // 取消訂閱
    },
    inspect() {
      return { channel: channelName, type, subscribers: [...listeners.values()] };
    },
    emit(message: T) {
      dispatch(message);            // 這個 bus 的訂閱者
      channel.postMessage(message); // 其他同名頻道，包括別的分頁
    },
  };
}
```

同一個 `createEventBus` 可以建立好幾個 bus，各自用自己的頻道和類型。

```ts
type CloudEvent<TType extends string, TData> = {
  specversion: '1.0';
  id: string;
  source: string;
  type: TType;
  data: TData;
};

type NotificationReadMessage = CloudEvent<'notification.read', { notificationId: string }>;
type LocaleChangedMessage = CloudEvent<'settings.locale-changed', { locale: string }>;

// 共用的通訊套件：所有頻道名稱都列在這裡
export const CHANNELS = {
  notificationSync: 'notification.sync',
  settingsSync: 'settings.sync',
} as const;

// 子應用直接用建好的 bus，createEventBus 不匯出
export const notificationBus = createEventBus<NotificationReadMessage>(CHANNELS.notificationSync, 'notification.read');
export const settingsBus = createEventBus<LocaleChangedMessage>(CHANNELS.settingsSync, 'settings.locale-changed');
```

頻道名稱都列在 `CHANNELS`，Web Locks key 也照這樣列一份 `LOCKS`，看這兩份清單就知道哪些名稱已經有人用了。登入套件換 token 用的 Web Locks key 和頻道留在套件內部，不放進這兩份清單，審新名稱時也要避開它們。

通訊套件不匯出 `createEventBus`，子應用要用通知，就匯入建好的 `notificationBus`。

```ts
// 用到通知的子應用，卸載時呼叫 stopListening() 取消訂閱
const stopListening = notificationBus.on('notification-badge', ({ data }) => markAsRead(data.notificationId));
```

要新的頻道，就到通訊套件的 `CHANNELS` 加一個名稱、建一個 bus，審程式碼時就看得出有沒有跟別人撞名。子應用還是可以自己 `new BroadcastChannel()` 繞過這份清單，所以可以在子應用加一條 ESLint 規則，不能直接用 `BroadcastChannel` 和 `navigator.locks`。通訊套件和登入套件不受這條規則限制。

![分頁 A 和分頁 B 各有一份 event bus，頻道 notification.sync 和訊息類型 notification.read 都定義在共用的通訊套件。分頁 A 的子應用 X 呼叫 emit，event bus 先通知本頁顯示未讀數的子應用 Y，再用 BroadcastChannel notification.sync 送到分頁 B。分頁 B 的 event bus 收到後只分派給自己的子應用 Y，不再廣播](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479630/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/event-bus.png)

`emit` 先通知這個 bus 的訂閱者，再廣播出去。像通知已讀，同一個分頁裡用同一個 bus 訂閱的子應用，就能馬上更新未讀數。收到其他分頁的廣播時，只分派給本頁的訂閱者，不要再呼叫 `emit`，不然訊息會在分頁間來回傳。實際使用時，版本、欄位和重複訊息也可以在這一層檢查。

子應用卸載時，頁面沒有重新載入，bus 也還在，所以要呼叫 `on` 回傳的 `stopListening()` 取消訂閱。沒取消的話，子應用已經不在畫面上，handler 還是會繼續處理訊息。再掛載一次又會多訂閱一次，同一則訊息就會被處理兩次。每個子應用都要自己記得取消，難免有漏掉的時候，所以也可以讓通訊套件自動取消。Angular 的子應用可以把 `DestroyRef` 交給套件，元件銷毀時就自動取消訂閱。不是 Angular 的地方，可以讓 `on` 多收一個 `AbortSignal`，子應用卸載時呼叫 `AbortController` 的 `abort()`，用同一個 `signal` 的訂閱就會一起取消。

`CHANNELS` 只看得出有哪些頻道，看不出誰在訂閱。BroadcastChannel 也沒有像 `navigator.locks.query()` 那樣的查詢 API。所以範例的 `on` 多收一個訂閱者名稱，由 bus 記下來，開發時呼叫 `inspect()` 就能看到，例如 `notificationBus.inspect()` 會列出 `notification-badge`。查到的只有向這個 bus 訂閱的程式。

通訊套件可以像登入套件一樣，在 Module Federation 設成 `singleton`，整個分頁只用一個 bus。沒設的話，同一個分頁裡的子應用可能各載一份通訊套件，就會有好幾個 `notificationBus`。這時子應用 X 呼叫 `emit`，只會馬上通知自己那個 bus 的訂閱者。子應用 Y 用的是另一個 bus，要等廣播送到才收得到，跟別的分頁一樣。`inspect()` 也只看得到自己那個 bus 的訂閱者。

這裡一個 bus 只處理一種事件。同一個頻道有好幾種事件時，可以各建一個 bus，或改用 `Map` 依類型分開管理訂閱者。

有些工作只要一個分頁做就好。假設新通知是推播服務即時送來的，每個分頁都自己連線的話，開 10 個分頁就有 10 條連線。可以只讓一個分頁連線，收到新通知再透過 event bus 廣播給其他分頁。

哪個分頁負責連線，用 Web Locks 決定。拿到鎖的分頁在 callback 裡回傳一個不會結束的 Promise，就會一直拿著鎖，後面簡稱這個分頁為 leader。其他分頁排在後面等，leader 關掉時瀏覽器會放掉鎖，排在下一個的分頁就拿到鎖、接手連線。這部分一樣由通訊套件包好，鎖的名稱列在 `LOCKS`。

![推播服務和分頁 A、B、C 的時間軸。分頁 A 拿到鎖成為 leader，連上推播服務，B、C 排隊等鎖。推播服務送來新通知，A 呼叫 emit notification.created，先通知本頁更新未讀數，再用 BroadcastChannel notification.sync 廣播，B、C 收到後更新未讀數。接著分頁 A 關掉，瀏覽器放鎖、連線中斷，換手的空檔沒有分頁連線，這時的通知會漏掉。B 拿到鎖成為 leader，先查一次最新的通知，再連上推播服務，C 繼續排隊](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479632/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/leader-handover.png)

```ts
type NotificationCreatedMessage = CloudEvent<'notification.created', { notificationId: string }>;

export const LOCKS = {
  notificationLeader: 'notification.leader',
} as const;

// 同一個頻道，另一種類型
export const notificationCreatedBus = createEventBus<NotificationCreatedMessage>(CHANNELS.notificationSync, 'notification.created');

// 簡化過，沒有錯誤處理
function createLeader(lockName: string) {
  return {
    // onLead 開始負責的工作，並回傳停止工作的函式
    join(onLead: () => () => void) {
      const controller = new AbortController();
      let release = () => {};

      navigator.locks.request(lockName, { signal: controller.signal }, () => {
        const stop = onLead();
        // 不呼叫 resolve，就一直拿著鎖
        return new Promise<void>((resolve) => {
          release = () => { stop(); resolve(); };
        });
      }).catch(() => {}); // 還在排隊時取消，會以 AbortError 結束

      return () => { controller.abort(); release(); }; // 取消排隊，或放掉鎖
    },
  };
}

export const notificationLeader = createLeader(LOCKS.notificationLeader);
```

```ts
// 顯示未讀數的子應用，卸載時呼叫 leave() 和 stopListening()
const leave = notificationLeader.join(() => {
  const connection = connectPush((notificationId) => {
    notificationCreatedBus.emit({
      specversion: '1.0',
      id: crypto.randomUUID(),
      source: tabId,
      type: 'notification.created',
      data: { notificationId },
    });
  });
  return () => connection.close();
});

const stopListening = notificationCreatedBus.on('notification-badge', () => refreshUnreadCount());
```

leader 分頁 `emit` 時，會先通知自己分頁的訂閱者，再廣播給其他分頁。所以每個分頁都只要用 `on` 訂閱，不用管自己是不是 leader。子應用卸載時呼叫 `leave()`，還在排隊就取消排隊，已經是 leader 就關掉連線、放掉鎖，讓下一個分頁接手。

換手的那段時間沒有分頁連線，這時送來的通知會漏掉，BroadcastChannel 也不會補送。所以接手的分頁連上後，可以先查一次最新的通知，有漏掉的再廣播出去。

### 分清楚 event bus 和 event broker

> [Apache Kafka - Topics and Logs](https://kafka.apache.org/20/getting-started/introduction/#topics-and-logs)

> [RabbitMQ - Consumer Acknowledgements](https://www.rabbitmq.com/docs/confirms)

這裡的 event bus 是各分頁共用的一套呼叫方式。event broker 則是獨立接收和轉交事件的中間層。Kafka 和 RabbitMQ 都有 broker，補讀、重送和確認的做法各有不同。

| | 這裡的 event bus | event broker |
| --- | --- | --- |
| 獨立中間層 | 無 | 有 |
| 補讀舊訊息 | 無 | 看產品和留存設定 |
| 重送與確認 | 無 | 看產品和設定 |

![左邊是 event bus，分頁 A、B 各有一份，透過 BroadcastChannel 直接傳，訊息送出去就沒了，晚開的分頁 C 收不到之前的訊息。右邊是 event broker，發布者把事件交給中間獨立的 broker，由它接收、轉交，可依產品設定保存，晚加入的訂閱者能不能補讀，看產品和留存設定](https://res.cloudinary.com/dseg0uwc9/image/upload/v1797479627/%E9%83%A8%E8%90%BD%E6%A0%BC%E5%B0%88%E7%94%A8/web-locks-broadcastchannel/bus-vs-broker.png)

> [LockManager.query() - MDN](https://developer.mozilla.org/en-US/docs/Web/API/LockManager/query)

想看分頁怎麼排隊，可以在 HTTPS 的測試環境（或 localhost）開兩個同源分頁。先在第一個分頁的 Console 跑第一段，看到「拿到鎖」後，趁 30 秒內到第二個分頁跑最後兩行。查詢當下，`held` 是已拿到的鎖，`pending` 是還在等的請求，兩個欄位裡都會有 `demo.token-refresh`。

```js
navigator.locks.request('demo.token-refresh', () => new Promise((resolve) => {
  console.log('拿到鎖');
  setTimeout(resolve, 30_000);
}));

navigator.locks.request('demo.token-refresh', () => {});
await navigator.locks.query();
```
