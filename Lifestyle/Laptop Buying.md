---
tags:
  - lifestyle
  - laptop-buying
created: Tue, 03-Nov-2026, 12:52 am
modified: Tue, 03-Nov-2026, 12:52 am
---
# Laptop Buying

> [!note]
> Laptop buying checklist with candidate models.

---

## macOS Laptop (Primary Work & Travel)

- [ ] Apple Silicon M4 or newer (prefer M4 Pro if budget allows)
- [ ] 32 GB RAM (16 GB minimum)
- [ ] 1 TB SSD (256 GB minimum — cloud-first; dev tooling still eats disk)
- [ ] 15-inch display max (13–14 inch if portability is the top priority)
- [ ] 120 Hz ProMotion display (if buying a MacBook Pro)
- [ ] Battery life of 12+ hours for real-world work
- [ ] Weight ≤ 1.7 kg
- [ ] USB-C/Thunderbolt + MagSafe charging
- [ ] Release year: 2024–2026

### Second-Hand / Older-Silicon Policy

- Verdict on M1 in 2026: still usable (Apple Silicon support likely into \~2030–31, M1 is minimum spec for Apple Intelligence), but violates the M4+ / 24GB+ rules above. Acceptable only as a short-term bridge at a steep discount.
- **Never buy:** any Mac with 8 GB RAM. Unified memory is soldered — no upgrade path later.
- Workload reality (Docker + n8n + DBs + LLM tooling): 16 GB is the practical floor, 24 GB+ preferred.
- Best used targets: **M1 Pro 14" (2021) 16GB+/512GB+** (XDR 120Hz ✅, MagSafe/HDMI/SD ✅) or **M2/M3 Air 16GB** — usually similar price to an M1 Pro 14.
- Price sanity: skip any used unit discounted less than \~40% off the comparable new price (shorter remaining life doesn't justify small savings).

#### Pre-Purchase Checklist (Local Sellers)

**Before meetup:** get serial → [checkcoverage.apple.com](http://checkcoverage.apple.com) (model + date must match listing) · inspect-first/COD, never deposit to reserve.
**At the table, in order (\~20 min):**
1. Serial triple-match: box ↔ About This Mac ↔ coverage checker — any mismatch = walk
2. About This Mac: chip/RAM/SSD match listing (Apple Silicon parts soldered — only fraud is wrong unit)
3. Battery: System Information → Power → cycle count \< \~300, condition Normal
4. Apple Diagnostics: shutdown → hold power → ⌘D — no `PFM`/`PPM` codes
5. Seller signs out iCloud → Find My Off → Erase All Content & Settings → first Setup Assistant screens show **no "Remote Management"**
6. Body sweep: pentalobe screws unstripped · screen (dead pixels, backlight blotches, delamination) · every key types · trackpad full-surface · charge on EACH USB-C port · speakers full-volume · camera/mic · WiFi/BT
7. Official receipt with serial written — that paper IS the store warranty
**Walk away if:** Remote Management prompt · Find My stuck on · serial mismatch · stripped screws + "never opened" · refuses on-site erase · price \>25% below market

| Model | Launched | Price (₱) | Display | Screen | CPU | GPU | RAM | SSD | Battery | Upgradable |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MacBook Pro 14" M5 Pro | 2026 | 179,990 | 14.2" | 3024x1964 Liquid Retina XDR 120Hz | Apple M5 Pro (Q1 2026) | M5 Pro GPU 16-core | 24GB unified | 1TB | 72.4Wh | None |
| MacBook Pro 14" M3 Pro | 2023 | 123,000 | 14.2" | 3024x1964 Liquid Retina XDR 120Hz | Apple M3 Pro (Q4 2023) | M3 Pro GPU 14-core | 16GB unified | 512GB | 72.4Wh | None |
| MacBook Air 13" M5 | 2026 | 122,490 | 13.6" | 2560x1664 Liquid Retina 60Hz | Apple M5 (Q4 2025) | M5 GPU 10-core | 24GB unified | 1TB | 53.8Wh | None |
| MacBook Air 13" M5 | 2026 | 118,000 | 13.6" | 2560x1664 Liquid Retina 60Hz | Apple M5 (Q4 2025) | M5 GPU 8-core | 16GB unified | 1TB | 53.8Wh | None |
| MacBook Pro 14" M5 | 2026 | 99,990 | 14.2" | 3024x1964 Liquid Retina XDR 120Hz | Apple M5 (Q4 2025) | M5 GPU 10-core | 16GB unified | 512GB | 72.4Wh | None |
| MacBook Air 13" M5 | 2026 | 89,990 | 13.6" | 2560x1664 Liquid Retina 60Hz | Apple M5 (Q4 2025) | M5 GPU 8-core | 16GB unified | 512GB | 53.8Wh | None |

## Windows/Linux Laptop (Development & Corporate)

- [ ] AMD Ryzen AI 5/7/9 or Intel Core Ultra 5/7/9 (Q2 2025+ gen, NPU ≥ 16 TOPS)
- [ ] 32 GB RAM preferred (16 GB ok if upgradeable)
- [ ] 512 GB NVMe SSD minimum (upgradeable preferred)
- [ ] Integrated graphics are fine; RTX 4060/5060 only if you want dedicated GPU power
- [ ] 14-inch 16:10 display
- [ ] 100% sRGB, 400+ nits brightness
- [ ] Battery ≥ 50Wh
- [ ] Weight ≤ 1.8 kg
- [ ] Released 2025–2026

## Things to Prioritize (Highest → Lowest)

1. ✅ RAM
2. ✅ CPU
3. ✅ SSD capacity
4. ✅ Battery life
5. ✅ Weight and portability
6. ✅ Display quality
7. ✅ Ports
8. ✅ GPU (only if you discover you need it)

## Productivity / Ultrabooks

| Model | Launched | Price (₱) | Display | Screen | CPU | GPU | RAM | SSD | Battery | Upgradable |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Lenovo ThinkPad E14 Gen 8](https://shopee.ph/Lenovo-ThinkPad-E14-Gen-8-2026-Ultra-5-Ultra-7-ARC-GPU-14%E2%80%B3-32GB-RAM-1TB-SSD-ZZM-Trading-i.22739277.22481252115) | 2026 | 126,500 | 14" | 2880x1800 IPS 120Hz | Ultra 7 356H (Q1 2026) | Arc | 32GB DDR5 5600 | 1TB PCIe 4.0 | 64Wh | RAM+SSD |
| [ASUS ExpertBook P5](https://shopee.ph/ASUS-Expertbook-P5-2026-Ryzen-AI-7-445-32GB-1TB-14-16-WQXGA-2.5K-144Hz-Laptop-ZZM-Trading-i.22739277.46063837572) | 2026 | 106,275 | 14" | 2560x1600 IPS 144Hz | Ryzen AI 7 445 (Q1 2026) | Radeon 840M | 32GB DDR5 6400 | 1TB PCIe 4.0 | 70Wh | RAM+SSD |
| [Lenovo ThinkPad E14 Gen 8](https://shopee.ph/Lenovo-ThinkPad-E14-Gen-8-2026-Ultra-5-Ultra-7-ARC-GPU-14%E2%80%B3-32GB-RAM-1TB-SSD-ZZM-Trading-i.22739277.22481252115) | 2026 | 101,200 | 14" | 2880x1800 IPS 120Hz | Ultra 5 336H (Q1 2026) | Arc | 32GB DDR5 5600 | 1TB PCIe 4.0 | 64Wh | RAM+SSD |
| [ASUS ExpertBook P5](https://shopee.ph/ASUS-Expertbook-P5-2026-Ryzen-AI-7-445-32GB-1TB-14-16-WQXGA-2.5K-144Hz-Laptop-ZZM-Trading-i.22739277.46063837572) | 2026 | 99,190 | 14" | 2560x1600 IPS 144Hz | Ryzen AI 5 430 (Q1 2026) | Arc | 32GB DDR5 6400 | 1TB PCIe 4.0 | 70Wh | RAM+SSD |
| [Lenovo Xiaoxin Pro 14 AI](https://shopee.ph/Lenovo-Xiaoxin-Pro-14-AI-Ultra-5-Integrated-GPU-14-2.8K-120Hz-OLED-32GB-RAM-1TB-SSD-ZZM-Trading-i.22739277.29810077460) | 2026 | 94,050 | 14" | 2800x1800 OLED 120Hz | Ultra 7 356H (Q1 2026) | Intel | 32GB DDR5 5600 | 1TB PCIe 4.0 | 60Wh | RAM+SSD |
| [Lenovo ThinkBook 14](https://shopee.ph/Lenovo-ThinkBook-14-2026-Intel-Core-U5-U7-32GB-1TB-14-2.8K-120Hz-100-sRGB-WiFi7-ZZM-Trading-i.22739277.5559855201) | 2026 | 89,100 | 14" | 2880x1800 IPS 120Hz | Ultra 7 356H (Q1 2026) | Intel | 32GB DDR5 5600 | 1TB PCIe 4.0 | 64Wh | RAM+SSD |
| [Lenovo ThinkBook 14](https://shopee.ph/Lenovo-ThinkBook-14-2026-Intel-Core-U5-U7-32GB-1TB-14-2.8K-120Hz-100-sRGB-WiFi7-ZZM-Trading-i.22739277.5559855201) | 2026 | 79,200 | 14" | 2880x1800 IPS 120Hz | Ultra 5 336H (Q1 2026) | Intel | 32GB DDR5 5600 | 1TB PCIe 4.0 | 64Wh | SSD only |
| [Lenovo ThinkBook 14 (A)](https://shopee.ph/Lenovo-ThinkBook-14-2026-AMD-Ryzen-7-H260-2.8K-120Hz-IPS-500nits-16GB-24GB-1TB-ZZM-Trading-i.22739277.43928784048) | 2026 | 74,800 | 14" | 2880x1800 IPS 120Hz 500nits 100% sRGB | Ryzen 7 H260 (Q3 2025) | Radeon 780M | 16GB DDR5 5600 | 1TB PCIe 4.0 | 64Wh | RAM+SSD |
| [Lenovo ThinkPad E14 Gen 8 (AMD)](https://www.lenovo.com/ph/en/p/laptops/thinkpad/thinkpade/thinkpad-e14-gen-8-14-inch-amd/21y2cto1wwph1) | 2025 | 70,295 | 14" | 2880x1800 IPS 500nits 120Hz 100% sRGB | Ryzen AI 7 350 (Q1 2025) | Radeon 860M | 32GB DDR5 5600 | 1TB PCIe 4.0 | 57Wh | RAM+SSD |
| [ASUS Vivobook Pro 14](https://shopee.ph/ASUS-Vivobook-Pro-14-2026-Ryzen-AI-9-H-465-Radeon-880M-14-2.8K-OLED-120Hz-32GB-1TB-Win11-ZZM-Tradin-i.22739277.11207658753) | 2026 | 90,200 | 14" | 2880x1800 OLED 120Hz 1100nits | Ryzen AI 9 H 465 (Q1 2026) | Radeon 880M | 32GB DDR5 7500 | 1TB PCIe 4.0 | 80Wh | SSD only |
| [Lenovo ThinkBook 14+](https://shopee.ph/Lenovo-ThinkBook-14-2026-R-AI-7-H-450-32GB-RAM-1TB-SSD-14.5-3K-120Hz-100-DCI-P3-WiFi7-ZZM-Trading-i.22739277.9152466233) | 2026 | 86,350 | 14.5" | 3072x1920 120Hz | Ryzen AI 7 450 (Q1 2026) | Radeon 860M | 32GB LPDDR5X 8533 | 1TB PCIe 4.0 | 99.9Wh | SSD only |
| [ASUS ExpertBook P5 (P5405CSA)](https://www.asus.com/ph/laptops/for-work/expertbook/expertbook-p5-p5405/techspec/) | 2025 | 82,995+ | 14" | 2560x1600 IPS 144Hz 400nits 100% sRGB | Ultra 7 258V (Q2 2025) | Intel Arc | 32GB LPDDR5X 8533 | 1TB PCIe 4.0 | 63Wh | SSD only |
| [ASUS Vivobook S14](https://shopee.ph/ASUS-Vivobook-S14-2024-26-Ultra5-228V-Ultra7-258V-356H-Arc-14-OLED-3K-120Hz-32GB-1TB-WiFi7-6-i.22739277.3843756301) | 2026 | 81,950 | 14" | 2880x1800 OLED 120Hz 1100nits | Ultra 7 356H (Q1 2026) | Arc | 32GB LPDDR5X 8533 | 1TB PCIe 4.0 | 80Wh | SSD only |
