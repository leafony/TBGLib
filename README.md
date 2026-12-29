# TBGLib

LeafonyのBLEリーフ（[AC02 BLE Sugar](https://docs.leafony.com/leaf/communication/ac02/)）に載っているBluetoothモジュール BGM11x を、ArduinoからBGAPIコマンドで制御するためのライブラリです。Jeff Rowberg氏のBGLib Arduinoライブラリを基にしています。

Arduino library for controlling the BGM11x Bluetooth module on the Leafony BLE leaf ([AC02 BLE Sugar](https://docs.leafony.com/en/leaf/communication/ac02/)) with BGAPI commands. Based on the BGLib Arduino interface library by Jeff Rowberg.

## インストール

**Arduino IDE**：このリポジトリをZIPでダウンロードし、スケッチ → ライブラリをインクルード → .ZIP形式のライブラリをインストール... から追加します。

**PlatformIO**：`platformio.ini` に追加します。

```ini
lib_deps =
  https://github.com/Leafony/TBGLib
```

## 使い方

```cpp
#include <TBGLib.h>
```

BLEでセンサーの値を送るサンプルは [Sample-Sketches](https://github.com/leafony/Sample-Sketches) の `4-Sensors_BLE` などにあります。ほかに必要なライブラリは [ライブラリ一覧](https://docs.leafony.com/environment/libraries/) を参照してください。

## お問い合わせ

質問や不具合の報告は [Leafony Docsの質問フォーム](https://docs.leafony.com/questions/ask/) からお寄せください。

## ライセンス

[MIT](LICENSE)
