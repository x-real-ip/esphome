https://github.com/Laxilef/OTGateway/wiki#quick-start

Firmware version: 1.5.1

Renovate opens a PR when a newer firmware is released. Download its `firmware_d1_mini_*.bin` and
`filesystem_d1_mini_*.bin` from the release, replace the files here, update the commands below and flash.

1. Flash Wemos D1 mini with the firmware

```bash
sudo esptool write_flash --erase-all 0x0 ./firmware_d1_mini_1.5.1.bin
```

2. Flash Wemos D1 Mini with filesystem

```bash
sudo esptool write_flash 0x300000 ./filesystem_d1_mini_1.5.1.bin
```


