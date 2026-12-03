---
title: "Eloquent Model 欄位-Enum型態"
date: 2026-11-04 13:50:00 +0800
categories: 
  - laravel
tags:
  - laravel
---

在資料庫設計時，有時候會將欄位搭配程式的 Enum 類別設定為列舉項目。並且在 Eloquent Model 設定欄位自動 casts 為 Enum 類型。

例如有一個 Enum 類別 ShipmentStatus

```php
enum ShipmentStatus: string
{
    case Pending = 'pending';
    case Arrived = 'arrived';
    case PickedUp = 'picked_up';
}
```

在 EloquentModel Shipment 中複寫 casts() 如下

```php
#[Override]
protected function casts(): array
{
    return [
        'status' => ShipmentStatus::class
    ];
}
```

>>> status 會在透過 Eloquent model 讀取屬性時被轉成 ShipmentStatus。資料庫裡存的仍然是原始值（例如 'arrived' 或 2），轉換是在 PHP 這一層做的。

## 會轉成 Enum 的情況

### 讀取屬性

```php
$shipment = Shipment::find(1);

$shipment->status;                          // ShipmentStatus::Arrived
$shipment->status === ShipmentStatus::Arrived;  // true
$shipment->status->value;                   // 'arrived'
```

轉換發生在你存取 $shipment->status 的當下，內部是呼叫 ShipmentStatus::from($原始值)。

### 寫入時，enum 和原始值都可以

```php
$shipment->status = ShipmentStatus::PickedUp;   // 存成 'picked_up'
$shipment->status = 'picked_up';            // 也可以，會先經過 from() 驗證
$shipment->save();
```

寫入之後再讀取，拿到的一樣是 enum。

### Eloquent 的 pluck()、value()

```php
Shipment::pluck('status');                  // Collection of ShipmentStatus
Shipment::where('id', 1)->value('status');  // ShipmentStatus
```

Eloquent Builder 會套用 model 的 cast。

### 查詢條件可以直接傳 enum

```php
Shipment::where('status', ShipmentStatus::Arrived)->get();
// 會自動用 ->value 綁定成 'arrived'
```

這不是 cast，而是 Laravel 的 query binding 支援 backed enum。

## 不會轉成 Enum 的情況

|寫法|拿到的值|
|----|-----|
|$model->getAttributes()['status']|原始值 'arrived'|
|$model->getRawOriginal('status')|原始值|
|$model->toArray() / toJson() / 回傳 API|原始值 'arrived'（會序列化成 ->value）|
|DB::table('shipments')->get()|原始值（沒經過 model，沒有 cast）|
|Shipment::query()->toBase()->get()|原始值|
|原生 SQL DB::select(...)|原始值|

最常踩到的是 DB::table()。它回傳的是 stdClass，跟 model 無關，所以 $row->status === ShipmentStatus::Arrived 永遠是 false。

## 要注意的地方

### 資料庫裡的值不在 enum 裡，會拋出例外

```php
// DB 裡 status = 'unknown'
$shipment->status;   // ValueError: "unknown" is not a valid backing value for enum ShipmentStatus
```

這個錯誤是在讀取屬性時才發生，不是在查詢時，所以單純 find() 不會報錯，等到程式用到 ->status 才會壞掉。匯入資料或手動改資料庫時要特別注意。

寫入不合法的值也一樣會拋出 ValueError：

```php
$shipment->status = 'unknown';   // ValueError
```

### null 會維持 null

欄位允許 null 時，讀出來就是 null，不會轉換也不會報錯。所以使用時要記得處理：

```php
$shipment->status?->value;
```

### 要用 backed enum

cast 依靠 from() 轉換，所以 enum 要寫成 enum ShipmentStatus: string 或 : int，也就是有 backing value 的 enum。

### $attributes 預設值要寫原始值

```php
protected $attributes = [
    'status' => 'pending',   // 寫原始值；讀取時一樣會轉成 ShipmentStatus::Pending
];
```

### 前端拿到的是原始值

toArray() 或 API 回傳時，enum 會序列化成 'arrived'。前端或測試在比對時，要用字串比較，不是 enum。
