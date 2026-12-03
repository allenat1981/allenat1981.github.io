---
title: "整合 redis 作為 session 和 cache 資料庫"
date: 2026-12-03 11:50:00 +0800
categories: 
  - laravel
tags:
  - laravel
  - redis
---

使用 docker 的 redis 映像檔，作為 session 和 cache 的資料庫。

## 啟用 redis 容器

開發環境使用的 docker-compoose.yml

### 簡化版

若在開發環境可使用簡化版

```yml
services:
  redis:
    image: redis:8-alpine
    container_name: redis
    ports:
      - "127.0.0.1:6379:6379"
    restart: unless-stopped

```

### 設定版

若要設定持久化或密碼，可用此設定版

```yml
services:
  redis:
    image: redis:8-alpine
    container_name: redis
    command: redis-server --appendonly yes --requirepass "${REDIS_PASSWORD}"
    ports:
      - "127.0.0.1:6379:6379"   # 只綁本機，避免對外暴露
    volumes:
      - redis-data:/data
    restart: unless-stopped

volumes:
  redis-data:
```

`command` 說明如下

`command: redis-server --appendonly yes --requirepass "${REDIS_PASSWORD}"`

覆寫容器啟動時執行的指令，等於在容器裡執行這行：

|部分|說明|
|---|---|
|redis-server|啟動 Redis 伺服器|
|--appendonly yes|開啟 AOF 持久化：每個寫入操作都記錄到 /data 裡的檔案，容器重啟後會從這些紀錄還原資料|
|--requirepass "..."|設定連線密碼，用戶端必須先驗證才能操作|
|${REDIS_PASSWORD}|從環境變數讀取密碼，避免把密碼直接寫在檔案裡|

`${REDIS_PASSWORD}` 的值，Docker Compose 會從和 docker-compose.yml 放在同一個資料夾的 .env 檔讀取：

```text
REDIS_PASSWORD=你的密碼
```

如果你把這份 yml 放在 Laravel 專案根目錄，它就會讀 Laravel 的 .env，剛好可以和 Laravel 共用同一個 REDIS_PASSWORD。如果找不到這個變數，密碼會變成空字串，Compose 也會顯示警告。

在開發環境，這一整行可以先拿掉，直接用預設值：不設密碼、不開持久化。

設定 volumes 時，會將資料交給 docker 管理，相關的指令如下

```bash
docker volume ls                       # 看到的名稱會是「專案名_redis-data」
docker compose down                    # 刪除容器，volume 保留
docker compose down -v                 # 連 volume 一起刪除，資料會清空
```

## 安裝 php extension

Laravel 預設使用 phpredis 擴充套件，所以要確認 PHP 有裝：

```bash
php -m | grep redis
```

如果沒有，有兩種做法：

- 安裝擴充套件：pecl install redis，或用系統套件（例如 apt install php8.4-redis）
- 改用純 PHP 的套件：composer require predis/predis，然後設定 REDIS_CLIENT=predis

直接安裝系統最省事

```bash
sudo apt install php8.4-redis
```

## 調整 Laravel 設定

更改 Laravel 專案的 .env

```text
# 將原本的 database 改為 redis
SESSION_DRIVER=redis

# 將原本的 database 改為 redis
CACHE_STORE=redis

# 若 queue 也要改用 redis 可加入這行
#QUEUE_CONNECTION=redis

# 依照實際情況調整
REDIS_CLIENT=phpredis      # 若安裝 predis/predis 則改為 predis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379
```

更改完 .env 後使用 `php artisan config:clear` 指令清除 config 快取。

## 正式環境與開發環境

若要在正式環境使用，以下為簡單的檢核事項

{{< alert type="warning" title="注意事項" >}}
若要在正式環境使用 redis，務必要確認相關設定以及安全性。例如可詢問 AI 所有注意事項。
{{< /alert >}}

|項目|開發環境|正式環境|
|-|-|-|
|密碼 requirepass|綁定 127.0.0.1 就可以不設|必設|
|持久化 appendonly|不需要，快取丟了也沒關係|有用 queue 或 session 的話建議開|
|記憶體上限 maxmemory|不需要|建議設定，並搭配淘汰策略|
