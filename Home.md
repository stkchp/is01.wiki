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


- arch/arm/kernel/setup.c

```
setup_arch()
  setup_processor()
    lookup_processor_type(read_cpuid_id())
    printk("CPU: %s [%08x] revision %d (ARMv%s),
      cr=%08lx\n", cpu_name, read_cpuid_id(),
      read_cpuid_id() & proc_arch[cpu_architecture()], cr_alignment)
    // CPU: ARMv7 Processor [510f00f2] revision 2 (ARMv7), cr=10c5387f
    cacheid_init()
    // CPU: VIPT nonaliasing data cache, VIVT ASID tagged instruction cache
    cpu_proc_init()
    // 
  setup_machine(machine_arch_type)
    lookup_machine_type()
  if(softreboot)
    reboot_setup("s")
  // bootパラメータ解析
  ...
  paging_init(mdesc)
  request_standard_resources(&meminfo, mdesc)
  cpu_init()
  early_trap_init()
```

- arch/arm/mach-msm/board-deckard.c

```
マシンタイプは"deckard"で作られている模様


machine_is_deckard()で判断



qsd8x50_init()
  socinfo_init() -- /sys/devices/system/soc以下を作成する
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
  qsd8x50_cfg_smc91x() -- ほぼ何もしていない
  msm_acpu_clock_init(&qsd8x50_clock_data)
    mutex_init(&drv_state.lock)
    acpu_freq_tbl_fixup() -- CDMA向けの設定
    acpuclk_init() -- 
    lpj_init()
    cpufreq_table_init()
    cpufreq_frequency_table_get_attr(freq_table, smp_processor_id())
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

- iomem

```
00000000-00000000 : smc91x.0
02cc2000-02ec1fff : kgsl_phys_memory
  02cc2000-02ec1fff : kgsl
20000000-2e7fffff : System RAM
  20030000-204e2fff : Kernel text
  204e4000-20655ef3 : Kernel data
88000000-880000ff : s1r72v05.0
a0000000-a001ffff : kgsl_reg_memory
a0100000-a01001ff : msm_tsif.0
a0200000-a0200fff : msm_serial_hs.0
a0300000-a0300fff : msm_sdcc.1
a0400000-a0400fff : msm_sdcc.2
a0700000-a0700004 : audio_base_addr
a0800000-a08003ff : msm_hsusb_host.0
  a0800000-a08003ff : msm_hsusb_otg
    a0800000-a08003ff : msm_hsusb_periphera
a0a00000-a0a007ff : msm_nand_phys
a1200000-a1200fff : spi_base
a9900000-a9900fff : msm_i2c.0
  a9900000-a9900fff : msm_i2c
a9c00000-a9c00fff : msm_serial.2
  a9c00000-a9c00fff : msm_serial
aa200000-aa2effff : mdp
aa300000-aa300fff : tssc
  aa300000-aa300fff : msm_touchscreen
aa400000-aa400fff : tvenc
aa600000-aa600fff : pmdh
aa700000-aa700fff : emdh
```

- ioports

```
00000013-00000013 : gpio_ext_wake
00000015-00000015 : gpio_host_wake
00000044-00000044 : aux_pcm_dout
00000045-00000045 : aux_pcm_din
00000046-00000046 : aux_pcm_syncout
00000047-00000047 : aux_pcm_clkin_a
0000008e-0000008e : cc_i2s_clk
0000008f-0000008f : sdac_wsout
00000090-00000090 : sdac_din
00000091-00000091 : sdac_dout
00000092-00000092 : audio_master_clkout
```

- partitions

```
major minor  #blocks  name

  31        0      11264 mtdblock0
  31        1       5120 mtdblock1
  31        2      11264 mtdblock2
  31        3       1536 mtdblock3
  31        4      11520 mtdblock4
  31        5     262144 mtdblock5
  31        6       3072 mtdblock6
  31        7     102528 mtdblock7
 254        0   33554432 stheno
 179        0    3870720 mmcblk0
 179        1    3670016 mmcblk0p1
 179        2     200704 mmcblk0p2
```