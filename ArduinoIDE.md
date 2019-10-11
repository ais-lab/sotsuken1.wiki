##### ArduinoIDEを使用して，OpenCMを動かすための設定方法について示します．このページは[OpenCM9.04のe-emanual](http://emanual.robotis.com/docs/en/parts/controller/opencm904/#arduino-ide)に書いてあることをまとめたものです．

#### 1. ArduinoIDEのインストール

 [このページ](https://www.arduino.cc/en/Main/Software)から環境にあった`ArduinoIDE`のソフトウェアをインストールしてください．

#### 2. OpenCMパッケージのインストール

 `ファイル`>`環境設定`を選択し，**追加のボードマネージャURL** に以下のurlを追加する．

 https://raw.githubusercontent.com/ROBOTIS-GIT/OpenCM9.04/master/arduino/opencm_release/package_opencm9.04_index.json

 <div align="center">
 <img src="https://github.com/ais-lab/sotsuken1/wiki/images/01.png" width="px" />
 </div>

 <div align="center">
 <img src="https://github.com/ais-lab/sotsuken1/wiki/images/02.png" width="px" />
 </div>
 
#### 3. Dynamixelライブラリのインストール
