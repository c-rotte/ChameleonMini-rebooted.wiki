https://github.com/iceman1001/ChameleonMini-rebooted/wiki/Flashing-Linux-(Unix)

_Next, put the device in bootloader mode as described here: keep the black button pressed while plugging Chameleon USB to your Linux box._
_Now go with the following use of dfu-programmer:_
```
sudo dfu-programmer atxmega32a4u erase --force
sudo dfu-programmer atxmega32a4u flash --eeprom --force --suppress-validation ./firmware_official_new/ChameleonMini.eep.scramble
sudo dfu-programmer atxmega32a4u flash --force --suppress-validation ./firmware_official_new/ChameleonMini.hex.scramble
```