最初に `oekaki.init(oekakiWrapper, width, height);` に指定するこの値。  
後から変更不可。

同じwidth & heightのCanvasをレイヤーとして使っていたり、お絵描き履歴も同じwidth & heightのデータを保存していたりするので、  
後から変更可能な仕様にはできなかった。