# CO2測定システム

# 概要
- ラズパイにCO2センサーを取り付け、ある閾値に従い対応するLEDランプが点灯する
- 閾値の設定値
  - 1000ppmより小さい(安全)：緑
  - 1000ppm以上、2000ppmより小さい(注意)：黄色
  - 2000ppm以上(警告)：赤


# 設計メモ
## MH-Z19Bの接続方法
- ラズパイ -> MH-Z19B
  - 5V(4ピン) -> Vin
  - GND(14ピン) -> GND
  - TXD(8ピン) -> RXD
  - RXD(10ピン) -> TXD

# ラズパイ4　使用メモ
## GPIOの確認方法
- [GPIOのピンアウト図](https://www.raspberrypi.org/documentation/usage/gpio/)
- ラズパイ上で以下のコマンドを叩く
  `pinout`

# 参考ページ
- [Raspberry PiのGPIOを使って電子工作を楽しむ](https://qiita.com/msrks/items/7de29c4294ce677e05a0)
- [virtualenv 基本コマンド使い方](https://qiita.com/th1209/items/84f21a4499548b34ec91)
- [pyenvが必要かどうかフローチャート](https://qiita.com/shibukawa/items/0daab479a2fd2cb8a0e7)