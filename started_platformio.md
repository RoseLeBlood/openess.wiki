# 1.0 Generel informations

### Setting Up Development Environment

#### PlatformIO

OpenESS++ is made for use with [platformio](http://platformio.org/), an advanced ecosystem for microcontroller
development. To get started with coding esphomelib applications, you first have to
[install the atom-based platformio IDE](http://platformio.org/platformio-ide) or for advanced users,
[install the command line version of platformio](http://docs.platformio.org/en/latest/installation.html).

Then create a new project for an [ESP32-based board](http://docs.platformio.org/en/latest/platforms/espressif32.html#boards)
(for example, `esp32doit-devkit-v1`). Then open up the newly created `platformio.ini` file and insert

```ini
; ...
platform = espressif32
board = esp32doit-devkit-v1
framework = esp-idf
lib_deps = openess
```
Finally, create a new source file in the `src/` folder (for example `main.cpp`) and start coding with openess.
