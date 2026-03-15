# Switchbot Air Purifier - Matter Softbrick Recovery

**DISCLAIMER**
This guide is provided for informational purposes only. The author assumes no responsibility or 
liability for any damage to equipment, personal injury, or voided warranties resulting from 
following these instructions. Proceed at your own risk. If you are unsure about any step, consult
a qualified professional.

## Problem

The [Switchbot Air Purifier](https://eu.switch-bot.com/products/switchbot-air-purifier-table) may 
choke on bad configuration data in its non-volatile flash storage (NVS) during Matter initialization
and then get stuck in a boot loop due to improper error handling. The boot loop persists over power 
cycles and can only be resolved by opening the device and forcing it into a special mode that allows 
overwriting the whole configuration data partition. So, a classic firmware bug but with really bad 
consequences.

As Amazon is full of reviews of devices that suddenly stopped working so I'm writing this guide
to hopefully help other people recovering their devices.


## Diagnosis

1. Device suddenly doesn't successfully boot anymore
2. Buttons don't work
3. BLE / Matter / WIFI access impossible
4. Factory reset by holding the "Power" button for 15s doesn't work
5. DC wall plug is OK (24V). Try another 24V/2A plug if in doubt

If 1 to 5 is true: congratulations! You might be a victim of the Matter softbrick bug.
The good news is: it's probably repairable. The bad news is: it takes quite a few steps to do so.

Another symptom may be a short, periodic humming of the internal buzzer every few seconds. This is 
a strong indicator for any kind of boot loop - either due to power issues or a softbrick.

## Preparations

To verify it's actually the Matter softbrick, we need to inspect the device log with an UART 
logger during boot.

1. Disassemble device to get access to the mainboard
2. Check board layout
3. Test voltage rails
4. Check J1 Header
5. Connect UART to see ESP32 logs

### P.1 Disassembly

First, remove the table on the top by following the instructions in the manual in reverse order.

<https://www.manualslib.com/guide/3681592/switchbot-air-purifier-table-manual.html#installation>

Now you can access the screws to remove the fan guard.

![Fan Guard](assets/fan_guard.jpg)

![Fan Guard Detail](assets/fan_guard_detail.jpg)

Finlly, remove the mainboard's top cover.

![Mainboard Top Cover](assets/mainboard_cover.jpg)

### P.2 Check Board Layout

The relevant ICs on batch 2452 of the board are:

- U3: 5V->3V3 converter (unknown, LOD?)
- U4: ESP32-C3 (main) -> this is the one we want to get the log from
- U5: APT32S1028 (fan control etc.)
- U7: T2284Q (24V->5V buck converter)

![Mainboard](assets/mainboard.jpg)

Locate all ICs on your board and also find J1 (2x4 Dupont) which is the combined debug header and
UART interface of U4/U5 we want to connect to.

If you don't find those components on your board, you may have a different revision and this 
recovery procedure may not work for you.

### P.3 Test Voltage Rails

**Power on** without any connectors attached, except J8 (power).

#### J8 Power Connector

Check if DC wall plug power is properly received from daughterboard.

- Pin 1: 24V
- Pin 2: GND

#### U7 T2284Q

Check VOUT pins for stable 24V -> 5V conversion.

```
             ┌───U───┐
 VOUT (5V) 1 │       │ 8  VIN (24V)
 VOUT (5V) 2 │T2284Q │ 7  
      GND  3 │       │ 6       
      GND  4 │       │ 5       
             └───────┘
```

#### U3

Check 3V3 pin for stable 5V -> 3V3 conversion.

```
        ┌───U───┐
 5V   1 │       │ 4  
 GND  2 │  ???  │   
 3V3  3 │       │ 5  5V     
        └───────┘
```

### P.4 Check J1 Header

**Power off**

Check for continuity between U4 and U5 pins and the following header pins of J1. Most of the
header pins are also connected to one of the various test points (TPx) on the board.

Note: the ESP32-C3 uses QFN packaging, that is, you'll need a very small probe to reach its pins
under the package.

| J1 Pin  | Test Point | U4 ESP32-C3 Pin | U5 APT32S1028 Pin |
|---------|------------|-----------------|-------------------|
| 1       | TP5        | 2+3 (VDD 3V3)   |                   |
| 2       | TP9        | 6   (GPIO2)     |                   |
| 3       | TP10       | 27  (U0RXD)     |                   |
| 4       | TP6        | 28  (U0TXD)     |                   |
| 5       |            | 33  (GND)       | 2  (GND)          |
| 6       | TP8        |                 | 23                |
| 7       | TP12       |                 | 3                 |
| 8       | TP7/TP11   |                 | 5                 |

### P.5 Connect UART Adapter

**Power off**

Any UART adapter will do. I'm using a combined UART/I2C/SPI/JTAG to USB adapter.

| J1 Pin  | UART Adapter |
|---------|--------------|
| 3 - RX  | TX           |
| 4 - TX  | RX           |
| 5 - GND | GND          |

![UART Adapter](assets/uart.jpg)

Fire up the serial terminal of your choice, i.e. CuteCom.

Connect with default settings (115200 Baud, 8 data bits, flow control: off, parity: off).

**Power on**

You should now see a boot log similar to this:

```text
Rebooting...
ESP-ROM:esp32c3-api1-20210207
Build:Feb  7 2021
rst:0xc (RTC_SW_CPU_RST),boot:0xf (SPI_FAST_FLASH_BOOT)
Saved PC:0x40380718
SPIWP:0xee
mode:DIO, clock div:2
Valid secure boot key blocks: 0
secure boot verification succeeded
load:0x3fcd5988,len:0x3a18
load:0x403cc710,len:0x95c
load:0x403ce710,len:0x5ae8
entry 0x403cc710
(91) boot: ESP-IDF v5.0.4-dirty 2nd stage bootloader
(91) boot: compile time 16:50:04
(91) boot: chip revision: v0.4
(94) boot.esp32c3: SPI Speed      : 40MHz
(98) boot.esp32c3: SPI Mode       : DIO
(103) boot.esp32c3: SPI Flash Size : 4MB
(108) boot: Enabling RNG early entropy source...
(114) boot: Partition Table:
(117) boot: ## Label            Usage          Type ST Offset   Length
(124) boot:  0 esp_secure_cert  unknown          3f 06 0000d000 00002000
(132) boot:  1 nvs              WiFi data        01 02 00010000 00006000
(140) boot:  2 nvs_keys         NVS keys         01 04 00016000 00001000
(147) boot:  3 otadata          OTA data         01 00 00017000 00002000
(155) boot:  4 phy_init         RF data          01 01 00019000 00001000
(162) boot:  5 keydata          unknown          fa 06 0001a000 00002000
(170) boot:  6 ota_0            OTA app          00 10 00020000 001e0000
(177) boot:  7 ota_1            OTA app          00 11 00200000 001e0000
(185) boot:  8 fctry            WiFi data        01 02 003e0000 00006000
(192) boot: End of partition table
(197) esp_image: segment 0: paddr=00200020 vaddr=3c140020 size=36b38h (224056) map
(256) esp_image: segment 1: paddr=00236b60 vaddr=3fc94e00 size=04214h ( 16916) load
(261) esp_image: segment 2: paddr=0023ad7c vaddr=40380000 size=0529ch ( 21148) load
(268) esp_image: segment 3: paddr=00240020 vaddr=42000020 size=1312e8h (1250024) map
(556) esp_image: segment 4: paddr=00371310 vaddr=4038529c size=0f960h ( 63840) load
(572) esp_image: segment 5: paddr=00380c78 vaddr=50000200 size=00004h (     4) load
(573) esp_image: segment 6: paddr=00380c84 vaddr=00000000 size=0f34ch ( 62284) 
(592) esp_image: Verifying image signature...
(592) secure_boot_v2: Verifying with RSA-PSS...
(596) secure_boot_v2: Signature verified successfully!
(604) boot: Loaded app from partition at offset 0x200000
(604) secure_boot_v2: enabling secure boot v2...
(609) secure_boot_v2: secure boot v2 is already enabled, continuing..
(616) boot: Checking flash encryption...
(621) flash_encrypt: flash encryption is enabled (1 plaintext flashes left)
(629) boot: Disabling RNG early entropy source...
app_main : reset reason : 4 
build time Jul 16 2025 12:26:43
version V25
ADChardware ver 12 

<snip>

+++++++++++++++++DAC data+++++++++++++

This is Espressif DAC

matter init

wifi_init_sta finished.+++++++++++++++++++++++++
E (1418) chip[DL]: Configuration Manager initialization failed: 5001105
E (1418) esp_matter_core: Failed to initialize CHIP stack
E (1418) esp_matter_core: Error initializing matter
E (1428) app_main: Failed to start Matter, err:-1

abort() was called at PC 0x4200a08d on core 0
```

If the last error messages you receive before reboot indicates a Matter initialization error, then 
you've encountered the Matter softbrick. If you get different errors, this recovery procedure will 
probably not help you.

Also note the dump of the whole partition table. Search for the partition with label "nvs" and 
determine its offset and size. We'll need that later.

## Recovery

1. Force device into flash download mode
2. Check UART connection
3. Backup NVS flash partition (optional)
4. Erase NVS flash partition
5. Power cycle
6. Factory reset

### R.1 Force Download Mode

To activate download mode, GPIO09 must be pulled down during power on. That is:

- Power off first
- Connect ESP32 GPIO9 (Pin 15) to GND (i.e. via pin side of R23)
- Power on
- Wait a few seconds
- The serial output should indicate that the device is in download mode
- Disconnect GPIO9 from GND

### R.2 Check Device

You'll need [esptool](https://github.com/espressif/esptool) to access the ESP32 via UART. It's also
included in the esp-idf development framework. If you have a local ESPHome development setup, you're
also ready to go.

Now determine the device name of your UART adapter (typical `/dev/ttyUSB0` or `/dev/ttyACM0` under 
Linux).

`esptool --port /dev/ttyXXXY --chip esp32c3 chip_id`

Example output

```text
esptool v5.1.0
Connected to ESP32-C3 on /dev/ttyACM0:
Chip type:          ESP32-C3 (QFN32) (revision v0.4)
Features:           Wi-Fi, BT 5 (LE), Single Core, 160MHz, Embedded Flash 4MB (XMC)
Crystal frequency:  40MHz
MAC:                AA:BB:CC:DD:EE:FF
```
If you get a connection error, the device may not be in download mode. Check all steps again.

### R.3 Backup NVS (optional)

Backup your NVS partition first, just in case something goes south during erase.

Do **NOT** simply enter the command below! Get the actual offset and size of your NVS partition 
from the UART log.

`esptool --port /dev/ttyXXXY --chip esp32c3 read_flash 0x10000 0x6000 nvs_dump.bin`

Example output:

```text
Enabling default SPI flash mode...
Configuring flash size...
Note: In case of failure, please set a specific flash size.
Read 24576 bytes from 0x00010000 in 4.1 seconds (47.4 kbit/s) to 'nvs_dump.bin'.
```

### R.4 Erase NVS

Do **NOT** simply enter the command below! Double check offset and size of your NVS partition and 
ensure you erase the same region as in the backup step.

Do **NOT** erase any other partition/region, especially none of the app paritions. It might be
very hard or even impossible to get a firmware back onto the device. **YOU MIGHT BRICK YOUR 
DEVICE** by erasing the wrong region!

`esptool --port /dev/ttyXXXY --chip esp32c3 erase_region 0x10000 0x6000 --force`

Example output:

```text
Enabling default SPI flash mode...
Flash memory region erased successfully in 0.5 seconds.
```

### R.5 Power Cycle

The device should now be able to boot successfully.

### R.6 Factory Reset

As last step, you need to perform a factory reset by holding the power button for at least 15s.
This will restore the device's initial settings which some functions seem to depend on.

For instance, I didn't do a factory reset on my first attempt. As a result, the device seemed to 
be in some kind of dev mode. Even worse, the air quality sensor didn't work. I suspect that the
NVS partition contains some configuration and/or calibration data that the device needs to work
properly. A factory reset will re-initialize the NVS partition with all required default values.

