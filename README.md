# z8536 bit catchers for MAME

Implements the Zilog Z8536 CIO's "1s catcher" bit-port input option in MAME's
`z8536` device, which stored the Special I/O Control register and never used
it. The patch applies to MAME 0.289, `src/devices/machine/z8536.{cpp,h}`.

```
git apply z8536-bit-catchers.patch
```

## What a 1s catcher is

Per the Zilog CIO datasheet, a bit-port pin whose Data Direction bit selects
input and whose Special I/O Control bit is set becomes a "1s catcher": a latch
that can never miss a 1.

* The catcher latches a 1 the moment one appears on the pin, evaluated after
  the Data Path Polarity inversion, and holds it regardless of the pin's later
  state.
* Writing the port's data register clears each catcher wherever the written
  bit is 0. That is the documented software protocol for re-arming.
* Writing Data Path Polarity re-evaluates the catchers immediately: inverting
  the path while the pin sits at the old level presents a fresh 1, which the
  catcher must latch there and then. Software uses exactly this to catch the
  opposite edge next.
* The pattern-match logic compares the latched input register, so a caught
  pulse stays visible to the match until software clears it.
* A read of the port data register shows the latch OR'd with the live pin.

The new state (`m_catch[3]`) is added to save states.

## Why it was needed

Written for a MAME driver in progress for the Microbee Systems GAMMA (1987),
whose firmware arms CIO port A bits 3-0 as 1s catchers for the two quadrature
phases and two buttons of its incremental mouse, with OR-priority pattern
matching over the same bits, and inverts the data path from the interrupt
handler to follow both edges of each phase. Without the catchers the phase
pulses fall between polls and no mouse interrupt is ever generated.

## Risk to other machines

No driver in 0.289 used the Special I/O Control register (it was write-and-
store only), so machines that never set it see no change: with SIOR = 0 the
new path reduces to the previous behaviour.

## Testing

Exercised on the GAMMA driver: hundreds of mouse pattern matches per minute
where there were zero, both axes decode with the correct sign, and the
machine's other CIO users (two counters at 50 Hz and 285 Hz, port A level
interrupts from the floppy subsystem, port B parallel output) behave as
before.

## Where to look

This patch came out of emulating a specific machine, and the context is there
rather than here: <https://github.com/ajfa/alfaskop-system41>, an Ericsson
Alfaskop System 41, where the bus controller uses the Z8536's 1s catchers to
latch line events that would otherwise be missed between polls.

## License

BSD-3-Clause, matching the MAME source files it modifies.

Used by the [Microbee GAMMA driver](https://github.com/ajfa/mame-gamma), whose OS relies on the catchers for its keyboard and mouse interrupts.

## AI assistance

Written with the help of Claude (Anthropic).
