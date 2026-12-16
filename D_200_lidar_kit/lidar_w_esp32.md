# $\color{#00c853}{\text{LiDAR with ESP32}}$

ESP32-S3 ဖြင့် D200/LD14P ကို UART data receive လုပ်နိုင်သည်။

## $\color{red}{\text{Wiring}}$

| D200 Pin | ချိတ်ဆက်ရန် |
|---|---|
| Pin 1 PWR/RX | ESP32 GND (internal 6 Hz mode) |
| Pin 2 GND | ESP32 GND |
| Pin 3 TX | ESP32 GPIO18 (RX) |
| Pin 4 VCC | USB 5V |
| အပို GND ကြိုး | ESP32 GND နှင့် USB GND ကို ဆက်ပါ |

> [!IMPORTANT]
> - **Data:** LiDAR TX ကို ESP32 GPIO18 (RX) သို့ ချိတ်ပါ။ Signal သည် 3.3V logic ဖြစ်သည်။
> - **Power:** LiDAR VCC ကို USB 5V သို့ ချိတ်ပါ။
> - **Ground:** LiDAR GND ကို ESP32 GND သို့ ချိတ်ပါ။ ထို့နောက် ESP32 GND နှင့် USB GND ကို အပိုကြိုးဖြင့် ဆက်ပါ။

## $\color{red}{\text{Arduino IDE}}$

- Board: `ESP32S3 Dev Module`
- Port: `/dev/ttyACM0`
- USB CDC On Boot: `Enabled`
- Flash Mode: `QIO 80MHz`
- Flash Size: `16MB (128Mb)`
- PSRAM: `OPI PSRAM`
- Upload Speed: `921600`

Upload ပြီးလျှင် Serial Monitor baud ကို `115200` ထားနိုင်သည်။

## $\color{red}{\text{PlatformIO}}$

PlatformIO Home မှာ **New Project** ကိုနှိပ်ပြီး project ကို အောက်ပါအတိုင်း ဖန်တီးပါ။

- Name: `lidar_w_esp32_test`
- Board: `Espressif ESP32-S3-DevKitC-1`
- Framework: `Arduino`

Linux မှာ board port ကို စစ်ရန်:

```sh
ls /dev/ttyACM* /dev/ttyUSB*
```

လုပ်ဆောင်ရန် အဆင့်များ:

1. LiDAR raw data ကို လက်ခံပါ။
2. Angle, distance နဲ့ intensity တို့ကို decode လုပ်ပါ။
3. 360° scan buffer တည်ဆောက်ပါ။
   - Packet CRC ကို စစ်ဆေးပါ။
   - Packet ထဲက 12 points ကို decode လုပ်ပါ။
   - Points တွေကို 360° buffer ထဲ သိမ်းပါ။
   - 0° ကို ဖြတ်သွားတဲ့အခါ revolution အသစ် သတ်မှတ်ပါ။
   - Scan တစ်ပတ်ပြည့်တဲ့အခါ CSV data ထုတ်ပါ။

## $\color{red}{\text{LiDAR UART}}$

LiDAR UART data baud သည် `230400` ဖြစ်သည်။ ESP32 UART ကို:

```cpp
Serial2.begin(230400, SERIAL_8N1, 18, -1);
```

Upload ပြီးတိုင်း RST/EN ခလုတ်ကို တစ်ချက်နှိပ်နိုင်သည်။

References:

- [D200 LiDAR Kit](./d200_lidar_kit.md)
- [Waveshare D200 LiDAR Kit Wiki](https://www.waveshare.com/wiki/D200_LiDAR_Kit)
