# 🐞 Troubleshooting

A collection of common problems and solutions for the APRS Pi setup.

---

## ❌ GPS Not Detected

- Verify GPSD is running: `sudo systemctl status gpsd`
- Test with `cgps`
- Check `/etc/default/gpsd` config
- Ensure correct device: `/dev/ttyS0` or `/dev/serial0`

## ❌ PPS Not Working

- Ensure `dtoverlay=pps-gpio` is in `/boot/config.txt`
- Check with: `sudo ppstest /dev/pps0`
- Use `ntpq -p` to verify NTP uses PPS

## ❌ OLED Shows Nothing

- Confirm I2C is enabled: `raspi-config`
- Use `i2cdetect -y 1` to see address (0x3C expected)
- Check wiring (VCC, GND, SDA, SCL)
- Run test script manually

## ❌ Direwolf Doesn't Start / No APRS Decoding

- Ensure soundcard input is configured
- Use `direwolf -t 0 -n 1 -c direwolf.conf` to start manually
- Confirm `gpsd` and `hamlib` are installed **before** compiling Direwolf
- Check `kiss` port is correctly used in your scripts

## ❌ Service Won't Start

- Run `sudo systemctl status oled-monitor.service`
- Use `journalctl -u oled-monitor.service`
- Permissions or missing Python packages can cause failure
