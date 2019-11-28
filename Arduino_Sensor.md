### 1. センサをOpenCMに繋げる

OpenCMのピンに[このページ](http://emanual.robotis.com/docs/en/parts/controller/opencm904/#robotis-5-pin-port)を参考にしながらセンサを挿してください。特にグレーのコードがUSBポートの向きになるように注意してください。


### 2. 動作確認を行う
ArduinoIDEの `ファイル` > `スケッチ例` > `OpenCM9.04` > `06_Sensors` からセンサに適したスケッチ例を開いてください。センサとスケッチの関係は以下の通りです。

<div align="center">
<img src="https://github.com/ais-lab/sotsuken1/wiki/images/sensor_program.png" width="400" />
</div>

スケッチ例をコンパイルしOpenCMに送信してください。ArduinoIDEのシリアルモニタからセンサの動作を確認することができます。
