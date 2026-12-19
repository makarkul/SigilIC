# SIM chip: price point and requirements baseline

Draft 1, 19 Dec 2026. Planning document; figures marked **(est.)** are my estimates, not sourced data.
Exchange rate assumed: ₹90 = US$1.

## 1. Conclusion

- **Target selling price: ₹6 per die (about $0.07)**, delivered as tested, thinned, sawn wafer, for a mainstream 5G-ready SIM chip.
- **Ceiling: about ₹9 ($0.10)**, reachable only if a trusted-source or indigenous-design preference lets card makers pay a premium.
- **Floor: about ₹4 to ₹5 ($0.05)**, which is where I estimate the Chinese incumbents sell today.
- At that price the die has to be **about 0.8 to 1.0 mm²** on an embedded-flash node. This is the single number that drives the engineering.
- The Indian SIM chip revenue pool is small: **about ₹210 to ₹270 crore a year ($25M to $30M)** for the whole market (est.). A SIM-only, India-only business case is thin, so the plan needs a second leg (section 5).

## 2. What a SIM card costs in India today

Private operators (Jio, Airtel, Vi) do not publish procurement prices. The only public figures are BSNL tenders.

| Data point | Value | Per card | Source |
|---|---|---|---|
| BSNL Rajasthan, 4 lakh 128K 5G NSA-ready USIM, 2026 | ₹94,16,400 tender value | ₹23.5 | tender notice |
| BSNL Uttarakhand, 50,000 5G NSA USIM, 2026 | ₹7,48,850 tender value | ₹15.0 | tender notice |
| BSNL national, 2 crore 128K 5G NSA-ready USIM, 2026 | undisclosed | n/a | tender notice |
| Global high-volume nano SIM | $0.15 to $0.20 | ₹13.5 to ₹18 | market report (low confidence) |

The per-card figures are tender value divided by quantity. Tender values are the buyer's estimate, probably include 18% GST, and are for small circle-level lots, so they overstate what a large buyer pays.

**Working assumption:** a private operator buying 100 million or more cards a year pays **₹10 to ₹14 per card before GST** (est.).

## 3. From card price to chip price

Cost stack for a ₹12 card (est.):

| Element | ₹ per card | Share |
|---|---|---|
| Chip (die on wafer) | 4.5 to 6.0 | 38% to 50% |
| Module: tape, bonding, encapsulation | 1.5 to 2.0 | about 15% |
| Card body, printing, embedding, punching | 1.5 to 2.0 | about 15% |
| OS licence, key generation, personalisation | 1.0 to 1.5 | about 10% |
| Logistics, card maker overhead and margin | 1.5 to 2.5 | about 15% |

The chip is the largest single item, and the card maker has little room to absorb a more expensive one. A chip above ₹9 pushes the card above what operators pay today.

I could not find a published selling price for SIM chips; the ABI Research data is paywalled. Indirect evidence that the price is low:

- Samsung left the SIM chip market in 2020.
- Tongxin (Unigroup Guoxin) ships over a billion SIM chips a year, and its smart-card chip gross margin averaged about 26% over 2017 to 2021.
- Blank programmable SIM cards list at $0.10 each on Chinese trade sites, card included.

## 4. Market size

| Quantity | Value | Basis |
|---|---|---|
| Wireless subscribers, India | about 1.19 to 1.24 billion | TRAI, late 2025 |
| Monthly churn | 1.8% (Jio) to 2.9% (probably Airtel) | operator results, late 2025 |
| Port requests | about 16 million a month | TRAI, Dec 2025 |
| Physical SIMs consumed, India | **350 to 450 million a year (est.)** | churn × base, plus replacements and 5G swaps |
| Physical SIMs, world | 3.5 billion in 2025 | Trusted Connectivity Alliance |
| eSIM shipments, world | 605 million in 2025, up 18% | Trusted Connectivity Alliance |

Revenue at ₹6 per die:

| Share of India | Units a year | Revenue a year | Gross profit at 30% |
|---|---|---|---|
| 100% | 400 million | ₹240 crore | ₹72 crore |
| 25% | 100 million | ₹60 crore | ₹18 crore |
| 10% | 40 million | ₹24 crore | ₹7 crore |

Development cost for a certified secure microcontroller, including masks, security IP, OS port and Common Criteria evaluation, is roughly **$8M to $15M (est.)**, or ₹70 to ₹135 crore. At 25% share the payback is four to seven years on SIM alone.

## 5. Why this can still make sense

1. **Trusted-source pressure.** In April 2025 the National Cyber Security Coordinator found Chinese-origin chips in Indian SIM cards and the government considered replacing older SIMs. Section 21 of the Telecommunications Act 2023 requires procurement from trusted sources. I found no final decision or mandate; this needs checking with DoT and NCSC.
2. **Design incentives.** The Design Linked Incentive scheme and the Semicon 2.0 design pillar can fund part of the development cost. Reports say the government is exploring public procurement and trusted-source rules to create demand for India-designed chips.
3. **Adjacent products from the same platform.** eSIM (eUICC), payment cards, e-passport and ID, IoT secure elements. These sell at several times the SIM price. L&T Semiconductor, C-DAC and IIT Gandhinagar announced an indigenous e-passport chip in September 2025, so that segment already has a competitor.
4. **Export.** India is about 10% to 12% of world physical SIM volume.

Physical SIM volume is flat to declining as eSIM grows, so the platform should be designed to stretch to eUICC from the start.

## 6. Cost budget that follows from ₹6

| Item | Budget (est.) |
|---|---|
| Selling price | $0.070 |
| Gross margin target | 30% to 35% |
| Total cost per good die | $0.046 to $0.049 |
| Wafer test, thinning, sawing, bumping | about $0.006 |
| Silicon cost per good die | about $0.040 |

| Wafer option | Wafer cost (est.) | Good dies needed | Die area incl. scribe |
|---|---|---|---|
| 200 mm, 90 nm embedded flash | $1,500 | about 37,500 | about 0.8 mm² |
| 300 mm, 55 or 40 nm embedded flash | $2,800 | about 70,000 | about 0.95 mm² |

Consequences:

- The die is pad-limited at this size. Five pads (VCC, GND, RST, CLK, I/O) is the minimum; every extra pad costs area.
- Non-volatile memory dominates the core area, so memory size is the main cost lever.
- Wafer test time must be a few seconds per die at most, with high multi-site parallelism.

## 7. Requirements baseline

### 7.1 Functional and standards

| Area | Requirement |
|---|---|
| Electrical interface | ISO/IEC 7816-3, T=0; ETSI TS 102 221 voltage classes A, B, C (5 V, 3 V, 1.8 V); clock 1 to 5 MHz; clock-stop mode |
| Network applications | USIM (3GPP TS 31.102), ISIM (TS 31.103), SIM toolkit (TS 31.111) |
| Authentication | Milenage (AES-128) and TUAK (Keccak) |
| 5G | SUCI concealment on card: ECIES Profile A (Curve25519) and Profile B (secp256r1), per TS 33.501; aligned to the TCA Recommended 5G SIM |
| Remote management | OTA per ETSI TS 102 225 and 102 226; SCP80, SCP03 |
| Platform | Java Card 3.0.x Classic and GlobalPlatform 2.3 for the mainstream product |
| Form factors | 2FF, 3FF, 4FF from one module; MFF2 as an option for IoT |

### 7.2 Hardware

| Block | Baseline | Note |
|---|---|---|
| CPU | 32-bit core, about 30 MHz internal | Core choice (RISC-V or licensed secure core) is an open decision |
| Non-volatile memory | 320 to 512 KB embedded flash | "128K" in BSNL tenders is user memory; the Java OS and applets need the rest |
| RAM | 12 to 16 KB | |
| Crypto hardware | AES, 3DES, ECC accelerator (P-256, X25519), SHA-256, Keccak, true random number generator | ECC hardware is needed for SUCI within the timing budget |
| Endurance and retention | 500,000 write cycles, 10 years retention | Typical operator tender wording; to be confirmed |
| Temperature | -25 °C to +85 °C | Industrial option to +105 °C for IoT |
| ESD | 4 kV HBM or better on contact pads | |
| Delivery | 200 or 300 mm wafer, thinned to about 150 µm, inked or mapped, wire-bond or bumped | |

### 7.3 Security

- Common Criteria EAL5+ against protection profile BSI-PP-0084 for the hardware. This is what global card makers expect; EAL4+ may be enough for a first Indian product.
- Active shield, voltage, frequency, temperature, light and glitch sensors.
- Side-channel and fault-injection countermeasures in all crypto blocks.
- Encrypted memory and buses; no debug access after the lifecycle moves out of test.
- Secure key injection flow compatible with the DoT standard operating procedure for SIM personalisation in India.

### 7.4 Regulatory, India

- Trusted-source approval through the NSCS trusted telecom portal for the chip and its vendor.
- TEC mandatory testing and any applicable security assurance requirement for UICC. I have not confirmed which specific document applies.
- Personalisation inside India per the DoT procedure. This binds the card maker, but the chip's key-loading flow must support it.

## 8. Open decisions

1. **Product tier for the first chip.** Decided 19 Dec 2026: mainstream Java Card 5G SIM. Budgets are in [02-chip-budgets.md](02-chip-budgets.md).
2. **Thesis.** Compete on trusted-source status at a small premium, or match Chinese prices.
3. **Operating system.** Build, license, or partner with an Indian card maker who has one. The chip is not sellable without a certified OS.
4. **Foundry and memory technology.** This sets wafer cost, die size and whether the "made in India" claim extends beyond design.

## 9. What to verify next

- Actual chip prices, from quotes by two or three Indian card makers.
- Private operator card prices and annual volumes.
- Current status of the SIM trusted-source policy at DoT and NCSC.
- BSNL tender technical specification (the documents did not download for me).
- Embedded-flash wafer pricing from candidate foundries.

## Sources

- [BSNL Rajasthan tender, 4 lakh 5G NSA USIM](https://etenders.gov.in/eprocure/app), tender ID 2026_BSNL_274054_1, ref. RJCO-23/11(16)/1/2026-TX AND MM
- [BSNL limited tender, 50,000 5G USIM](https://etenders.gov.in/eprocure/app), tender ID 2026_BSNL_272825_1
- [BSNL tender, 2 crore 5G NSA USIM](https://etenders.gov.in/eprocure/app), tender ID 2026_BSNL_274843_1, ref. MM/NWP-GSM/5G-SIM/T-876/2026. The three BSNL links open the Central Public Procurement Portal; search there by tender ID. The aggregator pages first cited (publicservicesmap.in) have gone offline.
- [Outlook Business on SIM replacement and Chinese chips](https://www.outlookbusiness.com/economy-and-policy/govt-plans-older-sim-replacement-to-tackle-chinese-chip-risks-mulls-techno-legal-issues)
- [Business Standard, 2013 DoT proposal on indigenous SIM chips](https://www.business-standard.com/article/companies/sim-cards-to-be-manufactured-with-indegenous-chips-113012700035_1.html)
- [DoT SOP for personalisation of SIM cards](https://dotws.cdot.in/sites/default/files/SOP%20for%20Personalisation%20of%20SIM%20cards.pdf?download=1)
- [ABI Research, smart card shipments](https://www.abiresearch.com/press/smart-card-shipments-to-reach-8.46-billion-by-2030-as-esim-transition-reshapes-sim-and-new-issuance-strategies-redefine-the-payment-card-markets)
- [TCA 2025 shipment figures, IoT Business News](https://iotbusinessnews.com/?p=54408)
- [TRAI subscription data, November 2025](https://trai.gov.in/sites/default/files/2025-12/English%20Press%20Release%20of%20Telecom%20Subscription%20Data-November-25_English-31.12.2025_1815-sd_0.pdf) ([saved copy](sources/trai-telecom-subscription-data-2025-11.pdf))
- [TelecomTalk, TRAI December 2025 data](https://telecomtalk.info/airtel-crosses-463million-wireless-subscribers-jio-trai/1004280/)
- [Unigroup Guoxin research report, Soochow Securities](https://pdf.dfcfw.com/pdf/H3_AP202206131571847089_1.pdf)
- [Dataintelo SIM card market report](https://dataintelo.com/report/sim-card-market)
- [Made-in-China USIM card listings](https://www.made-in-china.com/price/usim-card-price.html)
- [DD India, Semicon 2.0 design pillar](https://ddindia.co.in/2026/12/ashwini-vaishnaw-launches-design-pillar-under-semicon-2-0-to-boost-indigenous-chip-development/)
- [Angel One, indigenous e-passport chip](https://www.angelone.in/news/economy/chip-for-e-passport-project-l-and-t-c-dac-iit-gandhinagar-to-build-secure-ic-for-digital-india)
