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
* 企業→個人仮想通貨ETH送信： [do_btoCoin](#do_btoCoin)
* トークン送信： [do_SendDoraToken](#do_SendDoraToken) 
* メッセージ送信： [do_SendRirekiMessage](#do_SendRirekiMessage)
* メッセージをＤＢから取得する： [do_RecvRirekiMessage](#do_RecvRirekiMessage)
* 履歴書原簿保存： [do_writeLedger](#do_writeLedger)
* 履歴書原簿取得： [do_getLedger](#do_getLedger)

# JSON RPC APIリファレンス
## do_getAccessKey
ノードアクセスキーを取得する
## パラメーター
1. ユーザアドレス
2. ユーザ秘密鍵
## パラメーター例
```json
 ["0x■■7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",
    "0■■588A38E3ACC27F75E167661696D059FD3FC9E805A3D5D739994AF3121DC617"]
```
## 戻り値
アクセスキー文字列
### 例
```curl
Request
curl -X POST --data '{"jsonrpc":"2.0","method":"do_getAccessKey","params":'{["0x■■7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f","588A38E3ACC27F75E167661696D059FD3FC9E805A3D5D739994AF3121DC617"],"id":64}'

Result
{
  "id":64,
  "jsonrpc": "2.0",
  "result": "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
}
```
## do_userRegister
   ユーザ登録処理
## パラメーター
1. Userデータ

## パラメーター例
```json
{"jsonrpc":"2.0","method":"do_userRegister","params":[{
     "loginid":"doragogo@ebskk.com",
    "passwd":"passwdpasswd",
    "addr":"0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb■■",
    "privkey":"04588A38E3ACC27F75E167661696D059FD3FC9E805A3D5D739994AF3121DC6■■",
    "flg":"1",
    "fname":"DORA",
    "lname":"GOGO",
    "cname":"EBSKK INC.",
    "duns":"D-U-N-SR Number",
    "openflg":"0",
    "auth":"1",
    "key":"0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797■■"
    }],"id":67}
```
## 戻り値
1:ユーザが存在している。
-1:エラー
-2:アクセスキーか保存が異常
-3:アドレスと秘密鍵が不正
0:正常


### 例

```curl
Request
curl -X POST --data '{"jsonrpc":"2.0","method":"do_userRegister","params":[{
     "loginid":"doragogo@ebskk.com",
    "passwd":"passwdpasswd",
    "addr":"0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",
    "privkey":"04588A38E3ACC27F75E167661696D059FD3FC9E805A3D5D739994AF3121DC617",
    "flg":"1",
    "fname":"DORA",
    "lname":"GOGO",
    "cname":"EBSKK INC.",
    "duns":"D-U-N-SR Number",
    "openflg":"0",
    "auth":"1",
    "key":"0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    }],"id":67}'

Result
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": 0
}

```
## do_login
   ログイン
## パラメーター
1. uid
2. passwd
3. accesskey

## パラメーター例
```json
{"jsonrpc":"2.0","method":"do_login","params":[
     "doragogo@ebskk.com",
    "passwdpasswd",
    "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797■■"
    ],"id":67}
```
## 戻り値
1. userデータ
2. =nil 異常

### 例

```curl
Request
curl -X POST --data '{"jsonrpc":"2.0","method":"do_login","params":[
     "doragogo@ebskk.com",
    "passwdpasswd",
    "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797□□"
    ],"id":67}'

Result
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "loginid": "doragogo@ebskk.com",
        "passwd": "passwdpasswd",
        "addr": "0xe7d7f1ecf76e2dc3d5fa9ced63a8ecb8693ddb1f",
        "privkey": "04588A38E3ACC27F75E167661696D059FD3FC9E805A3D5D739994AF3121DC6□□",
        "flg": "1",
        "fname": "DORA",
        "lname": "GOGO",
        "cname": "EBSKK INC.",
        "duns": "D-U-N-SR Number",
        "openflg": "0",
        "price": 20000000000000000,
        "auth": "0",
        "key": "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797□□"
    }
}
```
## do_userauthWrite
   本人認証データ保存
## パラメーター
1. User_authデータ
2. accesskey

## パラメーター例
```json
{"jsonrpc":"2.0","method":"do_userauthWrite","params":[
       { "addr":"0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",
        "img1":"証明書写真1",
        "img2":"証明書写真2",
        "img3":"証明書写真3",
        "img4":"証明書写真4",
        "appr":"0",
        "rank":"2",
        "commet":"コメント"},
    "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    ],"id":67}
```
## 戻り値
1. 正常 0
2. 異常 -1
```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": 0
}
```
## do_userauthRead
   本人認証データ取得
## パラメーター
1. address
2. accesskey

## パラメーター例
```json
{"jsonrpc":"2.0","method":"do_userauthRead","params":[
    "0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",
    "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    ],"id":67}
```
## 戻り値
1. User_authデータ
2. nil 異常

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "addr": "0xe7d7f1ecf76e2dc3d5fa9ced63a8ecb8693ddb1f",
        "img1": "証明書写真1",
        "img2": "証明書写真2",
        "img3": "証明書写真3",
        "img4": "証明書写真4",
        "appr": "0",
        "rank": "2",
        "commet": "コメント"
    }
}

```
## do_writeBook
   ブックマーク保存
## パラメーター
1. Bookmarkデータ
2. accesskey

## パラメーター例
```json
{"jsonrpc":"2.0","method":"do_writeBook","params":[
       {"addr1":"0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",
        "addr2":"0xdae60407e43906dE200924863623969E71B7800C",
        "bn":"",
        "date":"2020/02/07 22:01",
        "memo":"メモ"
},
    "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    ],"id":67}
```
## 戻り値
1. 正常 0
2. 異常 -1

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": 0
}
```
## do_readBook
   ブックマーク取得
## パラメーター
1. addr1
2. addr2
3. accesskey

## パラメーター例
```json
{"jsonrpc":"2.0","method":"do_readBook","params":[
      "0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",
      "0xdae60407e43906dE200924863623969E71B7800C",
      "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    ],"id":67}
```
## 戻り値
1. Bookmark
2. nil=異常

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "addr1": "0xe7d7f1ecf76e2dc3d5fa9ced63a8ecb8693ddb1f",
        "addr2": "0xdae60407e43906de200924863623969e71b7800c",
        "bn": "",
        "date": "2020/02/07 22:01",
        "memo": "メモ"
    }
}
```

## do_writePay
   申請、支払保存
## パラメーター
1. Payment
2. accesskey

## パラメーター例
```json
{"jsonrpc":"2.0","method":"do_writePay","params":[
        {"addr1":"0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",  #企業担当アドレス
         "addr2": "0xdae60407e43906dE200924863623969E71B7800C", #個人アドレス
         "stat1":"1",                                           #申請 済=1
         "stat2":"0",                                           #支払い 済=1
         "date":"2020/02/07"                                    #支払い日付
        },
      "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    ],"id":67}
```
## 戻り値
1. 正常 0
2. 異常 -1

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": 0
}
```

## do_readPay
   申請、支払取得
## パラメーター
1. addr1
2. addr2
3. accesskey

## パラメーター例
```json
{"jsonrpc":"2.0","method":"do_readPay","params":[
        "0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",
        "0xdae60407e43906dE200924863623969E71B7800C",
        "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    ],"id":67}
```
## 戻り値
1. Payment
2. nil=異常

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "addr1": "0xe7d7f1ecf76e2dc3d5fa9ced63a8ecb8693ddb1f",
        "addr2": "0xdae60407e43906de200924863623969e71b7800c",
        "stat1": "1",
        "stat2": "0",
        "date": "2020/02/07"
    }
}

```
## do_btoCoin
   企業から個人へeth仮想通貨(単位wei)送信処理
## パラメーター
1. addr1
2. addr2
3. privateKey
4. wei数量
5. accesskey

## パラメーター例
```json
{"jsonrpc":"2.0","method":"do_btoCoin","params":[
        "0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",
        "0xdae60407e43906dE200924863623969E71B7800C",
        "04588A38E3ACC27F75E167661696D059FD3FC9E805A3D5D739994AF3121DC617",
		100000,
        "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1008bf425ea1797a0"
    ],"id":67}
```
## 戻り値
1. Transactハッシュ文字列

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": "0x2ed5efe3a9da93b229250097884579847bd3b300c9ce84f93f42ef951551fccc"
}
```
## do_sendDoraToken
   幣送信(1DOR=1000mDor)送信処理
## パラメーター
1. fromAddress
2. privateKey
3. toAddress
4. amount数量(単位mdor)
5. accesskey

## パラメーター例
```json
{"jsonrpc":"2.0","method":"do_sendDoraToken","params":[
        "0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",
        "04588A38E3ACC27F75E167661696D059FD3FC9E805A3D5D739994AF3121DC617",
        "0xdae60407e43906dE200924863623969E71B7800C",
		10000,
        "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1008bf425ea1797a0"
    ],"id":67}
```
## 戻り値
1. Transact

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "nonce": "0x28",
        "gasPrice": "0x3b9aca00",
        "gas": "0x1e8480",
        "to": "0x07fc7639ce696642d7fa4dea1548a02df0067544",
        "value": "0x0",
        "input": "0xa9059cbb000000000000000000000000dae60407e43906de200924863623969e71b7800c0000000000000000000000000000000000000000000000000000000000002710",
        "v": "0x1c",
        "r": "0xf00848c738460297e5587f5d06f09562585f03e924b9ba537e6821ef2975f6c7",
        "s": "0x728be68baf61def8a28212e193a38ce4c7cfeca9c63bc4222e475a56c1303bd0",
        "hash": "0x4f3e601eb08e74a505f759d891f8426131eb58cdd74621d1c12352fac9aa016e"
    }
}
```

## do_sendRirekiMessage
   分散メッセージ送信
## パラメーター
1. RPC_MsgRireki
2. port
3. accesskey

# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_sendRirekiMessage","params":[
       { "kubun":"A",
         "from":"0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",
         "to":"0xdae60407e43906dE200924863623969E71B7800C",
         "data":"よろしくお願い申し上げます。",
         "time":"2020/02/08 11:03"
       },
       "8546",
        "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    ],"id":67}
```
## 戻り値
1. メッセージハッシュ
2. error

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": "0x95b42a87486414c646af29a70ccba8b29fa702ce0ade17d4f01322083f7fb1b4"
}

```

## do_recvRirekiMessage
   分散メッセージ受信
## パラメーター
1. RPC_MsgRireki (Toaddr必須)
2. accesskey# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_recvRirekiMessage","params":[
       { "to":"0xdae60407e43906dE200924863623969E71B7800C" },
        "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    ],"id":67}```

## 戻り値
1. RPC_MsgRireki配列
2. error

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": [
        {
            "from": "0xe7d7f1ecf76e2dc3d5fa9ced63a8ecb8693ddb1f",
            "to": "0xdae60407e43906de200924863623969e71b7800c",
            "data": "よろしくお願い申し上げます。(3)!!!!",
            "kubun": "A",
            "time": "2020/02/08 11:03"
        },
        {
            "from": "0xe7d7f1ecf76e2dc3d5fa9ced63a8ecb8693ddb1f",
            "to": "0xdae60407e43906de200924863623969e71b7800c",
            "data": "よろしくお願い申し上げます。(1)!!!!",
            "kubun": "A",
            "time": "2020/02/08 11:03"
        },
        {
            "from": "0xe7d7f1ecf76e2dc3d5fa9ced63a8ecb8693ddb1f",
            "to": "0xdae60407e43906de200924863623969e71b7800c",
            "data": "よろしくお願い申し上げます。(2)!!!!",
            "kubun": "A",
            "time": "2020/02/08 11:03"
        }
    ]
}

```
## do_sendRireki
   履歴書データをブロックチェーンに送信する
## パラメーター
1. RPC_Rireki 
2. accesskey

# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_sendRireki","params":[
      {
        "keyword":"管理システム、PM(2)",
        "addr":"0xdae60407e43906dE200924863623969E71B7800C",
        "job":"情報処理",
        "age":"35",
        "sex":"男",
        "pr":"自己PR",
        "ct":"日本",
        "ann":"500"
       },
       "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    ],"id":67}

```

## 戻り値
1. Transaction
2. error

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "nonce": "0xeb",
        "gasPrice": "0x3b9aca00",
        "gas": "0x1e8480",
        "to": "0x0000000000000000000000000000000000000000",
        "value": "0x0",
        "input": "0xf8568332323294dae60407e43906de200924863623969e71b7800c808080f094000000000000000000000000000000000000000080c0c0d48080808080808080808080808080808080808080808080808080808080808080",
        "v": "0x1b",
        "r": "0xf4824ca8ac4abea5c31bd27fc7936bbdbda2b164a9eff03fd1389241e8c1090d",
        "s": "0x11e0dd0b1d66a627ffce54fad4b077ec58e18164e007438fc3b8a91a2fbd00d1",
        "hash": "0xa47e4a8ba11d6f13a268daa54ad8ac9117983934763be6d7aa40555586e3613f"
    }
}

```
## do_getRirekiDB
   履歴書データを受信する
## パラメーター
1. address
2. number   0は最新履歴データ
3. accesskey


# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_getRirekiDB","params":[
        "0xdae60407e43906dE200924863623969E71B7800C",
         0,
        "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
      ],"id":67}

```

## 戻り値
1. RPC_Rireki配列
2. error

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": [
        {
            "bn": "222",
            "addr": "0xdae60407e43906de200924863623969e71b7800c",
            "hash": "",
            "keyword": "",
            "job": "",
            "_data": {
                "addr": "0x0000000000000000000000000000000000000000",
                "_date": "",
                "offces": [],
                "projects": [],
                "tech": {
                    "_os": "",
                    "_name1": "",
                    "_yy1": "",
                    "_lev1": "",
                    "_lang": "",
                    "_name2": "",
                    "_yy2": "",
                    "_lev2": "",
                    "_fwk": "",
                    "_name3": "",
                    "_yy3": "",
                    "_lev3": "",
                    "_db": "",
                    "_name4": "",
                    "_yy4": "",
                    "_lev4": "",
                    "_etc": "",
                    "_name5": "",
                    "_yy5": "",
                    "_lev5": ""
                },
                "exp": "",
                "qua": "",
                "pr": ""
            },
            "age": "",
            "sex": "",
            "ct": "",
            "cr": "",
            "wc": "",
            "wl": "",
            "cj": "",
            "ann": "",
            "ind": ""
        },
        {
            "bn": "223",
            "addr": "0xdae60407e43906de200924863623969e71b7800c",
            "hash": "",
            "keyword": "管理システム、PM",
            "job": "情報処理",
            "_data": {
                "addr": "0x0000000000000000000000000000000000000000",
                "_date": "",
                "offces": [],
                "projects": [],
                "tech": {
                    "_os": "",
                    "_name1": "",
                    "_yy1": "",
                    "_lev1": "",
                    "_lang": "",
                    "_name2": "",
                    "_yy2": "",
                    "_lev2": "",
                    "_fwk": "",
                    "_name3": "",
                    "_yy3": "",
                    "_lev3": "",
                    "_db": "",
                    "_name4": "",
                    "_yy4": "",
                    "_lev4": "",
                    "_etc": "",
                    "_name5": "",
                    "_yy5": "",
                    "_lev5": ""
                },
                "exp": "",
                "qua": "",
                "pr": ""
            },
            "age": "35",
            "sex": "男",
            "ct": "日本",
            "cr": "",
            "wc": "",
            "wl": "",
            "cj": "",
            "ann": "500",
            "ind": ""
        },
        {
            "bn": "224",
            "addr": "0xdae60407e43906de200924863623969e71b7800c",
            "hash": "",
            "keyword": "管理システム、PM(1)",
            "job": "情報処理",
            "_data": {
                "addr": "0x0000000000000000000000000000000000000000",
                "_date": "",
                "offces": [],
                "projects": [],
                "tech": {
                    "_os": "",
                    "_name1": "",
                    "_yy1": "",
                    "_lev1": "",
                    "_lang": "",
                    "_name2": "",
                    "_yy2": "",
                    "_lev2": "",
                    "_fwk": "",
                    "_name3": "",
                    "_yy3": "",
                    "_lev3": "",
                    "_db": "",
                    "_name4": "",
                    "_yy4": "",
                    "_lev4": "",
                    "_etc": "",
                    "_name5": "",
                    "_yy5": "",
                    "_lev5": ""
                },
                "exp": "",
                "qua": "",
                "pr": ""
            },
            "age": "35",
            "sex": "男",
            "ct": "日本",
            "cr": "",
            "wc": "",
            "wl": "",
            "cj": "",
            "ann": "500",
            "ind": ""
        },
        {
            "bn": "225",
            "addr": "0xdae60407e43906de200924863623969e71b7800c",
            "hash": "",
            "keyword": "管理システム、PM(2)",
            "job": "情報処理",
            "_data": {
                "addr": "0x0000000000000000000000000000000000000000",
                "_date": "",
                "offces": [],
                "projects": [],
                "tech": {
                    "_os": "",
                    "_name1": "",
                    "_yy1": "",
                    "_lev1": "",
                    "_lang": "",
                    "_name2": "",
                    "_yy2": "",
                    "_lev2": "",
                    "_fwk": "",
                    "_name3": "",
                    "_yy3": "",
                    "_lev3": "",
                    "_db": "",
                    "_name4": "",
                    "_yy4": "",
                    "_lev4": "",
                    "_etc": "",
                    "_name5": "",
                    "_yy5": "",
                    "_lev5": ""
                },
                "exp": "",
                "qua": "",
                "pr": ""
            },
            "age": "35",
            "sex": "男",
            "ct": "日本",
            "cr": "",
            "wc": "",
            "wl": "",
            "cj": "",
            "ann": "500",
            "ind": ""
        }
    ]
}
```

## do_writeLedger
   履歴書データ原簿保存
## パラメーター
1. Ledger
2. privateKey
3. accesskey


# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_writeLedger","params":[{
    "addr":"0x5D2Fe87b7AFd3B833cF8cf796582aBb9e7Ac3d9c",
	"r1":"BB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2A"
},
    "944C719FF7E66B6BB96B85C31D28605847DA2A119FF1364FD683CD69ABB67492",
    "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    ],"id":67}
```

## 戻り値
1. error

## do_getLedger
   履歴書データ原簿取得
## パラメーター
1. addr
2. privateKey
3. accesskey

# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_getLedger","params":["0x5D2Fe87b7AFd3B833cF8cf796582aBb9e7Ac3d9c",
    "944C719FF7E66B6BB96B85C31D28605847DA2A119C0FF64FD683CD69ABB67492",
    "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    ],"id":67}
```
## 戻り値
1. []Ledger
2. error
```json

{
    "jsonrpc": "2.0",
    "id": 67,
    "result": [
        {
            "addr": "0x5d2fe87b7afd3b833cf8cf796582abb9e7ac3d9c",
            "r1": "BB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2ABB96B85C31D28605847DA2A",
            "r2": "",
            "r3": "",
            "r4": "",
            "update": ""
        }
    ]
}
```

## do_getETHBalance  
 ETH残高取得
## パラメーター
1. addr
# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_getETHBalance","params":["0x5D2Fe87b7AFd3B833cF8cf796582aBb9e7Ac3d9c"],"id":67}
```
## do_getDORBalance
DOR残高取得
## パラメーター
1. addr
# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_getDORBalance","params":["0x5D2Fe87b7AFd3B833cF8cf796582aBb9e7Ac3d9c"],"id":67}
```

