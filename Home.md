# How to use arduino-esp32-x2 packages

Set platform_packages as `framework-arduinoespressif32 @ https://github.com/openhoangnc/arduino-esp32-x2.git`

And define `ESP32_DUAL_TASK` in build_flags

Like this

```yml
[env:esp32dev]
platform = espressif32
platform_packages = framework-arduinoespressif32 @ https://github.com/openhoangnc/arduino-esp32-x2.git
framework = arduino
board = esp32dev
board_build.partitions = huge_app.csv
upload_speed = 921600 ; CP2102
; upload_speed = 2000000 ; CH340
monitor_speed = 115200
lib_deps = 
  h2zero/NimBLE-Arduino@^1.4.1
  t-vk/ESP32 BLE Keyboard@^0.3.2
build_flags = 
  -D USE_NIMBLE
  -D ESP32_DUAL_TASK
```

You might need to remove the current framework-arduinoespressif32 package using this command:
```sh
rm -rf ~/.platformio/packages/framework-arduinoespressif32
```

Then in `main.cpp` file, you add setup2 and loop2 functions and see how it works.

```cpp

#include <Arduino.h>
#include <BleKeyboard.h>

BleKeyboard keyboard("BLE Keyboard");

void setup() {
  Serial.begin(115200);
  Serial.println("Serial started");
}

void setup2() {
  keyboard.begin();
}

void loop() {
  Serial.println("Hello world in serial");
  sleep(1);
}

void loop2() {
  if (keyboard.isConnected()) {
    keyboard.println("Hello world in BLE");
    sleep(3);
  }
}

```
