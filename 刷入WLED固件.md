### Flash写入工具1: esptool

- 首先，需要按[这里](https://github.com/espressif/esptool)的方法一步一步安装esptools.py.
- 下载最新版本的[固件release binary](https://github.com/Aircoookie/WLED/releases)文件!
- 确认只有1个ESP设备连接到你的电脑上!否则可能写入错误。如果你知道确切的串口号，也可以通过在`write_flash`后附加参数`-port COM3`来写入（这里指定了利用com3口来写入）
- 执行命令:
ESP8266
```
esptool.py write_flash 0x0 .\WLED_XXX.bin
```
ESP32 (你需要提前安装好对应的bootloader)
```
esptool.py write_flash 0x10000 .\WLED_XXX.bin
```
如果ESP32模块是新的，你需要先写入bootloader.如果你是用 Arduino sketch运行则它不是必须的。你可以找在0.9.1的发布资源中找到对应的bootloader文件.
```
esptool.py write_flash 0x0 .\esp32_bootloader.bin
```
当 esptool.py 提示`Connecting...`,一些ESP32开发板需要你按住boot按钮(在usb端口连接前按住一会儿)  
- 如果显示错误，需要在重新写入前擦除  (注意: 它会擦除ESP上所有存储!)
```
esptool.py erase_flash
```

### Flash写入方法2: [ESP Home Flasher](https://github.com/esphome/esphome-flasher/releases) 工具

它是一个图形化的工具，对大多数人更建议，因为它比esptool更容易使用.
对大多数的ESP32板，你只需要按一些按钮就可以上载:
> Hold both buttons down, plug it in, start flashing, then when is tries to detect, let go of the button to the left of the USB as you look at it, then when it detects the board type, let go of the other button.

### Flash写入方法3: OTA update

 You can alternatively use my [basic HTTP OTA updater](https://github.com/Aircoookie/ESP8266MinimalHTTPUpdater) sketch and upload the binary! This requires the Arduino IDE and ESP8266 core installed.
If your device is already running a firmware with built-in OTA capability, you can probably use that as well.

### 我需要用哪个版本?

我建议使用最新版本。请按下面提示找到合适的版本:

Binary Name | 对应设备
| --- | --- |
| WLED_0.x.x_ESP8266.bin | NodeMCU, Wemos D1 mini, ESP-12, 所有有4Mbflash的ESP8266.推荐. ( GPIO2的数据管脚 Ledpin)
| WLED_0.x.x_ESP32.bin | 所有的ESP32设备(try [this](https://github.com/Aircoookie/WLED/issues/517#issuecomment-571333712) if the WLED-AP doesn't appear after flashing) |
| WLED_0.x.x_ESP8266_1M_ota.bin | ESP-01 (black PCB), 大多数 Sonoff devices, ESP8265, 所有有1Mb的ESP8266. 这个版本禁用了一些接口 (Alexa, Blynk, Hue sync, Infrared) 为了支持无线升级. |
| WLED_0.x.x_ESP8266_1M_full.bin | ESP-01 (black PCB), 大多数 Sonoff devices, ESP8265, 所有1Mb的ESP8266，这个版本有所有功能但不支持无线升级. |
| WLED_0.x.x_ESP8266_512k.bin | ESP-01 (blue PCB), 老的Sonoff devices, 所有只有512Kflash的ESP8266. 接口 (Alexa, Blynk, Hue sync, Infrared) 被禁用，且没有OTA. 不支持所有的特性. |
| WLED_0.x.x_ESP8266_ledpinY.bin | 对有 4Mb flash ESP8266和WS2812b的定制版本. LED pin is changed (默认是GPIO2). LED pin 4 用在QuinLed Dig Uno 板. (这里GPIOY和没有DY对于GPIO映射，需要确定你的板子具体情况!) |
| WLED_0.x.x_ESP8266_apa102.bin | 对有 4Mb flash ESP8266和APA102LEDs  的定制版(时钟clock pin GPIO0, 数据data GPIO2).
| WLED_0.x.x_ESP8266_ws2801.bin | 对有 4Mb flash ESP8266和 WS2801 LEDs 的定制版 (时钟clock pin GPIO0, 数据data GPIO2).
| WLED_0.x.x_ESP32_ledpinY.bin | 对ESP32 和WS2812b的定制版， LED pin 被改变(默认是GPIO2). LED pin 16被用在QuinLed Dig Uno板. |
| esp32_bootloader.bin | 不是一个WLED应用，仅仅是对于新的ESP32在刷入WLED前的引导固件|

