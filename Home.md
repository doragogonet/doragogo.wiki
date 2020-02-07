# カールの例の説明
以下のcurlオプションは、ノードがコンテンツタイプについて不平を言う応答を返す場合があります。これは、--dataオプションがコンテンツタイプをapplication / x-www-form-urlencodedに設定するためです。ノードで問題が発生した場合は、呼び出しの開始時に-H "Content-Type：application / json"を配置して、ヘッダーを手動で設定します。

また、例にはcurl ex 127.0.0.1:8545に与えられた最後の引数でなければならないURL / IPとポートの組み合わせも含まれていません。

# JSON-RPCメソッド
* ノードアクセスキーを取得：[do_getAccessKey](#do_getAccessKey)
* ユーザ登録： [do_userRegister](#do_userRegister)
* ログイン： [do_login](#do_login)
* 本人認証データ保存： [do_userauthWrite](#do_userauthWrite)
* 本認証データ取得： [do_userauthRead](#do_userauthRead)
* ブックマーク保存： [do_writeBook](#do_writeBook)
* ブックマーク取得： [do_readBook](#do_readBook)
* 申請＆支払い保存： [do_writePay](#do_writePay)
* 申請＆支払い取得： [do_readPay](#do_readPay)
* 履歴書データ送信： [do_sendRireki](#do_sendRireki)
* 履歴書ＤＢデータ取得： [do_getRirekiDB](#do_getRirekiDB)
* 履歴書ブロックチェーン上のデータ取得： [do_getRireki](#do_getRireki)
* 企業→個人仮想通貨ETH送信： [do_btoCoin](#do_btoCoin)
* トークン送信： [do_SendDoraToken](#do_SendDoraToken) 
* メッセージ送信： [do_SendRirekiMessage](#do_SendRirekiMessage)
* メッセージをＤＢから取得する： [do_RecvRirekiMessage](#do_RecvRirekiMessage)

# JSON RPC APIリファレンス
> do_getAccessKey
Welcome to the doragogo wiki!
