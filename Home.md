# How to use arduino-esp32-x2 package
To use the arduino-esp32-x2 packages, follow these steps:

1. Set the platform_packages field in your platformio.ini file as follows:

```ini
platform_packages = framework-arduinoespressif32 @ https://github.com/openhoangnc/arduino-esp32-x2.git
```

2. Define ESP32_DUAL_TASK in the build_flags field of the same file:

```ini
build_flags = -D ESP32_DUAL_TASK
```

3. Optionally, remove the current framework-arduinoespressif32 package using this command:

```sh
rm -rf ~/.platformio/packages/framework-arduinoespressif32
```

4. In your main.cpp file, add the setup2 and loop2 functions as shown below:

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

This code sets up a BLE keyboard and prints a message to it using the loop2 function when it is connected.

You can copy and paste this content into a new platformio.ini file in your project directory.

```ini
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
This file sets up the ESP32 platform and includes the arduino-esp32-x2 package, which provides the setup2 and loop2 functions. It also defines the build flags and library dependencies needed to use these functions with the NimBLE and ESP32 BLE Keyboard libraries. Finally, it sets some build and upload parameters specific to the esp32dev board.
