#### OpenCMからDynamixel(AX-12)を動作させるためのマニュアルです．

#### 1. ArduinoIDEの `スケッチ例` > `OpenCM9.04` > `07_DynamixelSDK` > `protocol1.0` > `read_write_ax` を選択しスケッチを開く．

<div align="center">
<img src="https://github.com/ais-lab/sotsuken1/wiki/images/Dynamixel_sketch.png" width="px" />
</div>

#### 2. Dynamixelの *ID* , *BAUDRATE* , *DEVICE_NAME* を書き換えて書き込む．

> 授業内ではOpenCMの拡張ボードを使用するため DEVICE_NAME は "3" にしてください。

<div align="center">
<img src="https://github.com/ais-lab/sotsuken1/wiki/images/sketch02.png" width="px" />
</div>

#### 3. 書き込みが終了したらシリアルモニタを開けて，`Enter`キーを入力する．

<div align="center">
<img src="https://github.com/ais-lab/sotsuken1/wiki/images/sketch03.png" width="px" />
</div>
