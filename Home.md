# 概要
WJSは外部のサプライヤ様に公開しているAPIの説明。


# 通信プロトコル
HTTPS

# ホスト
* 検証環境：https://stg.wjs.inagora.com
* 本番環境：https://wjs.inagora.com

# APIサービスのご利用について
## API利用開始手順

本APIは、リクエスト時に認証情報として、APIキーを送付する必要があります。

## APIキーを取得する

弊社側発行してご連絡いたします。

## API認証方法

本APIはJSON形式で送付されたPOSTリクエストに対して、JSON形式でレスポンスを返します。
APIを利用するには、HTTPヘッダリクエストにAPIキーを指定していただく必要があります。
