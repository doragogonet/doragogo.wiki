# ファイル転送機能
## do_sendEDI
   EDI（ファイル）データをブロックチェーンに送信   

```go
func (s *DoraAPI) SendEDI(ctx context.Context, f edi.EdiFile, accessKey string) (*types.Receipt,error)
```

## パラメーター
1. EdiFile
```go
type EdiFile struct {

         Addr1     common.Address       `json:"from"`  //送信アドレス
         Addr2     common.Address       `json:"to"`    //受信アドレス(key1)
         Filename  string               `json:"name"`   //ファイル名称
         Info      string               `json:"info"`   //情報区分
         Status    string               `json:"status"` //新規N 更新U 削除D
         Data      string               `json:"data"`   //データ(BASE64)
         Update    string               `json:"update"` //送信時間
 }
```
2.accessKey

## 戻り値
1. types.Receipt

2. error


## EDIトランザクションハッシュを取得
```go
func (s *DoraAPI)GetEdiblock(ctx context.Context,addr1 common.Address, addr2 common.Address, accesskey string) ([]string,error)
```

## do_getEdiblock
   EDI（ファイル）データをブロックチェーンに送信   
## パラメーター
1. 送信側アドレス
2. 受信側アドレス
3. accessKey
## 戻り値
1. トランザクションハッシュの配列
2. error

## EDIデータを取得
```go
func (s *DoraAPI)GetEDI(ctx context.Context,hash string,accessKey string ) (*edi.EdiFile,error)
```
## do_getEDI

## パラメーター
1. トランザクションハッシュ
2. accessKey
## 戻り値
1. EdiFile構造
2. error

