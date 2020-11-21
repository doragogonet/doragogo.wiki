## ファイル転送機能

//EDIデータをブロックチェーンに送信
//送信必要のガス費用はノードより負担）
func (s *DoraAPI) SendEDI(ctx context.Context, f edi.EdiFile, accessKey string) (*types.Receipt,error){