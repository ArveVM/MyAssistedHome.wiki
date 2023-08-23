# Current setup


### HA-hardware/OS/Storage:
- OS:     unRaid 6.12.2
- Casing: 
  - InterTech 4U-4408: [specs](https://www.inter-tech.de/productdetails-142/4U-4408_EN.html), 2x4 hot-swap bays with 2xSFF-8087
  - Corsair RM750e PSU
- System:
  - Gigabyte Z690 Gaming X DDR4 rev1.1 [specs](https://www.gigabyte.com/Motherboard/Z690-GAMING-X-DDR4-rev-11#kf) and [manual](https://download.gigabyte.com/FileList/Manual/mb_manual_z690-gx-series_e_1002.pdf?v=09160dc4b5477d99eca79de3eb05a70b)
  - i5-13500 - stock cooler
  - 2x8 GiB, Kingston FURY Beast RGB DDR4-3200
- Storage:
  - mobo PCIe 4.0 M.2 connected:
    - 1TB WD Black SN770 M.2 PCIe 4.0 NVMe » Appdata/System
    - 1TB WD Black SN770 M.2 PCIe 4.0 NVMe » Download
  - mobo sata connected:
    - 128gb SSD for cashe download: Lite-On LCS-128L9S - 520/320 MB/s Read/Write - 94K/75K IOPS
    - 128gb SSD for backup-staging: Kingston SV300S37A/120G - 450/450 MB/s Read/Write - 85K/55K IOPS
  - LSI 9211-8i 6G SAS HBA    (running at 5Gt/s due to pcieX4  (LnkSta: Speed 5GT/s, Width x4 (downgraded) [see Vlad's comment](https://www.facebook.com/groups/217132562182318/permalink/1383651422197087/)
    - Array parity: 10tb WD red plus 7200rpm (WDC_WD101EFBX)
    - Array data: 
      - 10tb WD red plus 7200rpm (WDC_WD101EFBX)
      - 2 x 4tb WD red 5400rpm (WDC_WD40EFAX)
      - 1 x 4tb HGST 7200rpm (HGST_HUS724040ALA640)
    - pool-Frigate: 80gb really old Segate Barracuda for Frigate NVR snapshots/recordings (ST380815AS)
  - USB-connected:
    - 1tb usb-drive for backup: (WDC_WD10EADS, Caviar Green 5400rpm in usb-enclosure, separate power-supply)
- other
  - m.2 pcie coral tpu 
  - USB:
    - Zigbee USB-stick: Sonoff3p -> zigbee2mqtt-docker
    - Edge TPU: Coral USB Accelerator -> Frigate-docker


<details>
  <summary> Click to unfold old setup </summary>

### HA-hardware/OS/Storage, until June-2023:
- Dell optiplex 9020 SFF: [specs](https://www.dell.com/support/manuals/no-no/optiplex-9020-desktop/opt9020sffom-v2/specifications?guid=guid-0805b167-15c7-4302-a0b4-aabdc5e358a3&lang=en-us)  /  [User manual](https://www.dell.com/support/manuals/no-no/optiplex-9020-desktop/opt9020sffom-v2/system-board-components?guid=guid-f9b65300-4829-4b63-9770-237e6c10dcc7&lang=en-us), [front&back-panel (usb2vs3 -> page3&4)](https://dl.dell.com/manuals/all-products/esuprt_desktop/esuprt_optiplex_desktop/optiplex-9020-desktop_setup%20guide_en-us.pdf)
  - i5-4590 CPU @ 3.30GHz
  - 4x4GB ram, DDR3 1600
  - unRaid 6.11.5
- Storage:
  - motherboard sata connected:
    - 128gb SSD for cashe/dockers: Lite-On LCS-128L9S - 520/320 MB/s Read/Write - 94K/75K IOPS
    - 128gb SSD for??-: Kingston SV300S37A/120G - 450/450 MB/s Read/Write - 85K/55K IOPS
  - LSI 9211-8i 6G SAS HBA    (running at 5Gt/s due to pcieX4  (LnkSta: Speed 5GT/s, Width x4 (downgraded) [see Vlad's comment](https://www.facebook.com/groups/217132562182318/permalink/1383651422197087/)
    - 10tb WD red plus (parity)
    - 2*4tb WD red (data)
    - 80gb really old Segate Barracuda for Frigate NVR snapshots/recordings
  - USB-connected
    - 1tb usb-drive for backup: WD WD10000EB035-01 Elements
- other
  - USB:
    - Zigbee USB-stick: Sonoff3p -> unRaid-docker
    - ~~ConbeeII zigbee-stick - HA-addon~~
    - Edge TPU: Coral USB Accelerator -> Frigate-docker
  
</details>

<br />

### User-Devices:
- Various Android Devices (phones, android-tablets)
- Windows laptops


### Networking:
- Ubiquiti UniFi Dream Machine Pro
- Ubiquiti UniFi Switch US-16-150W
- Ubiquiti UniFi Switch Lite 8 PoE
- Ubiquiti UniFi USW Flex Mini
- Ubiquiti UniFi 6 Lite


### Cameras:
 - 2 x Reolink RLC810A 4mm (4K, Poe)
 - 1 x Reolink RLC520 4mm (HD, PoE)
 - 1 x Simicam 2,8mm (HD, PoE)
 - 2 x D-link DCS-8302LH (HD, RJ45-nonPoW/wifi)
 - 1 x old crappy D-link DCS-930L (low-low-res, RJ45-nonPoW/wifi)


### Media:
- Google Chromecast
- Google Mini
- Google Nest Hub
- Lenovo Smartwatch


### Pucks/Plugs:
- [Shelly pucks](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/shelly.md)
- [Shelly plugs](https://github.com/ArveVM/HomeAssistantConfig4/blob/master/avm_yaml/packages/integrations/shelly.md)
- ApexPlug (https://www.zigbee2mqtt.io/devices/HLU2909K.html#datek-hlu2909k)
- Ikea E1603 (https://www.zigbee2mqtt.io/devices/E1603_E1702_E1708.html)

### Lights:
- Ikea styrbar
- Ikea bulbs
- Namron led-strip RGBW
- Shelly Duo RGB
- Some RF-controlled "kubbelys"

### Sensors:
- Aquara temp/humidity sensor
- Reed-switch (wired to Shelly1)
- Netatmo
- Mi BT-temp
- Inkbird TH2/P01B 012
- Inkbird iBBQ4
- Eva meeter-reader (https://www.zigbee2mqtt.io/devices/HSE2905E.html#datek-hse2905e)


### Integrations:
_(info due to be migrated to int-section in wiki)_
