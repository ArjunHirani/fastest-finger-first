# Fastest Finger First — 10-Second Lock System

A 3-player electronic buzzer system built entirely from analog timer ICs and digital logic gates — no microcontroller, no code. The first player to press their button locks out the other two instantly, lights their own LED for exactly 10 seconds, and stays locked until the host resets the round. Built for the Integrated Electronics (2EC106CC25) course at Nirma University's Institute of Technology.

![ICs](https://img.shields.io/badge/ICs-NE555%20%2B%20CD4001-orange)
![Design](https://img.shields.io/badge/design-Analog%20%2F%20Discrete%20Logic-8A2BE2)
![Platform](https://img.shields.io/badge/platform-Breadboard-4B0082)
![License](https://img.shields.io/badge/license-MIT-green)

**Authors:** Arjun Hirani ([@ArjunHirani](https://github.com/ArjunHirani)), Harshil Manasara — B.Tech ECE, Nirma University (2024–2028)

---

## Demo

🎥 **[Watch it running on breadboard](https://drive.google.com/file/d/12JwDktUnh7FJPIeHaZzr4p19ivNi_-NO/view)**

## Overview

The core design problem here isn't detecting a button press — it's making the **lock** independent of the **LED timer**, so the winner stays locked out for the round even after their own 10-second LED indication ends. That separation is done entirely with analog/discrete-logic building blocks:

- **3× NE555 timers** in monostable mode — one per player, each producing a precise ~10-second LED pulse from an RC time constant
- **1× CD4001 (quad NOR gate) wired as an SR latch** — captures *which* player pressed first and holds that state independently of what any 555 is doing
- **9V battery**, entirely breadboard-built, no programming

```
Player Button Press
        │
        ├──► Triggers own NE555 (monostable) ──► LED ON for T ≈ 1.1×R×C seconds
        │
        └──► Sets CD4001 SR Latch ──► Holds RESET (Pin 4) LOW on both other players' 555s
                                            │
                                       (stays latched even after the LED times out)
                                            │
                              Host presses Reset ──► Latch clears ──► All players re-armed
```

## Why this project

Most "buzzer system" write-ups online stop at "555 = timer, done." The interesting engineering decision here is realizing a single 555 per player *isn't enough* — you need a second, separate memory element (the latch) because the LED timing and the lock have different lifetimes. That reasoning, plus the actual RC timing math, is in [`docs/design-notes.md`](docs/design-notes.md).

## Circuit

![Circuit Diagram](docs/images/circuit-diagram.png)

## Working (Summary)

1. **Idle state** — all three 555s armed (Pin 4 held HIGH), CD4001 latch reset (Q LOW), all LEDs off.
2. **First press** — the pressed button does two things at once: triggers that player's 555 (Pin 2 LOW → monostable cycle → LED on) and sets the SR latch (Pin 1 HIGH → Q goes LOW).
3. **During the window** — the latch's LOW output holds the *other two* players' 555 Pin 4 (reset) LOW, so they physically cannot trigger even if pressed. The winner's LED stays on for the full RC-timed interval.
4. **After the timeout** — the 555's internal comparator detects the capacitor has charged to 2/3 VCC, output goes LOW, LED turns off — but the SR latch is untouched, so the lock stays active. No one can win a "dead" round.
5. **Reset** — host's button pulses the latch's R input, Q goes HIGH, all three 555 Pin 4 lines go HIGH again, system re-armed.

Full derivation and design reasoning: [`docs/design-notes.md`](docs/design-notes.md)

## Bill of Materials

| Component | Qty | Value | Est. Cost (₹) | Role |
|---|---|---|---|---|
| NE555 Timer IC | 3 | — | ₹30 | Monostable — 10s LED pulse per player |
| CD4001 (Quad NOR) | 1 | — | — | Wired as SR latch — holds the lock |
| Resistor | 3 | 100 kΩ | ₹3 | Timing resistor, sets the 10s window with the 100µF cap |
| Resistor | 6 | 10 kΩ | ₹3 | Pull-ups on 555 Trigger / latch inputs |
| Resistor | 3 | 220 Ω | ₹2 | LED current limiting |
| Capacitor | 3 | 100 µF | ₹6 | Timing capacitor — sets the 10s window with the 100kΩ resistor |
| LED (Red/Yellow/Green) | 3 | 5mm | ₹6 | One per player |
| Push Button (Player) | 3 | SPST | ₹9 | Triggers 555 + sets latch |
| Push Button (Reset) | 1 | SPST | ₹3 | Clears latch |
| General Purpose Board | 1 | 7×9cm FR4 | ₹37 | For a soldered, permanent build |
| 9V Battery + Clip | 1 | PP3/6F22 | ₹40 | Power supply |
| Jumper Wires | 1 set | M-M 20cm | ₹30 | Breadboard connections |
| **Total** | | | **≈ ₹169** | |

> Note: this table uses the 100kΩ/100µF pairing that the timing math in `design-notes.md` actually derives (T ≈ 11s, rounds to "~10s"). An earlier draft of this table had a mismatched 820kΩ/10µF entry left over from a different design iteration — fixed here for consistency.

## Build

![Breadboard Build](docs/images/breadboard-build.png)

## Applications

- Quiz competitions and classroom rapid-fire Q&A
- Game-show style buzzer setups
- Reaction-time testing for sports/athlete training
- First-to-acknowledge alarm systems in an industrial/operator context

## Limitations & Future Work

- Fixed ~10-second window — not adjustable without swapping R or C
- No visible countdown for the audience (LED is binary on/off, no indication of time remaining)
- No audio feedback

Natural extensions: a 7-segment countdown display (10→0), a piezo buzzer off the 555's output pin for audio feedback, or a potentiometer in place of the fixed timing resistor for an adjustable window.

## Repository Structure

```
fastest-finger-first/
├── docs/
│   ├── design-notes.md       # NE555 monostable math + SR latch reasoning
│   ├── original-report.pdf   # Full academic submission (supplementary)
│   └── images/
│       ├── circuit-diagram.png
│       └── breadboard-build.png
├── LICENSE
└── README.md
```

## References

1. NE555 Precision Timer datasheet — Texas Instruments
2. CD4001 Quad 2-Input NOR Gate datasheet — Texas Instruments
3. Sergio Franco, *Design with Operational Amplifiers and Analog Integrated Circuits* — for the monostable/latch theory background

## License

MIT — see [LICENSE](LICENSE).
