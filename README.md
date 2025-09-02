# AK39XXEV330-tuya-WiFi-cam

> **Status:** root access achieved (entry via SD tmp_test.sh).  
> Root PW extracted: **AK2040jk**
---

## Device Info

- **Purchased from:** [AliExpress listing](https://de.aliexpress.com/item/1005006881775972.html)  
- **Main IC:** Anyka **AK3918EV330** (markings are sometimes rubbed off)  
- **Interfaces observed:**
  - Telnet on **`:23`** → requires login
  - Web server on **`:8000`** → blank page
  - ONVIF endpoint: `http://192.168.0.1:8000/onvif/device_service`
  - Manufacturer advertises RTSP at  
    `rtsp://<ip>:554/jkstream`  
    → stream not working
- **Tuya app:** not tested. In AP mode with no Tuya cloud, no video is exposed.
- **UART:** RX/TX accessible, provides debug logs, requires login.
- also known as Anyka V330 (v380)

---

## Access

- **Entry:** SD card autorun script `tmp_test.sh`
  - Must be placed in SD **root**.
  - Device is picky — only a very old 2 GB card was accepted.
- extracted `/etc/shadow`  
```
root:kRVZynxtm9Jac:0:0:99999:7:::
```
- Root password: `AK2040jk`.  

- Same password reported by others (see [WHID Ninja SNHack post](https://www.whid.ninja/blog/snhack-attack-how-hackers-could-turn-your-smart-pet-feeder-into-an-all-you-can-eat-buffet)).

---

## Findings
- Telnetd is started by default, but requires credentials.  
- The SD card update system executes arbitrary scripts (Factory,Thuya_upd,wifi_test,tmp_test...):
- `tmp_test.sh` confirmed working → root execution on boot.
- Firmware is **very picky** about SD cards (older FAT32 cards with small capacity worked best).  
- Without Tuya app/cloud, AP mode exposes no video streams (web blank, RTSP dead).
  
---

## Related & Similar Projects

### Anyka / V380 / Tuya Ecosystem

- [**E27-Camera-Hack**](https://github.com/e27-camera-hack/E27-Camera-Hack)  
- [**V380-ipcam-firmware-patching**](https://blog.caller.xyz/v380-ipcam-firmware-patching/)  
- [**Teckin TC100 Anyka hacks**](https://github.com/ThatUsernameAlreadyExist/TECKIN-TC100-Anyka-AK3918-camera-hacks)  

- [**plaf203 smart pet feeder**](https://github.com/Dr-Crow/plaf203)  
- Runs very similar firmware (same buildroot & kernel).  
- Contains [`upgrade_on_sdcard.sh`](https://github.com/Dr-Crow/plaf203/blob/main/file_system/usr/sbin/upgrade_on_sdcard.sh) — also present and working here.

- [**Merkury 1080p**](https://github.com/guino/Merkury1080P)  
- Another Anyka 39xx series device.  
