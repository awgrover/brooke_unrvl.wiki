# POTS Elements/Specs

Google search: POTS phone specification

Also: arduino connecting to telephone

[POTS reference](http://www.hermonlabs.com/products/innerData/pdf/Analog%20Telephony%20Overview.pdf)

Lots of [detail](http://www.epanorama.net/circuits/teleinterface.html) [and](http://www.epanorama.net/links/telephone.html)

microcontroller controlled [circuit](http://www.joes.com/intercom/circuit.html) (but for intercom style). Also, [older](http://techdoc.kvindesland.no/radio/ymse3/20081009163935804.pdf) but pbx

draw a simplified POTS schematic illustrating?

## On/Off Hook
1. Normally open (on-hook)
1. If off hook too long, loud alarm sound.
1. 48V current-loop detect (said to supply 50V). 
  1. 42.6V - 52.5V
1. Off-hook drops V to 3-9V (or 4-15V, or 6-8V).
  1. Off-hook is 15-20milliamps, or 12-80mA. >10mA to detect 
  1.  ~180ohm, or ~200ohm
  1. "one in each wire"
1. on-hook is "several mega-ohms". 0.5mA, <400ms fall-time at on-hook
1. max rise times: 20ms @ 230Ohm loop, 30ms @ 3.2kOhm, 400ms for larger.
1. DC bias on the ring.
1. phone should not release the line till >400ms on-hook
1. do not transmit any info <2sec going off-hook

* How do you convert current to digital (on/off in this case)? Just a transistor.
* Spec of off-hook durations? Side-effects (operator)?

## Dial Tone
1. At off-hook
1. one or two frequency components in the  300  to  500  Hz  range  
2. with  the  levels  ranging  from  -36  dBm0  to  0  dBm0.  
3. Usually  the  dial  tones  are  continuous. 
4. dial-tone removed at dialing.

## Microphone
[[Carbon Microphone]]

1. said to be around 9600 baud equivalent: 8kHz sampling to digital. 8 bit mulaw nonlinear coding which yields about 12 bits of dynamic range
1. "balanced"
2. archetype is carbon powder mic
3. 300 to 3300 Hz. alt 180-3.2kHz
4. Signal to Noise: Approximately 45 dB
5. Signal Levels: -9 dBm average speech across tip/ring. Speech peaks out to +4 dBm
  1. when  measured  at  600  ohm,  integrated  over  the  VF  band  and averaged over 3 seconds
5. full duplex, balanced bi-directional audio
5. a "hybrid": "two wire to four wire hybrid circuit which converts the pair into separate transmit and receive audio paths". "... ICS ..."
5. see table-2 in the reference above for impedence. reference is 600ohms

* specs?
* mic to "line"?
* Power? interaction with other multiplexing?

## "Phone Patch"
for tapping/injecting audio at the phone

see [interfacing audio and pots](http://www.rane.com/note150.html)

## Speaker
1. 300 to 3300 Hz
1. Sidetone (hearing yourself)
1. THD should not exceed 7% 

* how do we limit the signal level, esp out-of-band (up to 6MHz!)
* Speaker specs?
* V levels? Amperages?
* +/- ?

## Alarm Sound

* Louder = what voltage/amp?
* Typical pattern?

## Ring
The trimline needed 45V at about 2A.

Mechanical relays are just barely fast enough, and have significant reverse EM.

1. PBX must not ring when off hook!
1. 90V AC rms. or 25-150 VRMS. "The ring voltage is hazardous."
  1. 20Hz (interrupted for pattern)
  1. or 15-70Hz, 2-8sec pauses.
1. The caller hears a "progress singal" or "ringback"
1. 1 ringer equiv: 1.6kOhm (ac impedence) at 15-68Hz, 40-150VRMS)
  1. 5 REN max

* Amperage?
* What is "ring equivalence" (amperage)?
* What can we use instead?
* Ring patterns?
* How to detect off-hook during ring? How to prevent ring through speaker?
* No protective circuit for ring through handset?

## Busy Tone
1. 420 Hz + 620 Hz, with 0.5 s on 0.5 s off cadence and the level from -52 dBm0 to - 20 dBm0

## Dialing, Pulse
1. 40/60% make/break. 10 pulse-per-second. so, ==ms. "0" is 10 pulses.
2. 100ms between trains
3. As off/on hook.
4. Anti-tinkle for the ringer (a cap I think).
5. off-hook to start dial: may need >3secs.

* Should be mechanically disconnected by handset on-hook?

## Dialing, Tone
1. DTMF
2. 4x4 (4x1 hidden for in-band signaling).
3. maximum limit for DTMF signal power is 0 dBm, 

* Simple DTMF detect & generate for arduino?

## Physical
1. See [6P6C Pinouts](https://en.wikipedia.org/wiki/File:Rj25_connector.jpg)
1. 6P4C for RJ14, 6P2C for Rj11. 4 wire is technically 6P4C for RJ14. [https://en.wikipedia.org/wiki/Registered_jack]
1. Inner 2 wires are standard pots.
2. Outer 2 wires are 2nd line or custom.
3. "straight through"
4. 3 is ring "-", 4 is tip "+". Spec is "polarity may be reversed".
5. Solid core
6. Maximum 1700 ohms for the loop (shorted), 18k ft at 24 gauge.
6. five-nines (99.999%) up-time. 5 minutes down per year (dial-tone at off-hook)
6. 6P6C is RJ25
6. Bus style for multi-"extensions". <1meter to the jack, for "stubs" off the bus.
6. A terminating resister at the end of the bus
6. 10meter max cord to phone!
6. PBX should provide an additional 200-400 ohms "to protect from short circuits and decouple the audio signals."
6. central to curb is 22AWG

* AWG?
* Wiring spec: V/A?

## Misc
1. POTS caller-id might be sent via dtmf between rings.

## Physical Handset
1. often 4P4C (usu. 2C) RJ9/RJ10/RJ22

## Various Euro variations (French, British)
* canada 42.5 to 52.5 Vdc, euro 50 Vdc, japan 48 Vdc, AUS 48 Vdc 
* patterned dial-tones in some countries
* euro/AUS different impendence (~200ohm)
