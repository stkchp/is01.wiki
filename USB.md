古いmsm kernelでは以下の名前で呼ばれている

    msm_hsusb

## msm kernel 3.x系

以下のconfigが存在
 
```
config USB_EHCI_MSM_72K
        bool "Support for Legacy Qualcomm on-chip EHCI USB controller"
        depends on USB_EHCI_HCD && USB_MSM_OTG_72K && ARCH_MSM
        ---help---
          This driver enables support for USB host controller
          in pre 8660 qualcomm chipsets(8660, 7X30, 8X50 and 7X27).

config USB_FS_HOST
        bool "Support for Full Speed Host Mode"
        depends on USB_EHCI_MSM_72K && ARCH_QSD8X50
        default n
        ---help---
          Enables support for the full speed USB controller core present
          on the Qualcomm chipsets
```

操作方法とかを見るならこのへんを引っ張ってくるのがよさそう
qsd8x50だけ`USB_PHY_MODEL_180NM`なので、他のデバイスと若干異なる模様(HOST時のFSサポートの為？)
コード関係は以下が関係しそう

```
arch/arm/mach-msm/board-qsd8x50.c
arch/arm/mach-msm/devices-qsd8x50.c

drivers/usb/host/ehci-hcd.c
drivers/usb/otg/msm72k_otg.c
drivers/usb/gadget/msm72k_udc.c
```