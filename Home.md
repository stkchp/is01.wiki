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

```.shell
bash-4.1# cat /sys/devices/system/soc/soc0/
build_id     id           raw_id       raw_version  version
bash-4.1# cat /sys/devices/system/soc/soc0/build_id
8650B--SDCADLYM
bash-4.1# cat /sys/devices/system/soc/soc0/id
30
bash-4.1# cat /sys/devices/system/soc/soc0/raw_id
640
bash-4.1# cat /sys/devices/system/soc/soc0/raw_version
2
bash-4.1# cat /sys/devices/system/soc/soc0/version
2.0
```

```
qsd8x50_init()
  socinfo_init()
    smem_alloc(SMEM_HW_SW_BUILD_ID, sizeof(struct socinfo_v3))
    smem_alloc(SMEM_HW_SW_BUILD_ID, sizeof(struct socinfo_v2))
    smem_alloc(SMEM_HW_SW_BUILD_ID, sizeof(struct socinfo_v1))
    socinfo_get_id()
    socinfo_init_sysdev()
      sysdev_class_register(&soc_sysdev_class)
      sysdev_register(&soc_sys_device)
      socinfo_create_files(&soc_sys_device, socinfo_v1_files, ARRAY_SIZE(socinfo_v1_files))
      socinfo_create_files(&soc_sys_device, socinfo_v2_files, ARRAY_SIZE(socinfo_v2_files))
      socinfo_create_files(&soc_sys_device, socinfo_v3_files, ARRAY_SIZE(socinfo_v3_files))
  qsd8x50_cfg_smc91x()
  msm_acpu_clock_init(&qsd8x50_clock_data)
  platform_add_devices(devices, ARRAY_SIZE(devices))
  msm_fb_add_devices()
  config_camera_off_gpios()
  qsd8x50_init_host()
  qsd8x50_init_mmc()
  audio_gpio_init()
  msm_device_i2c_init()
  msm_qsd_spi_init()
  i2c_register_board_info(0, msm_i2c_board_info, ARRAY_SIZE(msm_i2c_board_info))
  spi_register_board_info(msm_spi_board_info, ARRAY_SIZE(msm_spi_board_info))
  msm_pm_set_platform_data(msm_pm_data)
  kgsl_phys_memory_init()
  // keypad?
  msm_init_pmic_vibrator()
```
