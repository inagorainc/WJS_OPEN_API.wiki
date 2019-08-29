# 概要
WJSは外部のサプライヤ様に公開しているAPIの説明。


# 通信プロトコル
HTTPS

# ホスト
* 検証環境：https://stg.api.inagora.com
* 本番環境：https://api.inagora.com

# APIサービスのご利用について
## API利用開始手順

本APIは、リクエスト時に認証情報として、APIキーを送付する必要があります。

## APIキーを取得する

弊社側発行してご連絡いたします。

## API認証方法

本APIはJSON形式で送付されたPOSTリクエストに対して、JSON形式でレスポンスを返します。
APIを利用するには、HTTPヘッダリクエストにAPIキーを指定していただく必要があります。

### 認証キーの設定方法
文字列 ```WJS-OPEN-API ``` に APIキーを連結したものを接続情報の文字列として利用します。
上記の文字列をHTTPヘッダリクエストの```Authorization```フィールドに指定することで認証可能となります。

### 設定サンプル
APIキーが```d1e82a89a164cbad0dd873204f97641f4a65433c```だった場合のリクエスト設定例を下記に記します。

* HTTPリクエストヘッダ
```
Content-Type: application/json
Authorization: WJS-OPEN-API d1e82a89a164cbad0dd873204f97641f4a65433c
```

# リクエストメソッド
POST

# レスポンス形式
リクエスト形式と同様にレスポンス形式もJSONとなっています。
Content-typeは```application/json; charset=UTF-8```となります。


# エラーコード
## [一覧](https://github.com/inagorainc/WJS_OPEN_API/wiki/%E3%82%A8%E3%83%A9%E3%83%BC%E3%82%B3%E3%83%BC%E3%83%89%E4%B8%80%E8%A6%A7)


# タイムゾーン
## すべてJST（UTC+9）となっております。

# 仕様
## [Inagora側はAPIを提供する](https://github.com/inagorainc/WJS_OPEN_API/wiki/Inagora%E5%81%B4%E3%81%AFAPI%E3%82%92%E6%8F%90%E4%BE%9B%E3%81%99%E3%82%8B)