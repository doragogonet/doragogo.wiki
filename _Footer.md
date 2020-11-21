#### ファイル転送機能

//EDIデータをブロックチェーンに送信
//送信必要のガス費用はノードより負担）
func (s *DoraAPI) SendEDI(ctx context.Context, f edi.EdiFile, accessKey string) (*types.Receipt,error){

## do_sendEDI
   EDI（ファイル）データをブロックチェーンに送信   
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

```go
func (s *DoraAPI) SendEDI(ctx context.Context, f edi.EdiFile, accessKey string) (*types.Receipt,error)
```
## 戻り値
1. types.Receipt

2. error

