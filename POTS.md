# POTS Elements/Specs

draw a simplified POTS schematic illustrating?

## On/Off Hook
1. If off hook too long, loud alarm sound.

* Should be a current loop detect. Normally open (on-hook).
* What is the current-loop detect voltage? Amperage?
* How do you convert current to digital (on/off in this case)? Just a transistor.
* Spec of off-hook durations? Side-effects (operator)?

## Normal Voice out
1. said to be around 9600 baud equivalent

* Speaker specs?
* frequency range?
* V levels? Amperages?
* +/- ?

## Alarm Sound

* Louder = what voltage/amp?
* Typical pattern?

## Ring
30V+ AC, ~30Hz. The trimline needed 45V at about 2A.

Mechanical relays are just barely fast enough, and have significant reverse EM.

* What Voltage is spec? Amperage?
* What is "ring equivalence" (amperage)?
* What can we use instead?
* Ring patterns?

## Physical
RJ11 4 wire.

1. Inner 2 wires are standard pots.
2. Outer 2 wires are 2nd line or custom.
3. "straight through"
4. No polarity. Multiplexed signals.


