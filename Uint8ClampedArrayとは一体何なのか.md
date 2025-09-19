HTML5のCanvasが内部で保持している描画データ。  
すべての要素が0～255の整数に制約された配列。  
[R, G, B, A, R...]の順に並ぶ一次元配列。
  
構造化複製アルゴリズムの対象なので、履歴やIndexedDBに保存する形式として最適。  

似たような用途としてBase64も多用されるが、Base64はエンコードのオーバーヘッドとサイズ増加のデメリットがあるので、Uint8ClampedArrayを使う方が賢い。

| 形式 | 用途
| - | -
| Base64 | APIに投げるとき or localStorage,DB(?)に保存するとき
| Uint8ClampedArray | 履歴やIndexedDBに保存するとき or Socket.IOでArrayBufferを投げるとき

画像をいったん文字列に変換するのが正直馬鹿馬鹿しい