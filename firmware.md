### ファームウェアの書き込み
   USB出力9軸IMUセンサモジュールV3とMujina-BoardのUSB-CANは下記リンクを参考の上、ファームウェアの書き込み後に機体へ組み込んでください。
- #### [「USB出力9軸IMUセンサモジュールV3」](https://github.com/rt-net/rt-usb-9axis-imu3-stm32duino-fw)ファームウェアリポジトリ
  - 書き込むバイナリファイルは[こちら](https://github.com/rt-net/rt-usb-9axis-imu3-stm32duino-fw/releases/tag/v0.1.1)です。
  - 書き込みツール
    - STM32CubeProg
- #### [USB-CANインタフェース](https://github.com/rt-net/candleLight_fw/tree/feature/add_brake_button_via_can_connection_mujina)ファームウェアリポジトリ
  - 書き込むバイナリファイルは[こちら](https://github.com/rt-net/candleLight_fw/releases/tag/v0.1.0-Mujina_Board_USBCAN)です。
  - 書き込みツール
    - STM32CubeProg
    - 「ST-Link V2」もしくは「ST-Link V3」
      - 書き込みは下記矢印の「ST-Link」から行ってください。
  ![](./Media/usb_can.jpeg)