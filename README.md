ESP32-S3 RGB LED Flashing Project

A simple ESP32-S3 Built-in RGB LED project featuring 8 different RGB colors and fast flashing effects using the Adafruit NeoPixel library.

This project is programmed using an Android smartphone with ArduinoDroid.

Features

- Built-in RGB LED control.
- 8 different RGB color effects.
- Fast Red, Blue and White flashing effect.
- Adjustable LED brightness.
- Simple Arduino programming.
- Smartphone-based programming using ArduinoDroid.

Hardware Requirements

- ESP32-S3 Development Board
- Android Smartphone
- USB Data Cable

Software & Library

- ArduinoDroid
- Adafruit NeoPixel Library

LED Configuration

Configuration| Value
Board| ESP32-S3
RGB LED Pin| GPIO 48
LED Count| 1
LED Type| WS2812 / NeoPixel
LED Library| Adafruit NeoPixel
LED Brightness| 50

Project 1: RGB 8 Color Test

The built-in RGB LED displays eight different colors sequentially.

Colors:

1. Red
2. Green
3. Blue
4. Yellow
5. Cyan
6. Magenta
7. White
8. Orange

Each color remains ON for 1 second.

Source Code: "RGB_8_Color_Test/RGB_8_Color_Test.ino"

Project 2: RGB Fast Flashing Effect

This project creates a rapid RGB flashing demonstration using Red, Blue and White colors.

Flashing sequence:

- Red: 3 flashes
- Blue: 3 flashes
- White: 2 flashes
- Repeats continuously.

Source Code: "RGB_Fast_Flash/RGB_Fast_Flash.ino"

Installation

1. Download or clone this repository.
2. Install the Adafruit NeoPixel library.
3. Open the required ".ino" file in ArduinoDroid.
4. Select the ESP32-S3 board.
5. Compile and upload the code.
6. Enjoy the RGB LED effects!

Library Download

Adafruit NeoPixel Library:

https://github.com/adafruit/Adafruit_NeoPixel

"Download ZIP" (https://github.com/adafruit/Adafruit_NeoPixel/archive/refs/heads/master.zip)

Programming Setup

This project was developed using an Android smartphone and ArduinoDroid, without requiring a computer.

Disclaimer

The fast flashing pattern is an educational RGB LED demonstration only. It is not intended for use as an actual emergency vehicle warning system.

Author

Technical BD

YouTube: https://youtube.com/@technicalbdvrj

License

This project is available under the MIT License.