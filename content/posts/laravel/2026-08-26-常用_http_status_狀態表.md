---
title: "常用 http status 狀態表"
date: 2026-08-26T10:08:00+0800
lastmod: 2026-08-26T10:08:00+08:00
categories: 
  - laravel
tags:
  - laravel
  - http
---

Laravel 可使用 Mailable 機制建立簡單的電子郵件寄送功能。

## Laravel HTTP Status 狀態碼與適用情境表

| 類別 | 狀態碼 | 名稱 | Laravel 常用情境 |
| :--- | :--- | :--- | :--- |
| **2xx 成功** | **200** | OK | 查詢（GET）、更新（PUT/PATCH）成功時回傳。 |
| | **201** | Created | 建立資源（POST）成功（例如新建立使用者或訂單）。 |
| | **204** | No Content | 刪除資源（DELETE）成功，且回應主體不需包含任何內容。 |
| **3xx 轉向** | **301** | Moved Permanently | 網址永久轉址（重定向）。 |
| | **302** | Found / Redirect | 網頁暫時轉址（例如 Laravel `return redirect()->route(...)` 預設行為）。 |
| **4xx 用戶端錯誤** | **400** | Bad Request | 請求格式錯誤（例如 JSON 格式無效、Malformed Body）。 |
| | **401** | Unauthorized | 未登入或 API Token 無效/未提供（未驗證身分）。 |
| | **403** | Forbidden | 已登入但權限不足（例如 Laravel Gate / Policy 檢查未通過）。 |
| | **404** | Not Found | 找不到資源（例如路由不存在，或 `Model::findOrFail()` 查無資料）。 |
| | **405** | Method Not Allowed | HTTP 方法不支援（例如對 GET 路由發送 POST 請求）。 |
| | **409** | Conflict | 資源狀態衝突（例如重複註冊已存在的 Email 帳號）。 |
| | **422** | Unprocessable Content | 表單驗證失敗（Laravel `ValidationException` 預設回傳此狀態碼）。 |
| | **429** | Too Many Requests | 請求過於頻繁（觸發 Laravel Rate Limiter 限流機制）。 |
| **5xx 伺服器錯誤** | **500** | Internal Server Error | 伺服器內部未捕捉的程式例外錯誤（Uncaught Exception）。 |
| | **503** | Service Unavailable | 系統維護中（執行 `php artisan down` 時自動回傳）。 |