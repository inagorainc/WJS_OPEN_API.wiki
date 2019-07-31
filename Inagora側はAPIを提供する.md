![](supplier2inagora.png)

## 在庫更新API
商品の在庫に変動があった場合に叩いていただくAPI。
### URL
/openapi/stock
### メソッド
POST
### リクエストパラメータ
| Name 	| Required 	| Description 	|
|----------	|----------	|------------------------------------	|
| jancode 	| 必須 	| 商品のジャンコード 	|
| quantity 	| 必須 	| 在庫数　（負数を含まない、整数値） 	|
### レスポンス
```json
{
  "error_code": 0,
  "error_message": "SUCCESS",
  "data": {}
}
```

## 受注情報一括取得API
リクエストで条件を受け、該当する受注情報および受注明細情報を一括取得する。	
### オーダステータス変更フロー
![](order-status-flow.png)										
### URL
/openapi/search_order
### メソッド
POST
### リクエストパラメータ
| Name 	| Required 	| Description 	|
|--------------	|------------	|--------------------------------------------------------------------------	|
| start_date 	| オプション 	| 受注日_from,"YYYY/MM/DD" or,"YYYY-MM-DD" or "YYYYMMDD" 	|
| end_date 	| オプション 	| 受注日_to，"YYYY/MM/DD" or,"YYYY-MM-DD" or "YYYYMMDD" 	|
| order_status 	| 必須 	| １：新規受付；２：発送待ち；３：入荷待ち；４：入荷済み；５：キャンセル； 	|### レスポンス
```json
{
  "error_code": 0,
  "error_message": "SUCCESS",
  "data": {}
}
```

## 出荷回答API
出荷情報を通知。
									
### URL
/openapi/ship_order
### メソッド
POST
### リクエストパラメータ
| Name 	| Required 	| Description 	|
|--------------	|------------	|--------------------------------------------------------------------------	|
| start_date 	| オプション 	| 受注日_from,"YYYY/MM/DD" or,"YYYY-MM-DD" or "YYYYMMDD" 	|
| end_date 	| オプション 	| 受注日_to，"YYYY/MM/DD" or,"YYYY-MM-DD" or "YYYYMMDD" 	|
| order_status 	| 必須 	| １：新規受付；２：発送待ち；３：入荷待ち；４：入荷済み；５：キャンセル； 	|### レスポンス
```json
{
  "error_code": 0,
  "error_message": "SUCCESS",
  "data": {}
}
```
