# Nokia 7110

## Technical information

| Generation | Product code | Bands | Year |
| ------ | ------ | ------ | ------ |
| DCT-3 | NSE-5 | GSM 900/1800 | 1999 |

The service manual describes the board as DCT3.5.

## Documentation

Nokia service manual for the NSE-5 series (issue 1, 07/99), split into chapters. The L1/L2 and L3/L4 levels are our own mapping.

| File | Contents | Level |
| ------ | ------ | ------ |
| [front.pdf](service-manual/front.pdf) | Cover, contents, warnings | - |
| [ch1gen.pdf](service-manual/ch1gen.pdf) | Chapter 1: general information, product and module codes | L1/L2 |
| [ch2sys.pdf](service-manual/ch2sys.pdf) | Chapter 2: system module | L3/L4 |
| [ch2a3.pdf](service-manual/ch2a3.pdf) | Schematics and layouts, version 15 | L3/L4 |
| [a3.pdf](service-manual/a3.pdf) | Schematics and layouts, version 13 | L3/L4 |
| [mech.pdf](service-manual/mech.pdf) | Mechanical assembly, exploded view | L1/L2 |
| [disassy.pdf](service-manual/disassy.pdf) | Disassembly instructions, issue 1 | L1/L2 |
| [disassembly.pdf](service-manual/disassembly.pdf) | Disassembly instructions, draft 0.4 | L1/L2 |
| [trouble.pdf](service-manual/trouble.pdf) | Troubleshooting | L3/L4 |
| [servsoft.pdf](service-manual/servsoft.pdf) | Service software instructions | L1/L2 |
| [servtool.pdf](service-manual/servtool.pdf) | Service tools | L1/L2 |
| [nsaccs.pdf](service-manual/nsaccs.pdf) | Non-serviceable accessories | L1/L2 |
| [hfu2.pdf](service-manual/hfu2.pdf) | Handsfree unit HFU-2 | L1/L2 and L3/L4 |
| [carkit.pdf](service-manual/carkit.pdf) | CARK-64/91 installation guides | - |

## Firmware

Version strings are read from the files. Dates are as written there.

| File | Contents |
| ------ | ------ |
| [FuBu7110 v5.01 (PPM D).fls](firmware/FuBu7110%20v5.01%20%28PPM%20D%29.fls) | Full flash image, 4 MB: MCU V 05.01, dated 08-12-00, NSE-5, with language pack D |
| [7110 v5.01 Converted MCU+PPM D.fls](firmware/7110%20v5.01%20Converted%20MCU%2BPPM%20D.fls) | The first 3.5 MB of the image above: MCU and language pack, without the final area |
| [Nokia 7110 v5.01 (MCU + all PPM).zip](firmware/Nokia%207110%20v5.01%20%28MCU%20%2B%20all%20PPM%29.zip) | MCU (NSE5NX05.010) and twelve PPM language packs (A to K and O), V 05.01, dated 08-12-00 |
| [My 7110 original FuBu.zip](firmware/My%207110%20original%20FuBu.zip) | Full flash image, 4 MB: V 05.00, dated 09-11-00, NSE-5 |

## Variants

Confidence reflects the research sources: Nokia document, confirmed, single-source or unverified.

| Name | Code | Type | Confidence | In collection |
| ------ | ------ | ------ | ------ | ------ |
| Nokia 7110 (GSM 900/1800) | NSE-5 | Hardware | Nokia document | yes |
| 7110e (Orange) | NSE-5 | Hardware | single-source | not checked |

The collection holds one 7110; its label has not been read.

### Official product codes

From [ch1gen.pdf](service-manual/ch1gen.pdf).

| Name | Product code | System module | UI module | Mechanics | In collection |
| ------ | ------ | ------ | ------ | ------ | ------ |
| Transceiver NSE-5 | 0501580 | UG8 0201180 | 9480401 | MNSE5 0261665 | not checked |

### Related models

Separate models, not missing variants.

| Model | Code | Note | Confidence |
| ------ | ------ | ------ | ------ |
| 7160 | NSW-5 | TDMA/AMPS | single-source |
| 7190 | NSB-5 | North American GSM 1900 | single-source |
| Gradiente G-WAP (TD-900) and Gradiente iphone | - | Licensed 7160 builds, Brazil | single-source |

## Missing

- Firmware other than 5.00 and 5.01
- Official Nokia colour names
- Nokia service bulletins
- User guide
- Label reading of the collection phone, to identify its variant

## References

- [GSMArena page](https://www.gsmarena.com/nokia_7110-15.php)
- [Wikipedia page](https://en.wikipedia.org/wiki/Nokia_7110)
- [Legacy Portable Computing Wiki](https://lpcwiki.miraheze.org/wiki/Nokia_7110)

See [SOURCES.md](SOURCES.md) for the origin and checksum of every file.
