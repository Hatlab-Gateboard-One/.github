## HATLab GateBoard-One

An MT7621A-based open hardware board by DAS-Security HATLab, designed for security research and embedded development.

### Specs

| | |
|---|---|
| SoC | MediaTek MT7621A (880MHz, MIPS dual-core) |
| RAM | 512MB DDR3 |
| Storage | 512KB SPI-NOR (boot) + 128MB SPI-NAND |
| Network | 5× GbE (MT7530 switch) + SFP cage |
| USB | 1× USB 3.0 |
| Expansion | 3× PCIe, 2× UART, TF card, GPIO |
| Power | Type-C PD / DC 12V / PoE |

### Repositories

| Repo | Description |
|---|---|
| [uboot](https://github.com/Hatlab-Gateboard-One/uboot) | U-Boot 2026.10 with browser-based recovery (flash, backup, serial console) |
| [docs](https://github.com/Hatlab-Gateboard-One/docs) | Hardware documentation: schematic, pinout, electrical specs |
| [bsp](https://github.com/Hatlab-Gateboard-One/bsp) | Vendor OpenWrt / U-Boot board patches |

### Web Recovery

The U-Boot build includes a built-in web page for firmware recovery — no serial cable or TFTP server needed:

- Flash sysupgrade image (auto-extracts kernel + rootfs)
- Replace U-Boot bootloader
- Back up / restore factory data and UBI volumes
- Run serial commands from the browser
- Boot an image from RAM without touching flash

Connect an Ethernet cable, hold any key during the 2-second boot window (or let boot failure trigger it automatically), and open `http://192.168.100.1/` in a browser.
