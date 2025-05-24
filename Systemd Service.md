# 🛠️ Systemd Service for OLED Monitoring

This page explains how to set up a systemd service to automatically start the OLED script on boot.

---

## 📄 Create Service File

```bash
sudo nano /etc/systemd/system/oled-monitor.service
```

Paste the following content:

```ini
[Unit]
Description=OLED Monitor Service
After=network.target

[Service]
ExecStart=/usr/bin/python3 /home/pi/APRS-Pi/APRS-Pi-OLED-V2.3.py
WorkingDirectory=/home/pi/APRS-Pi
StandardOutput=inherit
StandardError=inherit
Restart=always
User=pi

[Install]
WantedBy=multi-user.target
```

**Note:** Adjust paths and user as needed.

---

## 🔧 Enable the Service

```bash
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl enable oled-monitor.service
sudo systemctl start oled-monitor.service
```

---

## 📋 Check Status

```bash
sudo systemctl status oled-monitor.service
journalctl -u oled-monitor.service -b
```
