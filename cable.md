### 配線
 配線図を参照しながら配線してください。
  #### LATTEPANDA IOTAへの配線


   1. USBケーブル（白2本）USB延長ケーブルを取り付ける。
   ![](./Media/cable_build01.JPG)


   1. USBケーブル（CtoC 黒）を画像の矢印の箇所へ取り付ける。
   ![](./Media/cable_build02.JPG)


   1. HDMIケーブルを取り付ける。
      天板のHDMIパネルマウントに取りつけるため少し長さを確保してまとめる
   ![](./Media/cable_build03.JPG) 

  
   1. 表示灯PC接続ケーブルを取りつける。（L字ピンヘッダ使用）
      - GPIO2 赤
      - GPIO3 緑
      - GPIO4 青
      - GND 黒
   ![](./Media/cable_build04.JPG)  

   
#### 各基板への配線


   1. 「USB出力9軸IMUセンサモジュールV3」と接続（USBケーブル（白））
   ![](./Media/cable_build05.JPG)  


   1. 写真矢印部分にジャンパコネクタを挿す。（J31、J32）
     ![](./Media/cable_build06.JPG)　
   

   1. 下記ケーブルをMujina-Boardへ挿す。
   - ①DCファンケーブル x2
   - ②表示灯用RGBケーブル x2
   - ③LATTEPANDA IOTA→USBケーブル（CtoC黒）
   - ④LATTEPANDA IOTA→USBケーブル（AtoC白）
   - ⑤EC5toXT60電源ケーブル x2
   - ⑥電源スイッチケーブル
   - ⑦表示灯PC接続ケーブル
   - ⑧USB-CAN無線ブレーキボタンケーブル
   - ⑨USB-CANブレーキボタンジャンプケーブル
   
   ![](./Media/cable_build07.JPG)

   


#### モーターケーブルの配線

   1. モーターケーブル左頭150㎜
   2. モーターケーブル左頭250㎜
   3. モーターケーブル右頭350㎜
   4. モーターケーブル左頭150㎜
   5. モーターケーブル左頭250㎜
   6. モーターケーブル右頭350㎜
   7. モーターケーブル左頭350㎜
   8. モーターケーブル左頭450㎜
   9. モーターケーブル右頭600㎜
   10. モーターケーブル左頭350㎜
   11. モーターケーブル左頭450㎜
   12. モーターケーブル右頭600㎜
![](./Media/mujina_motorID.PNG)
   

 





   基板のXT30(2+2)と前後のモーターをそれぞれモーターケーブルで接続する。
   ※CANの1chと2chで挿す箇所が指定されています。
   - 1ch（赤枠） ID 1 2 3 4 5 6
   - 2ch（橙枠） ID 7 8 9 10 11 12

   ![](./Media/cable_build08.JPG) 


   後方のモーターケーブル、USB延長ケーブルはバッテリーケースの上部を画像のように通す。

   ![](./Media/cable_build09.JPG)

   画像のように仕上げます。
   ![](./Media/cable_build10.JPEG) 



   USBハブは両面テープにて取り付けてください。開発状況により、ゲームコントローラーに付属するUSB延長ケーブルも併せてご使用ください。
   ![](./Media/cable_build11.JPG)
