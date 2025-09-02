# AK39XXEV330-tuya-WiFi-cam

Status: root, no added functionality.


Purchased from aliexpress

https://de.aliexpress.com/item/1005006881775972.html

Main ic (sometimes?) has markings rubbed off.
Its a ak3918ev330

Telnet runs at :23, web at :8000 and ovif seems availible.
Manufacturer claims rtsp at Rtsp://ip:554/jkstream 

Did not try thuya app, but without it and in app mode there is no video. ODM shows some info.
(insert)

UART RX/TX is availible, needs login.

Some research availible at:
https://gist.github.com/faust93/8f857b2bc3f94b79ba1a275f8ed630a9
https://github.com/e27-camera-hack/E27-Camera-Hack/discussions/1
https://blog.caller.xyz/v380-ipcam-firmware-patching/
https://github.com/ThatUsernameAlreadyExist/TECKIN-TC100-Anyka-AK3918-camera-hacks

Pet feeder with same soc and kernel, firmware(?) version
https://github.com/Dr-Crow/plaf203

This script also runs at our device
https://github.com/Dr-Crow/plaf203/blob/main/file_system/usr/sbin/upgrade_on_sdcard.sh

Success:
Gained entry via tmp_test.sh in sd root.
The unit seems very picky with sd cards, only a ancient 2gb one worked.


```
cat /etc/shadow
root:kRVZynxtm9Jac:0:0:99999:7:::
```

Decodes to: **AK2040jk**

also found by https://www.whid.ninja/blog/snhack-attack-how-hackers-could-turn-your-smart-pet-feeder-into-an-all-you-can-eat-buffet easier to google once you know...

same chip?
https://github.com/guino/Merkury1080P
