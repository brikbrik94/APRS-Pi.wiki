# 📺 OLED Display Setup (2.42" I2C SH1106)

This guide explains how to prepare and test the OLED module for the APRS Pi monitoring system.

---

## 1. 🧪 Required Packages

Install Python dependencies:

```bash
sudo apt install python3-pip
pip3 install adafruit-circuitpython-ssd1306
pip3 install Pillow
```

## 2. ⚙️ Enable I2C

```bash
sudo raspi-config
```

- Go to: `Interface Options` → `I2C` → Enable
- Reboot the Pi

Check if device is connected:

```bash
i2cdetect -y 1
```

Expected output (SH1106 address should appear, e.g. `0x3c`):

```
     0 1 2 3 4 5 6 7 8 9 a b c d e f
00:          -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- -- 
```

## 3. 🧪 Test the Display

Example test script:

```python
import board
import busio
import adafruit_ssd1306
from PIL import Image, ImageDraw, ImageFont

i2c = busio.I2C(board.SCL, board.SDA)
display = adafruit_ssd1306.SSD1306_I2C(128, 64, i2c, addr=0x3C)

display.fill(0)
display.show()

image = Image.new("1", (128, 64))
draw = ImageDraw.Draw(image)
draw.text((10, 20), "OLED OK!", fill=255)

display.image(image)
display.show()
```

---

## 4. 🧵 Wiring Summary

See `Wiring.txt` or `docs/wiring.svg` in this repository for detailed GPIO connections.

