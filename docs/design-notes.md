# Design Notes: NE555 Timing Math & the SR Latch Decision

## The monostable timing derivation

Each player's NE555 runs in **monostable mode**: a trigger (button press pulling Pin 2 low) starts a single timing pulse of fixed duration, after which the output automatically returns low on its own — no second trigger needed.

The pulse width is set entirely by an external resistor and capacitor, using the standard 555 monostable formula:

```
T = 1.1 × R × C
```

This 1.1 factor isn't arbitrary — it comes from the 555's internal comparator threshold. Inside the chip, two comparators reference 1/3 and 2/3 of VCC (set by an internal resistor divider). In monostable mode, the timing capacitor charges through R from 0V toward VCC, and the output stays high until the capacitor voltage crosses the 2/3 VCC threshold. Solving the standard RC charging equation `V(t) = VCC(1 - e^(-t/RC))` for the time at which V(t) = (2/3)VCC gives `t = RC × ln(3) ≈ 1.0986 × RC` — which is where the 1.1 constant comes from.

With **R = 100 kΩ, C = 100 µF**:
```
T = 1.1 × 100,000 × 0.0001 = 11 seconds
```
Close enough to the intended ~10-second window that the report rounds it to "≈10 seconds" — worth knowing that it's actually closer to 11s if asked to be precise, and that the exact value drifts with real-world resistor/capacitor tolerance (a 100µF electrolytic cap commonly has ±20% tolerance, so the real timing window on a given breadboard build could reasonably land anywhere from ~9s to ~13s).

## Why one 555 per player isn't enough on its own

The naive version of this circuit is "one 555 per player, first LED to turn on wins." The problem: that only tells you whose LED is currently lit — it doesn't *prevent* a second player from also triggering their own 555 a moment later, because each 555 only knows about its own trigger pin, not what the other two are doing.

That's why the circuit needs a second, independent piece of state: **which player won**, held separately from **how long the LED stays lit**. Those are two different questions with two different lifetimes — the LED timer needs to expire after ~10 seconds, but the "who won" lock needs to persist indefinitely, until a human (the host) explicitly clears it. Trying to serve both purposes with a single 555 output means the lock would automatically release itself when the LED times out — exactly the failure case the report calls out in its conclusion.

## The SR latch as the fix

The CD4001 (quad 2-input NOR gate) is wired as an **SR (Set-Reset) latch** — the classic two-cross-coupled-NOR-gates configuration. Structurally:

```
        ┌─────┐
  S ───►│ NOR │──┬──► Q
        └─────┘  │
           ▲      │
           └──────┘
           │      │
        ┌─────┐  │
  R ───►│ NOR │◄─┘
        └─────┘
           │
           ▼
          Q̄
```

Whichever input (S or R) is pulsed HIGH last determines the output state, and — critically — **that output holds even after the input pulse goes back low**, because each gate's output feeds back into the other gate's input. This is exactly the "remember one bit of state indefinitely" behavior the design needs: the first player's button press sets the latch, and it stays set regardless of what any 555 timer does afterward, until the host's reset button explicitly clears it.

This is a genuinely useful two-part pattern worth being able to explain out loud: **timing** (a monostable, decaying/charging RC network) and **memory** (a latch, bistable feedback network) are different circuit primitives solving different problems, and conflating them is the actual design mistake this project is built to avoid.

## Talking points this unlocks

- Deriving the 555 monostable formula from the RC charging equation and the 2/3 VCC threshold, rather than just quoting `T = 1.1RC`
- Real-world timing tolerance from component tolerances (electrolytic caps are notoriously loose, ±20% is common)
- The distinction between a monostable (one-shot, self-resetting) and a bistable/latch (holds state until explicitly changed) — and why a design sometimes needs both
- How two NOR gates cross-coupled create memory from purely combinational-looking building blocks
