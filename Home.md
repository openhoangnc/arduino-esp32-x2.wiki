# How to use arduino-esp32-x2 package
To use the arduino-esp32-x2 packages, follow these steps:

1. Set the platform_packages field in your platformio.ini file as follows:

```yml
platform_packages = framework-arduinoespressif32 @ https://github.com/openhoangnc/arduino-esp32-x2.git
```

2. Define ESP32_DUAL_TASK in the build_flags field of the same file:

```yml
build_flags = -D ESP32_DUAL_TASK
```

3. Optionally, remove the current framework-arduinoespressif32 package using this command:

```yml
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