MT7621A open hardware board by DAS-Security HATLab, for security research and embedded development.

## Specs

| Item | Detail |
|---|---|
| SoC | MediaTek MT7621A · MIPS dual-core |
| RAM | 512 MB DDR3 |
| Flash | 512 KB SPI-NOR + 128 MB SPI-NAND |
| Network | 5× GbE (MT7530) + SFP |
| USB | 1× USB 3.0 |
| Expansion | 3× PCIe · 2× UART · TF · GPIO |
| Power | Type-C PD / DC 12V / PoE |

## Repositories

| | |
|---|---|
| [uboot](https://github.com/Hatlab-Gateboard-One/uboot) | U-Boot 2026.10 + web recovery |
| [docs](https://github.com/Hatlab-Gateboard-One/docs) | Schematic · pinout · electrical specs |
| [bsp](https://github.com/Hatlab-Gateboard-One/bsp) | Vendor OpenWrt / U-Boot patches |

## Web Recovery

Plug in Ethernet, hold any key for 2 seconds at boot, open the board's IP in a browser:

- Flash firmware (sysupgrade or kernel + rootfs)
- Replace U-Boot bootloader
- Back up and restore factory data
- Run serial commands
- Boot an image from RAM
