# JSON-RPCメソッド
* バージョンを取得：[do_getVersion](#do_getVersion)
* ノードアクセスキーを取得：[do_getAccessKey](#do_getAccessKey)
* ユーザ登録： [do_userRegister](#do_userRegister)
* ログイン： [do_login](#do_login)
* ログイン2： [do_logins](#do_logins)

* ユーザ更新： [do_userUpdate](#do_userUpdate)
* 本人認証データ保存： [do_userauthWrite](#do_userauthWrite)
* 本認証データ取得： [do_userauthRead](#do_userauthRead)
* ブックマーク保存： [do_writeBook](#do_writeBook)
* ブックマーク取得： [do_readBook](#do_readBook)
* 申請＆支払い保存： [do_writePay](#do_writePay)
* 申請＆支払い取得： [do_readPay](#do_readPay)
* 履歴書データ送信： [do_sendRireki](#do_sendRireki)
* 最新履歴書取得： [do_getRireki](#do_getRireki)
* 全部履歴書取得： [do_getAllRireki](#do_getAllRireki)

* 企業→個人仮想通貨ETH送信： [do_btoCoin](#do_btoCoin)
* トークン送信： [do_SendDoraToken](#do_SendDoraToken) 
* メッセージ送信： [do_SendRirekiMessage](#do_SendRirekiMessage)
* メッセージをＤＢから取得する： [do_RecvRirekiMessage](#do_RecvRirekiMessage)
* 履歴書原簿保存： [do_writeLedger](#do_writeLedger)
* 履歴書原簿取得： [do_getLedger](#do_getLedger)
* データ件数取得： [do_heartbeat](#do_heartbeat)
* 履歴書検索： [do_searchRireki](#do_searchRireki)
* ブロックチェーンにある履歴書検索： [do_getRirekisByNumber](#do_getRirekisByNumber)
* B2Bメッセージ取得： [do_readB2B](#do_readB2B)
* Key取得： [do_getDoragogoKey](#do_getDoragogoKey)
*  [ファイル転送機能](https://github.com/doragogonet/doragogo/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E8%BB%A2%E9%80%81%E6%A9%9F%E8%83%BD%EF%BC%88EDI%EF%BC%89)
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
サーバ固定値

### 例
```curl
Request
curl -X POST --data '{"jsonrpc":"2.0","method":"do_getAccessKey","params":'{["0x■■7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f","588A38E3ACC27F75E167661696D059FD3FC9E805A3D5D739994AF3121DC617"],"id":64}'

Result
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
         //OpenID関係
        "id": [
            {
                "url": "wechat",
                "appid": "wx171c50e9c0e8aNNNN",
                "key": "f922f993044edcacc5ebe7f76a7eXXXX"
            },
            {
                "url": "line",
                "appid": "222222",
                "key": "12345678qqqXXXXX"
            }
        ],
　　　　　//電話認証
        "tel": [
            {
                "code": "081",
                "tel": "12057495686",
                "account": "AC94178b62e580da8ba046302441bcXXXXX",
                "key": "dcd3595df7015d41f606968691c6AAAAAA"
            },
            {
                "code": "086",
                "tel": "8888",
                "account": "",
                "key": "mTuE6LPuWI10YF1Krvv4WQYHQePNrXXXXDl"
            }
        ],
　　　　　//地図
        "map": {
            "code": "baidu",
            "key": "mTuE6LPuWI10YF1Krvv4WQYHQePNAAAl"
        },
        "access": "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea179AAA",
        "addr": "0xe7d7f1ecf76e2dc3d5fa9ced63a8ecb8693ddb1f"
    }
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
1. 正常保存:認証コード 
2. 異常:"--"　
3. ユーザ登録済:"-1" 
4. アクセスキー不正 "-2" 
5. アドレス不正:"-3"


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

{
    "jsonrpc": "2.0",
    "id": 67,
    "result": "0x815d7d8be5d2afd5ef399952ab8a17ecf569bc5d60f0488bc5c50ad198a8dbf2"
}

```
## do_logins
   ログイン
## パラメーター
1. keys {tel,openid,email,passwd} emailを設定した場合にpasswdが必須
2. 認証コード:ReturnCode （email,passwdログインの時に不要）
3. accesskey

## パラメーター例
```json
{"jsonrpc":"2.0","method":"do_logins","params":[
     {"tel":"09024394337","openid":""},
     "0x815d7d8be5d2afd5ef399952ab8a17ecf569bc5d60f0488bc5c50ad198a8dbf2",
    "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
    ],"id":67}
```
## 戻り値
1. userデータ
2. =nil 異常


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

```go
        Address1        string          `json:"addr1"`    //自分アドレス
        Address2        string          `json:"addr2"`    //相手アドレス
        Logo            string          `json:"logo"`     //会社 LOGO
        Avatar          string          `json:"avatar"`   //アバター
        CompanyName     string          `json:"name"`     //会社名称
        Rename          string          `json:"rename"`   //相手別名
        Update          string          `json:"date"`     //更新日付時刻
        Status1         string          `json:"status1"`  //状態1
        Status2         string          `json:"status2"`  //状態2
        Status3         string          `json:"status3"`  //状態3
}```

2. accesskey

## パラメーター例
```json
{"jsonrpc":"2.0","method":"do_writeBook","params":[
       {"addr1":"0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",
        "addr2":"0xdae60407e43906dE200924863623969E71B7800C",
        "name":"",
        "date":"2020/02/07 22:01",
        "status1":"メモ"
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
2. addr2 （空白の場合、addr1関連の全件)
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
1. []Bookmark
2. nil=異常

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": {
        "addr1": "0xe7d7f1ecf76e2dc3d5fa9ced63a8ecb8693ddb1f",
        "addr2": "0xdae60407e43906de200924863623969e71b7800c",
        "name": "",
        "date": "2020/02/07 22:01",
        "status1": "メモ"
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
         "type":"Wei",                                           #仮想通貨種類
         "value":"12.123",                                       #金額
         "status":"success",                                     #状態
         "hash":,                                                #トランザクションハッシュ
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
1. []Payment
2. nil=異常

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": [
        {"addr1":"0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",  #企業担当アドレス
         "addr2": "0xdae60407e43906dE200924863623969E71B7800C", #個人アドレス
         "type":"Wei",                                           #仮想通貨種類
         "value":"12.123",                                       #金額
         "status":"success",                                     #状態
         "hash":,                                                #トランザクションハッシュ
         "date":"2020/02/07"                                    #支払い日付
        },

        {"addr1":"0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",  #企業担当アドレス
         "addr2": "0xdae60407e43906dE200924863623969E71B7800C", #個人アドレス
         "type":"Wei",                                           #仮想通貨種類
         "value":"12.123",                                       #金額
         "status":"success",                                     #状態
         "hash":,                                                #トランザクションハッシュ
         "date":"2020/02/07"                                    #支払い日付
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
```go
type RPC_MsgRireki struct {

         FromAddr  common.Address       `json:"from"`  //送信アドレス
         ToAddr    common.Address       `json:"to"`    //受信アドレス(key1)
         Data      string               `json:"data"`  //データ
         Kubun     string               `json:"kubun"` //申請S 許可A そのたC  違反報告ER

 }
```

2. accesskey

# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_sendRirekiMessage","params":[
       { "kubun":"A",
         "from":"0xE7d7f1ECf76e2dC3d5fa9cEd63a8ECb8693dDb1f",
         "to":"0xdae60407e43906dE200924863623969E71B7800C",
         "data":"よろしくお願い申し上げます。",
         "time":"2020/02/08 11:03"
       },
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
1. addr #受信先アドレス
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
1. WebResume
2. accesskey

# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_sendRireki","params":[
      {
        "addr": 			//アドレス,		
        "resume1": [		//職務履歴
            {
                "jobflg": 	//在職中・離職,
                "count": 	//転職回数,
                "co": 		//勤務先会社名,
                "emp": 		//社員数,
                "type": 	//雇用形態,
                "position":	//現在の役職,
                "from": 	//勤務期間from,
                "to": 		//勤務期間to,
                "indu1": 	//業種大分類,
                "indu2": 	//業種小分類,
                "job1": 	//職種大分類,
                "job2": 	//職種中分類,
                "job3": 	//職種小分類,
                "duties": 	//職務内容,,
                "income": 	//年収,
                "bonus": 	//年間賞与,
                "monsa": 	//月給,
                "oversa": 	//内残業手当
            },
         ],
        "resume2": {//希望条件
        
            "job1"://職種大分類
            "job2"://職種中分類
            "job3"://職種小分類
            "country": 		//希望勤務国,
            "place": 		//希望勤務地,
            "type": 		//希望雇用形態,
            "income":		//希望年収
        },
        "resume3": [//学歴
            {
                "career":	//最終学歴,
                "type": 	//学校種別,
                "major": 	//専攻,
                "name": 	//学校名,
                "faculty": 	//学部名,
                "depar": 	//学科名,
                "admi": 	//入学年月,
                "gradu": 	//卒業年月,
                "status": 	//卒業区分
            }
        ],
        "resume4": [//語学
            {
                "lang": 	//語学,
                "conver": 	//会話力,
                "read": 	//読解力,
                "writ": 	//作文力,
                "exper": 	//ビジネス利用経験
            }
         ],
		"resume5": [ //経験・スキル
            {
                "occup": 	//経験職種,
                "years":	//年数
            }
        ],
        "update": 			//更新日付時刻
    }
}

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
## do_getRireki
   履歴書データを受信する
## パラメーター
1. address
2. accesskey


# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_getRireki","params":[
        "0xdae60407e43906dE200924863623969E71B7800C",
        "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
      ],"id":67}

```

## 戻り値
1. WebResume
2. error

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": [
        {
            WebResume
        }
    ]
}
```

## do_getAllRireki
   履歴書データを受信する
## パラメーター
1. accesskey


# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_getAllRireki","params":[
        "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"
      ],"id":67}

```

## 戻り値
1. アドレス[]配列
2. error

```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": [
        {
        "0x3420363b3c7870caa47ed67bb230b3ff1c4a6f16",
        "0x44323faff597168549aff251290dc9fd75c7cd77",
        "0x56ffdac1c629608b870d8de91819f3b8e44ce794"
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

## do_heartbeat  
 メッセージ件数取得
## パラメーター
1. addr (nil時に全件）
# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_heartbeat","params":["0x1b1232a71ea9679e1e36a6e9d35b73e5fe135000"],"id":67}
```

戻り値
```json
{
    "jsonrpc": "2.0",
    "id": 67,
    "result": 2
}
```


## do_userUpdate  
 ユーザ情報更新
## パラメーター
1.RPC_User
2,AccessKey
# パラメーター例
```json
{"jsonrpc":"2.0","method":"do_userUpdate","params":[{ 
     "addr":"0x91244f1905c3563806b253853473525fa7ee2c42",
     "privkey":"ebd5ba617f1dc74fd8ed7048cb24cffbc0b161a63ef12f8bab53daa73696b4e5",
     "tel":"0902439488",
    "openid":"1"},
    "0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"],"id":67}
```

戻り値
RPC_User

## do_getVersion
  バージョン取得
## パラメーター
1. AccessKey
戻り値
Version
```json
{"jsonrpc":"2.0","method":"do_getVersion
","params":["0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"],"id":67}
```


## do_searchRireki
履歴書検索
## パラメーター
1. 検索条件

```go
type SearchKeywords struct {
         //希望職種
        JobClass string         `json:"job"`
        //希望勤務国
        Country string          `json:"country"`
        //希望勤務地
        Place string            `json:"place"`
        //希望雇用形態
        Type string             `json:"type"`
        //希望年収
        AnnualIncome string     `json:"income"`
        //フリーキーワード
        S string                `json:"s"` 
}
```
2. number

3. accesskey

戻り値
1.[]address
2.error

```json
{"jsonrpc":"2.0","method":"do_searchRireki
","params":[{"s":"東京 プロジェクトマネージャ java","100","0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"],"id":67}
```

## do_getRirekisByNumber
ブロックチェーン上の履歴書検索
## パラメーター
1.最新ブロック数
2.accesskey

```json
{"jsonrpc":"2.0","method":"do_getRirekisByNumber
","params":[20,"0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"],"id":67}
```

戻り値
1.[]RPC_MsgRireki
2.error



## do_readB2B
B2Bメッセージ取得
## パラメーター
1.区分 99システムメッセージ,20企業人材募集,21企業案件配信 
2.accesskey
```json
{"jsonrpc":"2.0","method":"do_readB2B
","params":["99","0xd31a7421ad05f5589d438ca9bdc4d34ff1c1748c075fb1b1007bf425ea1797a0"],"id":67}
```


## do_getDoragogoKey
アドレス、秘密、公開鍵を取得
```json
{"jsonrpc":"2.0","method":"do_getDoragogoKey","params":[],"id":67}
```
戻り値
```go
type Key struct {
        Address common.Address
        PrivateKey string
        PublicKey string
}
```


## EDI