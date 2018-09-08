Welcome to the is01 wiki!

## Androidでデバッグ接続した場合

```
[505951.599629] usb 2-6: new high-speed USB device number 2 using ehci-pci
[505951.748960] usb 2-6: New USB device found, idVendor=04dd, idProduct=9339
[505951.748963] usb 2-6: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[505951.748964] usb 2-6: Product: IS01
[505951.748966] usb 2-6: Manufacturer: SHARP Corporation
[505951.748967] usb 2-6: SerialNumber: SSHDO028789
```

## /proc/mtd

```
dev:    size   erasesize  name
mtd0: 00b00000 00020000 "boot"
mtd1: 00500000 00020000 "cache"
mtd2: 00b00000 00020000 "recovery"
mtd3: 00180000 00020000 "splash"
mtd4: 00b40000 00020000 "ipl"
mtd5: 10000000 00020000 "system"
mtd6: 00300000 00020000 "log"
mtd7: 06420000 00020000 "userdata"
```

## system系をバックアップする

```
# adb shell tar czf - -C /system --exclude ./logphy_mapping.bin --exclude ./proc --exclude ./dev . | sed 's/\r$//' > system.tar.gz
# adb shell tar czf - -C /sqlite_journals . | sed 's/\r$//' > sqlite_journals.tar.gz
```
