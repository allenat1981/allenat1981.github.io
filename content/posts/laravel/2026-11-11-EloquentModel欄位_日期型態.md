---
title: "Eloquent Model 欄位-日期型態"
date: 2026-11-04 13:50:00 +0800
categories: 
  - laravel
tags:
  - laravel
---

若資料庫欄位為 DateTime，則可以在 Eloquent Model 將欄位 cast 為以下日期型態

|cast|型態|說明|
|----|---|---|
|date|Illuminate\Support\Carbon|時間部分會設成 00:00:00|
|datetime|Illuminate\Support\Carbon||
|immutable_date|Carbon\CarbonImmutable|時間部分是 00:00:00|
|immutable_datetime|Carbon\CarbonImmutable||

## 沒有設定 cast

DATE、DATETIME、TIMESTAMP 欄位如果沒有設定 cast，拿到的都是字串：

```php
$shipment->arrived_at;   // "2026-11-11 14:30:00"（string）
$shipment->ship_date;    // "2026-11-11"（string）
```

{{< alert type="info">}}
DB::table() 不經過 model，一律都是字串：
{{< /alert >}}

```php
DB::table('shipments')->first()->arrived_at;  // "2026-11-11 14:30:00"
```

例外： created_at、updated_at，以及使用 SoftDeletes 時的 deleted_at，Laravel 會自動轉成 Carbon，不用設定。

## 設定 cast：Carbon

```php
protected function casts(): array
{
    return [
        'ship_date'  => 'date',
        'arrived_at' => 'datetime',
        'picked_at'  => 'immutable_datetime',
    ];
}
```

```php
$shipment->arrived_at;                    // Illuminate\Support\Carbon
$shipment->arrived_at->format('Y/m/d');   // "2026/11/11"
$shipment->arrived_at->diffInDays(now()); // 幾天前到店
$shipment->arrived_at->addDays(7);        // 取貨期限
```

`Illuminate\Support\Carbon` 繼承 `Carbon\Carbon`，所以 Carbon 的方法都能用。

## 要注意的地方

### 可變（mutable）的陷阱

datetime 拿到的 Carbon 是可變的，呼叫 addDays() 會改到 model 本身的值：

```php
$deadline = $shipment->arrived_at->addDays(7);
// $shipment->arrived_at 也被改成 7 天後了！
// 之後 save() 的話，資料庫也會被改掉
```

解決方法：

- 先 copy：$shipment->arrived_at->copy()->addDays(7)
- 或改用 immutable_datetime，addDays() 會回傳新物件，不會改到原本的值。
- 或在 AppServiceProvider::boot() 讓整個專案預設使用 immutable：

```php
use Carbon\CarbonImmutable;
use Illuminate\Support\Facades\Date;

Date::use(CarbonImmutable::class);
```

這樣 datetime cast、now()、created_at 回傳的都會是 CarbonImmutable。

### toArray() / JSON 的格式

轉成 JSON 時，預設會輸出 ISO 8601 的 UTC 時間：

```php
$shipment->toArray()['arrived_at'];  // "2026-11-11T06:30:00.000000Z"
```

如果你的 app.timezone 是 Asia/Taipei，這裡會少 8 小時，因為被轉成 UTC 了。前端如果直接顯示字串就會出錯，要用 JavaScript 的 new Date() 解析才會轉回當地時間。

想改輸出格式，可以在 cast 指定格式：

```php
'arrived_at' => 'datetime:Y-m-d H:i:s',   // JSON 輸出 "2026-11-11 14:30:00"
'ship_date'  => 'date:Y-m-d',             // JSON 輸出 "2026-11-11"
```

這個格式只影響序列化（toArray()、toJson()），讀取 $shipment->arrived_at 拿到的一樣是 Carbon。

如果整個 model 都要改，可以覆寫 serializeDate()：

```php
protected function serializeDate(\DateTimeInterface $date): string
{
    return $date->format('Y-m-d H:i:s');
}
```

### 時區

從資料庫讀出來的時間會被當成 config('app.timezone') 的時間，不會做時區轉換。所以資料庫裡存的時間要跟 app.timezone 一致，不然會差好幾個小時。

### 寫入

設定 cast 之後，可以直接寫入 Carbon 物件或字串，Laravel 會轉成資料庫的格式：

```php
$shipment->arrived_at = now();
$shipment->arrived_at = '2026-11-11 14:30:00';
$shipment->save();
```

### null

欄位是 null 時，讀出來就是 null，所以使用時要記得處理：$shipment->picked_at?->format('Y-m-d')。
