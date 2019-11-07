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
      "ordered_at": "2019-01-01 12:13:1５",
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

## 商品登録API
商品を登録するためのAPI。すでに商品情報が存在する場合、商品情報の更新処理を行う。

### URL
/openapi/v1/product

------

### メソッド
POST

### リクエストパラメータ

| Name        | Type       | Description | Required |
| ----------- | ---------- | ----------- | -------- |
| name | string | 商品名            | Yes       |
| category | string | カテゴリー          | yes      |
| maker_name | string | メーカー          |   Yes     |
| brand_name | string | ブランド           |   Yes     |
| name_cn | string | 商品中国語名           |       |
| name_en | string | 商品英語名          |       |
| jancode| string | JANコード（存在していない場合、商品を新規登録。存在している場合、商品情報を更新）|Yes | 
| spu_code| string |SPUコード||
| sku_code| string |SKUコード|Yes|
| url | string | 商品URL          |       |
| unit_prcie | int | 概算見積原価(税抜)[円]|     |
| sticker_price | int | メーカー希望小売価格(税抜)[円]|  Yes     |
| catchphrase | string | キャッチコピー          |       |
| related_products | string | 関連商品          |       |
| description| string |  商品説明文| Yes | 
| recommended_users| string |  こんな方にオススメ| | 
| origin_country| string |  原産国 | Yes| 
| origin_place| string |  原産地(都道府県)| Yes| 
| component| text |  成分、原材料|Yes | 
| effect| text |  機能・効果|Yes | 
| attention| text |  注意事項| Yes| 
| sales_points| text |  セールスポイント| | 
| instructions| text |  使い方|Yes | 
| tags| text |  検索キーワード| | 
| other_description| text |  販売実績・特殊機能・技術・表彰| | 
| food_flag| bool |  食品 0:否 1:是|yes|
| cosmetics_flag| bool|  化粧品 0:否 1:是|| 
| temperature_strict_flag| bool |  高温厳禁 0:否 1:是|yes| 
| medicine_classification| int |  医薬品分類 1: 第1類医薬品/2: 第2類医薬品/3: 第3類医薬品/4: 要指導医薬品| | 
| liquid_flag| bool |  液体 0:否 1:是|| 
| special_controlled_medical_equipment_flag| bool |  高度管理医療機器 0:否 1:是|| 
| flammables_flag| bool |  火気厳禁 0:否 1:是|yes| 
| temperature_control_flag| bool |  温度管理商品 0:否 1:是|| 
| meat_flag| bool |  肉類 0:否 1:是||
| combustible_flag| bool |  可燃性 0:否 1:是|| 
| hazardous_flag| bool |  危険品 0:否 1:是||
| un_code| string |  UN危険品番号| | 
| packing_group| int |  パッキンググループ 1: PGⅠ/2: PGⅡ/3: PGⅢ| | 
| release_date| date |  メーカー発売日| | 
| information_open_date| date |  メーカー情報解禁日| | 
| expiration_days| int |  消費期限日数 ない場合は０を記入する|yes | 
| expiration_days_after_open| int |  開封後消費期限日数| | 
| capacity| float |  内容量|yes | 
| capacity_unit| string |  内容量単位|yes | 
| unit_size| float |  単品_サイズ[cm]| | 
| unit_gross_weight| float |  単品_総重量[g]| yes| 
| unit_net_weight| float |  単品_正味重量[g]| | 
| unit_width| float |  単品_縦[cm]| | 
| unit_length| float |  単品_横[cm]| | 
| unit_height| float |  単品_高[cm]| | 
| case_gtin| string |  ITF| | 
| case_jancode| string |  ケース_JAN| | 
| case_in_count| int |  ケース_入り数| | 
| case_gross_weight| float |  ケース_総重量[kg]|yes | 
| case_net_weight| float |  ケース_正味重量[kg]| | 
| case_width| float |  ケース_縦[cm]| | 
| case_length| float |  ケース_横[cm]| | 
| case_height| float |  ケース_高[cm]| | 
| non_open_flag| bool |  開封厳禁|yes | 
| suitable_skin| string | 適合する肌タイプ| | 
| suitable_hair| string | 適合する髪質| | 
| suitable_age| string | 適用月齢・年齢| | 
| taste| string|  味| |
| scent| string|  香り| |
| texture| string|  テクスチャー| |
| dosage| string|  用量| |
| color| string|  カラー| |
| color_no| string|  色番号| |
| age_size| string|  月齢サイズ| |
| washing_method| string|  洗濯・手入れ方法| |
| target_model| string|  対応端末| |
| body_size| string|  本体サイズ| |
| spec| string|  サイズ| |
| voltage_battery| string|  使用可能電圧、電池| |
| alcohol_flag| bool|  アルコールを含む 0:否 1:是||
| pregnancy_avaliable_flag| bool|  妊娠中使用可 0:否 1:是||
| non_fried_flag| bool|  非揚げ物 0:否 1:是||
| remote_images| Array | 画像urlのarray | | 
| price              | Int    |   仕入単価                                                     | Yes                                       |
| retail_price       | Int    |  販売価格                                      | Yes                                          |
| tax_rate           | String | 消費税率: 0.1 or 0.08            | Yes                                                   |
| start_at           | String | 価格適用開始日付 YYYY/MM/DD                                |                                                    |
| end_at             | String | 価格適用終了日付 YYYY/MM/DD                                |                                                    |
| lot                | Int    | 発注数量単位(LOT)                                      |  yes |
| min_order_quantity | Int    | 最低発注数                                             |  |
| leadtime           | Int    | 出荷日数                                           | Yes                                          |
| case_in_count      | Int    | ケース入数                                             |  yes |
| order_way          | Int    | 調達方式(1\|都度受発注 2\|預託 3\|通常仕入れ)                        | Yes                                                   |

**Request**

```
{
  "name": "test",
  "name_cn": "test",
  "jancode": "0010908282194",
  "spu_code": "",
  "category_id": 1,
  "brand_id": 1001,
  "name": "",
  "name_cn": "",
  "name_en": "",
  "url": "",
  "unit_price": 100,
  "sticker_price": 100,
  "catchphrase": "",
  "related_products": "",
  "description": "",
  "recommended_users": "",
  "origin_country": "",
  "origin_place": "",
  "component": "",
  "effect": "",
  "attention": "",
  "sales_points": "",
  "instructions": "",
  "tags": "",
  "other_description": "",
  "capacity": "",
  "capacity_unit": "",
  "release_date": "",
  "information_open_date": "",
  "expiration_days": 300,
  "expiration_days_after_open": "",
  "food_flag": 0,
  "cosmetics_flag": 0,
  "temperature_strict_flag": 0,
  "medicine_classification": 0,
  "liquid_flag": 0,
  "special_controlled_medical_equipment_flag": 0,
  "flammables_flag": 0,
  "temperature_control_flag": 0,
  "meat_flag": 0,
  "combustible_flag": 0,
  "hazardous_flag": 0,
  "non_open_flag": 0,
  "un_code": "",
  "packing_group": "",
  "unit_gross_weight": 0,
  "unit_net_weight": 0,
  "unit_width": 0,
  "unit_length": 0,
  "unit_height": 0,
  "case_jancode": "",
  "case_gtin": "",
  "case_in_count": 0,
  "case_gross_weight": 0,
  "case_net_weight": 0,
  "case_width": 0,
  "case_length": 0,
  "case_height": 0,
  "remote_images": [
  	"https://placebeard.it/300x300",
  	"https://placebeard.it/400x400"
  ],
  "price": 100,
  "retail_price": 100,
  "ratio": "23.5",
  "tax_rate": "0.08",
  "start_at": "2019/10/01",
  "end_at": "2019/12/01",
  "lot": 10,
  "min_order_quantity": 10,
  "leadtime": 20,
  "case_in_count": 12,
  "order_way": 1
}
```



**Responses**

```
{
    "status_code": 2000,
    "message": "商品登録が成功しました。"
}
```

```
{
    "status_code": 4000,
    "message": "商品登録が失敗しました。",
    "data": {}
}
```
