# Embedded flash IP and foundry access at 55 nm

Draft 1, 19 Dec 2026. Follows [02-chip-budgets.md](02-chip-budgets.md).
Most public announcements here date from 2014 to 2023. Current availability, pricing and minimum volumes have to come from the vendors.

## 1. Conclusion

- **Two companies license embedded flash at 55 nm outside China:** SST (a Microchip subsidiary) with SuperFlash, and Infineon with SONOS.
- **They license the foundry, not you.** A chip designer gets the flash as a macro from the foundry or a turnkey house; you do not negotiate a process licence yourself.
- **Faraday on UMC is the only turnkey route I could confirm** with embedded flash at 55 nm and 40 nm.
- **Tata's Dholera fab is not a near-term option.** Reports from July 2026 say it starts mostly on 90 nm with commercial production in mid-2028, and I found nothing about embedded flash there.

## 2. Who provides the flash IP

| Provider | Technology | Confirmed foundries and nodes | Notes |
|---|---|---|---|
| SST (Microchip) | SuperFlash, split-gate floating gate | UMC 55 nm (qualified 2015) and 40 nm (2017); GlobalFoundries 55 nm LPx (2015), 40 nm, 28 nm | 100,000 cycles and 10 years at 85 °C reported at UMC 55 nm. UMC's 40 nm macro is 20% to 30% smaller than 55 nm. |
| Infineon (formerly Cypress) | SONOS, charge trap | UMC 65 nm, 55 nm (licensed 2014), 40 nm | Adds 3 to 4 mask layers against 11 to 12 for rival flash, so wafers should be cheaper. Infineon also licenses ready-made macros. |
| eMemory and PUFsecurity | PUFef, a security wrapper around flash | UMC 55 nm embedded flash, silicon-proven 2022 | Not a flash cell. Adds a chip-unique key and protects flash contents. |
| TSMC | In-house embedded flash | Not confirmed at 55 nm in this search | Needs a separate check. |
| Hua Hong Grace | In-house, 55 nm in volume | China | Excluded by the trusted-source thesis. This is likely what today's low-cost SIM chips use. |

The 100,000-cycle figure is below the 500,000 cycles I assumed operators ask for. That requirement is normally met with wear levelling in the OS, but it needs confirming against a real tender specification.

## 3. Turnkey houses and access routes

| Route | What is confirmed | What is not |
|---|---|---|
| **Faraday** (UMC affiliate) | 55 nm embedded-flash ASIC solution with libraries and memory IP (2016). 40 nm ULP SONOS turnkey service covering flash subsystem, wafers, packaging and test (2023), with built-in flash self-test to cut test time. | Whether they take a secure-element design from a first-time customer; minimum volume; price. |
| **Europractice** (shuttle runs) | 2027 schedule lists GlobalFoundries 55 nm runs in March, June, September and December, and a TSMC 55 nm run in May. Older price lists include GlobalFoundries 55 nm LPx-NVM. | Whether the 2027 runs include the flash option; whether an Indian company is eligible. |
| **Presto Engineering** | Secure wafer test, key provisioning and supply-chain management on Common Criteria audited sites; smart-card production experience. | It is a back-end partner. It does not by itself provide foundry or flash access. |
| **GUC, Alchip** (TSMC) | Nothing found on embedded flash for either. | Whole route unconfirmed. |
| **MosChip** (India) | TSMC design-centre partner; delivered a turnkey 28 nm chip for ISRO in January 2026. | No evidence of embedded-flash or UMC work. |
| **Tessolve, Cyient Semiconductors** (India) | Both offer turnkey ASIC services; Cyient focuses on power devices. | No evidence of embedded-flash work. |

## 4. Effect on the plan

- **UMC through Faraday becomes the working baseline.** It offers both flash types, so SuperFlash and SONOS can be quoted against each other.
- **SONOS deserves a serious look.** Fewer mask layers lower the wafer price, which could offset the intermediary's margin. Its endurance, retention and security-evaluation history for smart cards need checking.
- **40 nm ULP is worth quoting alongside 55 nm.** Faraday's most recent turnkey offer is at 40 nm, and the smaller macro helps the area budget, which has no slack at 55 nm.
- **Security site audit is an open risk.** I did not confirm which UMC fabs hold a Common Criteria site certificate. Without one, EAL5+ is not achievable on that line.
- **An Indian partner can front the engagement** but would probably still buy through Faraday or a similar channel for flash.

## 5. Questions for Faraday and UMC

1. Do you accept a secure microcontroller design from a new customer, and at what minimum annual wafer volume?
2. Which embedded flash options are available at 55 nm and 40 nm, and what are the macro sizes for 384 KB and 512 KB?
3. What is the wafer price at 1,000, 5,000 and 10,000 wafers a year, including flash royalties?
4. Which fab would run the product, and does it hold a Common Criteria site certificate?
5. What endurance and retention are guaranteed, at what temperature?
6. Is there a shuttle run with the flash option, and what does a slot cost?
7. Can wafers be delivered thinned and sawn to a card maker or a secure test house?

## Sources

- [SST and UMC, 55 nm SuperFlash qualified and 40 nm licence](https://www.sst.com/press-releases/sst-qualified-55nm-embeddedsuperflash-memory-platform-and-40nm-license)
- [SST and GlobalFoundries, 55 nm embedded flash](https://ir.microchip.com/news-events/press-releases/detail/625/silicon-storage-technology-and-globalfoundries-announce-qualification-of-automotive-grade-55nm-embedded-flash-memory-technology)
- [GlobalFoundries and Microchip, 28 nm SuperFlash](https://www.microchip.com/en-us/about/news-releases/corporate/globalfoundries-microchip-announce-microchips-28nm-superflash)
- [UMC 40 nm SST embedded flash](https://design-reuse.com/news/43300/umc-40nm-sst-embedded-flash-process.html)
- [UMC licenses Cypress 55 nm SONOS](https://www.umc.com/en/News/press_release/Content/technology_related/20140714)
- [Infineon embedded flash IP](https://infineon.com/cms/en/product/memories/embedded-flash-ip-solutions)
- [Faraday 55 nm eFlash ASIC solution](https://www.design-reuse.com/news/41101/faraday-55nm-eflash-based-asic.html)
- [Faraday SONOS eFlash platform on UMC 40uLP](https://businesswire.com/news/home/20221213005014/en/Faraday-Unveils-SONOS-eFlash-Platform-with-Infineon-on-UMC-40uLP)
- [Faraday, SONOS qualified on UMC 40ULP](https://design-reuse.com/news/54618/faraday-infineon-sonos-eflash-umc-40ulp.html)
- [eMemory, PUFsecurity and UMC secure embedded flash](https://www.umc.com/en/News/press_release/Content/technology_related/20201210)
- [Europractice 2027 schedule](https://europractice-ic.com/schedules-prices-2027/)
- [MST, 55 nm shuttle options](https://mst-sg.com/news/55nm-mpw-shuttle-options/)
- [Presto Engineering secure manufacture and test](https://www.eenewseurope.com/en/addressing-iot-chip-security-with-secure-manufacture-and-test/)
- [ANSSI site security target, Presto](https://cyber.gouv.fr/sites/default/files/document_type/ANSSI-cible-SITE-2023_09en.pdf)
- [TrendForce, Tata fab to launch at 90 nm](https://www.trendforce.com/news/2026/07/20/news-tatas-india-fab-reportedly-to-launch-at-90nm-instead-of-28nm-commercial-production-delayed-to-mid-2028/)
- [Tata Electronics foundry](https://tataelectronics.com/semiconductor-foundry)
- [MosChip 28 nm SoC for ISRO](https://www.eetimes.com/moschip-completes-28-nm-soc-for-indias-space-center/)
- [Cyient Semiconductors](https://www.eetimes.com/cyient-spin-off-eyes-global-asic-market/)
