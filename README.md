# Homelab Mini-PC & Server Idle/Load Power Benchmarks (2026 Dataset)

Structured MIT-licensed CSV + JSON hardware reference dataset of **155 homelab mini-PCs, NAS boxes, routers, and compact servers** with measured/rated idle watts, load watts, NIC speeds, RAM limits, ECC support, noise levels, and MSRP.

- **Interactive Rack Electricity & TCO Calculator:** [WattRack Hardware Power Directory](https://wattrack.windseed.app/?utm_source=github&utm_medium=readme&utm_campaign=open_data&utm_content=homelab-mini-pc-server-power-watts-2026-dataset)
- **Files:** `data/homelab-hardware-power-2026.csv` and `data/homelab-hardware-power-2026.json`
- **Notice:** Informational snapshot verified December 2026. Actual wattage varies by SSDs, RAM DIMMs, BIOS C-states, and ambient load.

## Lowest Idle-Power Preview (15 of 155 Systems)

| Model | CPU | Idle | Load | Networking | MSRP |
| --- | --- | ---: | ---: | --- | ---: |
| [Google Coral M.2 Accelerator (A+E / B+M)](https://coral.ai/) | Edge TPU (4 TOPS) | **0.5W** | 2.0W | M.2 PCIe | $25 |
| [Noctua NF-A12x25 PWM](https://noctua.at/) | Sterrox LCP Impeller Fan | **0.5W** | 1.7W | 4-Pin PWM | $32 |
| [Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) | RP3A0 (4x Cortex-A53) | **0.6W** | 2.2W | Wi-Fi 4 / USB OTG | $15 |
| [TP-Link Tapo P115 Energy Monitor](https://www.tapo.com/) | Compact Wi-Fi Energy Meter | **0.6W** | 1800.0W | Wi-Fi / Home Assistant | $15 |
| [Shelly Plus Plug US](https://www.shelly.com/) | ESP32 Local Wi-Fi + MQTT | **0.7W** | 1800.0W | Local Wi-Fi / MQTT / H | $19 |
| [Icy Dock ToughArmor MB994SP-4SB-1](https://www.icydock.com/) | Full-Metal 4-Bay Cage | **0.8W** | 1.5W | 4x SATA/SAS | $119 |
| [Sipeed NanoKVM (Cube Full)](https://wiki.sipeed.com/) | SG2002 RISC-V SoC | **1.0W** | 2.0W | 1x100MbE | $49 |
| [Solidigm D3-S4520 1.92TB SATA SSD](https://www.solidigm.com/) | Enterprise SATA PLP SSD | **1.1W** | 3.2W | SATA 6Gbps | $199 |
| [Sipeed NanoKVM-PCIe](https://wiki.sipeed.com/) | SG2002 RISC-V SoC | **1.2W** | 2.2W | 1x100MbE / Wi-Fi / PoE | $59 |
| [Kingston DC600M 1.92TB SATA SSD](https://www.kingston.com/) | Mixed-Use Enterprise PLP | **1.3W** | 3.6W | SATA 6Gbps | $179 |
| [Libre Computer AML-S905X-CC (Le Potato)](https://libre.computer/) | Amlogic S905X (4C ARM) | **1.6W** | 4.5W | 1x100MbE | $35 |
| [JetKVM](https://jetkvm.com/) | RV1106 RISC-V / ARM SoC | **1.8W** | 3.5W | 1x100MbE | $69 |
| [ODROID-M1S](https://www.hardkernel.com/) | Rockchip RK3566 (4C ARM) | **1.9W** | 5.5W | 1x1GbE | $49 |
| [ODROID-N2+](https://www.hardkernel.com/) | Amlogic S922X (6C ARM) | **2.2W** | 6.2W | 1x1GbE | $79 |
| [GL.iNet Comet (GL-RM1)](https://www.gl-inet.com/) | Quad-Core ARM SoC | **2.2W** | 4.5W | 1x1GbE | $89 |

## Quick Usage (Python)
```python
import json
items = json.load(open("data/homelab-hardware-power-2026.json"))["items"]
low = [h for h in items if isinstance(h.get("idleWatts"), (int, float)) and h["idleWatts"] <= 10]
print(f"Systems idling at <=10W: {len(low)}")
```

## Related Commercial SaaS & App Research Datasets (WindSeed)

- **500 Verified Paid Micro-SaaS & Extensions CSV + JSON:** [Preview 25 rows free on WindSeed](https://windseed.app/niche-database?from=gh-homelab-power-dataset) — **`$9` one-time** (`WELCOME25` auto-applied, `$12` reg.)
- **300 Verified Paid Chrome Extensions & US iOS Apps CSV + JSON:** [Preview 25 rows free on WindSeed](https://windseed.app/app-niches-database?from=gh-homelab-power-dataset) — **`$9` one-time** (`WELCOME25` auto-applied, `$12` reg.)
- **WindSeed All-Access Pro (128+ Local Tools + Both 2026 Datasets):** [View Plans](https://windseed.app/pricing?from=wattrack) — `$19/mo` or `$74.25` first year with `WELCOME25`

## License

MIT License.
