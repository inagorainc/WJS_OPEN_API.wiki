![](supplier2inagora.png)

## 在庫更新API
商品の在庫に変動があった場合に叩いていただくAPI。
### URL
/openapi/v1/stock
### メソッド
POST
### リクエストパラメータ
| Name 	| Required 	| Description 	|
|----------	|----------	|------------------------------------	|
| jancode 	| 必須 	| 商品のジャンコード 	|
| quantity 	| 必須 	| 在庫数　（負数を含まない、整数値） 	|
### レスポンス
```json
正常時
{
  "status_code": 2000,
  "message": "",
  "data": {}
}

異常時
エラーコード一覧を参考
```

## 受注情報一括取得API
リクエストで条件を受け、該当する受注情報および受注明細情報を一括取得する。	
### オーダステータス変更フロー
![](order-status-flow.png)										
### URL
/openapi/v1/search_order
### メソッド
POST
### リクエストパラメータ
| Name 	| Required 	| Description 	|
|--------------	|------------	|--------------------------------------------------------------------------	|
| start_date 	| オプション 	| 受注日_from,"YYYY/MM/DD" or,"YYYY-MM-DD" or "YYYYMMDD" 	|
| end_date 	| オプション 	| 受注日_to，"YYYY/MM/DD" or,"YYYY-MM-DD" or "YYYYMMDD" 	|
| order_status 	| 必須 	| １：新規受付；２：発送待ち；３：入荷待ち；４：入荷済み；５：キャンセル； 	|### レスポンス

### レスポンス
```json
正常時
{
  "status_code": 2000,
  "message": "",
  "data": [
    {
      "order_code": "10001",//String,オーダコード
      "ordered_at": "2019-01-01 12:13:14",//String,受注日時
      "products": [
        {
          "jancode": "001",//String,Jancode
          "quantity": 10,//Int,発注数
          "price": 500//Int,単価
        },
        {
          "jancode": "002",
          "quantity": 20,
          "price": 500
        }
      ]
    },
    {
      "order_code": "10002",
      "ordered_at": "2019-01-01 12:13:1５",//String,受発日時
      "products": [
        {
          "jancode": "003",
          "quantity": 30,
          "price": 500
        },
        {
          "jancode": "004",
          "quantity": 40,
          "price": 500
        }
      ]
    }
  ]
}

異常時
エラーコード一覧を参考
```

## 出荷回答API
出荷情報を通知。
									
### URL
/openapi/v1/ship_order
### メソッド
POST
### リクエストパラメータ
| Name 	| Required 	| Description 	|
|---------------	|------------	|---------------------------------------------------	|
| order_id 	| 必須 	| オーダID 	|
| express_no 	| オプション 	| 追跡番号 	|
| delivery_date 	| 必須 	| 納品日,"YYYY/MM/DD" or,"YYYY-MM-DD" or "YYYYMMDD" 	|
| data 	| 必須 	| JSON配列	|
|  	| jancode 	| 商品ジャンコード 	|
|  	| quantity 	| 納品数 	|

### レスポンス
```json
正常時
{
  "status_code": 2000,
  "message": "",
  "data": {}
}

異常時
エラーコード一覧を参考
```
