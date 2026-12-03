---
title: "Laravel 使用 Redis 作為 Cache 與 Session 載體的注意事項"
date: 2026-12-03 13:30:00 +0800
categories: 
  - laravel
tags:
  - laravel
  - redis
summary: "將 Laravel 的 CACHE_STORE 與 SESSION_DRIVER 改用 Redis 時，記憶體淘汰策略、持久化、並行寫入、安全性等需要注意的事項。"
---

將 Laravel 的 Cache 與 Session 從 `file` / `database` 改成 Redis 後，效能通常會有明顯提升，但 Redis 是「放在記憶體裡的資料庫」，有一些和傳統儲存方式不同的地方需要注意。

本文以下列配置為前提：

```env
REDIS_CLIENT=phpredis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

REDIS_DB=0          # 預設連線（Session 使用）
REDIS_CACHE_DB=1    # Cache 專用

CACHE_STORE=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=database
```

> Cache 與 Session 用 Redis、Queue 維持 database 是常見且沒有問題的組合，Laravel 會分別處理三者。

---

## 1. 記憶體上限與淘汰策略

Redis 的資料都在記憶體中，記憶體滿了之後的行為由 `maxmemory-policy` 決定：

|策略|行為|適合|
|-|-|-|
|`noeviction`（預設）|不刪資料，寫入直接報錯|Session|
|`allkeys-lru`|刪除最久沒被使用的 key|純快取|
|`volatile-lru`|只從有設 TTL 的 key 中刪除|混用時要小心|

**Cache 與 Session 共用同一個 Redis 時，很難兩全：**

- `allkeys-lru`：記憶體滿時 Session 也可能被刪，使用者會隨機被登出。
- `noeviction`：快取塞滿後寫入失敗，網站開始報錯。
- `volatile-lru`：Session 有 TTL，`Cache::forever()` 的資料沒有 TTL，結果被刪的反而是 Session。

**建議：** 正式環境流量大時，將 Cache 與 Session 拆成兩個 Redis 實例，各自設定：

```yaml
services:
  redis-cache:
    image: redis:8-alpine
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru --requirepass "${REDIS_PASSWORD}"
    ports:
      - "127.0.0.1:6379:6379"
    # 快取不需要持久化

  redis-session:
    image: redis:8-alpine
    command: redis-server --appendonly yes --maxmemory-policy noeviction --requirepass "${REDIS_PASSWORD}"
    ports:
      - "127.0.0.1:6380:6379"
    volumes:
      - redis-session-data:/data

volumes:
  redis-session-data:
```

再於 `config/database.php` 的 `redis` 區段設定對應的連線，並在 `.env` 指定 `SESSION_CONNECTION`。開發環境或小型網站共用一個 Redis 即可，確保記憶體充足就好。

---

## 2. 快取盡量設定 TTL

沒有過期時間的 key 會不斷累積，最終占滿記憶體。

```php
// ✅ 有過期時間
Cache::remember('products.list', now()->addHour(), fn () => /* ... */);

// ⚠️ 謹慎使用
Cache::rememberForever('products.list', fn () => /* ... */);
```

---

## 3. 不要把整個 Eloquent Model 或大量資料放進快取

```php
// ❌ 序列化整個 Model 集合：佔空間，class 結構改變後還可能反序列化失敗
Cache::remember('users', 3600, fn () => User::with('orders')->get());

// ✅ 只存需要的欄位，用陣列
Cache::remember('users', 3600, fn () => User::select('id', 'name')->get()->toArray());
```

單一快取值過大（數 MB）時，Redis 的讀寫與網路傳輸都會變慢。

---

## 4. Session 的並行寫入問題

### 問題成因

這個問題**不是 Redis 特有的**，Laravel 的所有 Session driver（file、database、redis……）都有。原因在於 Laravel 處理 Session 的流程：

1. 請求開始：從儲存處**讀出整份** Session 到記憶體
2. 程式執行：修改的是記憶體中的副本
3. 請求結束：將**整份** Session 寫回

同一使用者同時送出兩個請求時：

```text
時間   請求 A（加入商品 X）           請求 B（加入商品 Y）
 1     讀取 Session：cart = []
 2                                    讀取 Session：cart = []
 3     cart = [X]
 4                                    cart = [Y]
 5     寫回：cart = [X]
 6                                    寫回：cart = [Y]   ← X 被蓋掉
```

> **為什麼原生 PHP 沒遇過？** PHP 原生的 `session_start()` 搭配檔案儲存時會對 Session 檔加鎖，第二個請求必須等第一個結束才能讀取。但 Laravel 不使用 PHP 原生 Session 機制，file driver 寫檔時的鎖只能避免檔案寫壞，擋不住「讀取、修改、寫回」的覆蓋問題。從原生 PHP 移植到 Laravel 時要特別留意。

### 為什麼平常很少遇到

必須同時符合以下條件才會發生：

1. 同一使用者同時送出多個請求
2. 請求執行時間重疊
3. 都修改了 Session 中有意義的資料
4. 被蓋掉的資料會被注意到

一般網站多為逐頁操作，請求又短，很難剛好重疊。

### 容易發生的情境

- 前端大量使用 AJAX，頁面載入時同時呼叫多支 API
- 請求本身很慢（呼叫外部 API、處理大量資料）
- 使用者連點按鈕、開多個分頁同時操作
- 將購物車、多步驟表單暫存等重要狀態放在 Session

### 常見症狀

症狀通常零星且難以重現，容易被誤認為偶發狀況：

- flash 訊息偶爾沒出現
- 表單驗證錯誤偶爾沒顯示
- 購物車偶爾少一樣商品
- 偶爾出現 419（CSRF token 不符）

### 解決方式

### 1. 使用 `block()` 讓同一 Session 的請求排隊

```php
Route::post('/cart/add', [CartController::class, 'add'])
    ->block($lockSeconds = 10, $waitSeconds = 10);
```

此功能依賴快取的 atomic lock，快取使用 Redis、database 或 file 都支援。

### 2. 會被同時修改的資料不要放在 Session

例如購物車改存資料表，新增商品時以 INSERT 逐筆加入，而非整份覆寫。

### 3. 前端避免同時送出多個會寫入 Session 的請求

---

## 5. 切換 driver 或修改 `APP_NAME` 會讓使用者登出

- 從 `file` / `database` 切換到 `redis` 時，舊 Session 不會自動搬移，**所有使用者都會被登出一次**。正式環境建議選在離峰時段切換，或事先公告。
- Redis key 的前綴預設由 `APP_NAME` 產生，修改 `APP_NAME` 會讓快取與 Session 全部失效。

---

## 6. 持久化

| 用途 | 建議 |
| --- | --- |
| 只放快取 | 不需持久化，資料遺失重建即可 |
| 有放 Session | 開啟 `--appendonly yes`，否則 Redis 重啟時所有人都會被登出 |

AOF 預設每秒寫入磁碟一次（`appendfsync everysec`），最多遺失約一秒的資料，對 Session 而言已足夠。

---

## 7. `cache:clear` 會清掉整個 Redis DB

使用 Redis 作為快取時，`php artisan cache:clear` 實際執行的是 `FLUSHDB`，會刪除快取所在 DB 中的**所有 key**，不會只刪本專案前綴開頭的 key。

因此多個 Laravel 專案共用同一個 Redis 時，**只設定不同前綴是不夠的**，應讓每個專案使用不同的 DB 編號：

```env
# 專案 A
REDIS_DB=0
REDIS_CACHE_DB=1

# 專案 B
REDIS_DB=2
REDIS_CACHE_DB=3
```

另外，Laravel 預設已將 Cache（DB 1）與 Session（DB 0）分開，所以 `cache:clear` 不會讓使用者登出，只要不把兩者設成同一個 DB 即可。

正式環境中，若只是某筆資料過期，建議只刪除該 key，而非清空全部快取：

```php
Cache::forget('products.list');
```

### 相關指令對照

`cache:clear` 只清應用程式快取資料，**不會**清設定、路由等快取：

| 指令 | 清除內容 | 使用時機 |
| --- | --- | --- |
| `cache:clear` | 應用程式快取（`Cache::` 存入的資料） | 直接改了資料庫、快取結構變更、被速率限制擋住 |
| `config:clear` | 設定快取 | 修改 `.env` 或 `config/*.php` 後沒生效 |
| `route:clear` | 路由快取 | 新增路由出現 404 |
| `view:clear` | 編譯後的 Blade | 修改 Blade 但畫面沒變 |
| `optimize:clear` | 以上全部 | 不確定是哪個快取造成的問題 |
| `schedule:clear-cache` | 排程的 overlap 鎖 | `withoutOverlapping()` 的鎖卡住 |

---

## 8. Redis 成為網站的必要服務

Session 放在 Redis 後，Redis 停止或連不上時整個網站都會出錯。此外，下列功能也都依賴快取，會跟著受影響：

- `ShouldBeUnique` 的唯一 job 鎖
- 排程的 `withoutOverlapping()`、`onOneServer()`
- `Cache::lock()`
- 速率限制（RateLimiter）

開發時網站突然出錯，可先確認容器狀態：

```bash
docker ps | grep redis
```

---

## 9. 安全性

Session 中存放登入狀態，Redis 一旦被入侵，攻擊者可竊取 Session 冒充使用者，甚至利用 Redis 寫檔功能攻擊主機。

- port 只綁 `127.0.0.1` 或 Docker 內部網路，**絕對不要對外開放**（`"6379:6379"` 等同 `0.0.0.0:6379:6379`）
- 正式環境一定要設定密碼
- Redis 與 Laravel 不在同一台機器時，考慮使用 TLS
- 可用 `rename-command` 停用 `FLUSHALL`、`KEYS`、`CONFIG` 等危險指令

---

## 10. 快取雪崩（Cache Stampede）

熱門快取過期的瞬間，大量請求會同時打到資料庫重建快取。Laravel 11 以上可使用 `Cache::flexible()`，在快取過期後先回傳舊資料，並於背景更新：

```php
// 0–5 分鐘：新鮮資料
// 5–10 分鐘：回傳舊資料，同時在背景更新
// 超過 10 分鐘：重新計算
Cache::flexible('stats', [300, 600], fn () => Stats::calculate());
```

---

## 11. 監控

定期檢查記憶體用量：

```bash
docker exec -it redis redis-cli INFO memory     # 查看 used_memory_human
docker exec -it redis redis-cli INFO keyspace   # 查看各 DB 的 key 數量
```

圖形化工具可使用 Redis 官方的 **Redis Insight**，能直接檢視每個 key 的內容與 TTL。

---

## 總結

| 項目 | 開發環境 | 正式環境 |
| --- | --- | --- |
| 記憶體淘汰策略 | 不需在意 | Cache / Session 分開實例，各自設定 |
| 快取 TTL | 養成習慣 | 必要 |
| 快取內容大小 | 養成習慣 | 必要 |
| Session 並行寫入 | 留意 | 對關鍵路由加 `block()` |
| 切換 driver 登出問題 | 不需在意 | 選離峰時段 |
| 持久化 | 不需要 | Session 需開 AOF |
| 多專案共用 DB | 用不同 DB 編號 | 用不同 DB 編號或不同實例 |
| 安全性 | 綁 127.0.0.1 | 密碼 + 不對外 + 停用危險指令 |
| 監控 | 不需要 | 定期檢查記憶體 |
