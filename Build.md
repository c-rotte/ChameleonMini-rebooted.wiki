0) Dependencies
```
paru avr-libc
paru avr-binutils
paru avr-gcc
paru avrdude
paru libusb
```

1) Build
```
git clone https://github.com/c-rotte/ChameleonMini-rebooted.git
cd ChameleonMini-rebooted
cd Firmware/ChameleonMini
make
```

2) Scramble
```
python3 ./Software/Tools/crypt_operations.py scramblehex ./Firmware/ChameleonMini/ChameleonMini.eep ./Firmware/ChameleonMini/ChameleonMini.eep.scramble
python3 ./Software/Tools/crypt_operations.py scramblehex ./Firmware/ChameleonMini/ChameleonMini.hex ./Firmware/ChameleonMini/ChameleonMini.hex.scramble
```