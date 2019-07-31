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
