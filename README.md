# first-uninteresting-card

First-uninteresting-card is a NFC round "card" made for day 3 of Hack Club Advent.
I decided to make it round, because I hate ergonomy and conventional shapes /j. I did that to pretend to be cool /gen.

I made the back of the PCB look like a cookie, because that what was suggested to me by Kate on Slack.
Jollycar suggested to add her pfp, so I did, lol.

After proper [flashing](#flashing) it can be used as any ordinary NFC tag, including: opening a link, connecting to a Wi-Fi network or showing text

The NT3H2111 has 888 bytes of user memory, so a single compact record fits easily.

## Images

### Front

![3D render of the front of the card](assets/front.png)

### Back (the cookie)

![3D render of the back of the card, styled like a cookie](assets/back.png)

### PCB layout

![PCB layout in KiCad](assets/pcb.png)

### Schematic

![Schematic of the NFC card](assets/schematic.png)

## BOM

| Designator | Part                          | Value          | Footprint                  | LCSC                                             |
| ---------- | ----------------------------- | -------------- | -------------------------- | ------------------------------------------------ |
| U2         | NXP NTAG I2C plus 1K NFC chip | NT3H2111W0FHKH | XQFN-8 1.6x1.6mm           | [C710403](https://jlcpcb.com/partdetail/C710403) |
| C1         | Capacitor                     | 220nF          | 0603                       | [C21120](https://jlcpcb.com/partdetail/C21120)   |
| R1, R2     | Resistor                      | 47Ω            | 0603                       | [C23182](https://jlcpcb.com/partdetail/C23182)   |
| D1, D2     | LED                           | –              | 0805                       | [C2296](https://jlcpcb.com/partdetail/C2296)     |
| AE1        | NFC antenna                   | 25x48mm        | etched into the PCB copper | –                                                |

## Ordering

The fabrication files exported with the JLCPCB Fabrication Toolkit are in [`production/`](production/).

Quoted at JLCPCB on 2026-12-20 for 5 PCBs with 2 of them assembled (Economic PCBA, top side):

| Item                                                 | Price  |
| ---------------------------------------------------- | ------ |
| PCB                                                  | $2.00  |
| PCBA (setup, stencil, components, extended fee, SMT) | $14.12 |
| Total (without shipping)                             | $16.12 |

## Flashing

New chips must be set up once before some phones (especially iPhones) can read or write them.
Using an app that can send custom NFC commands (e.g. NFC Tools on iOS or Android), send this Advanced NFC command:

```
A2:03:E1:10:6D:00,A2:04:03:04:D8:00,A2:05:00:00:FE:00
```

After that, you can write your link (or anything else) to it like any other NFC tag. More details: [Hugoyhu/NTAG-I2C-Eval-Board](https://github.com/Hugoyhu/NTAG-I2C-Eval-Board)
