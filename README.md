# mos-riot-6532

The MOS 6532 RAM-I/O-timer (RIOT), as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-mos-riot-6532`](https://github.com/emu198x/mos-riot-6532/tree/main/crates/emu198x-mos-riot-6532) | [crates.io](https://crates.io/crates/emu198x-mos-riot-6532) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Atari 2600 and 7800 use it.

## What it models

- **RAM:** 128 bytes, wrapping within that size.
- **I/O ports:** two 8-bit ports with data direction registers. A read
  returns output-register bits for output pins and external input bits for
  input pins.
- **Interval timer:** four dividers (1, 8, 64 and 1024). After it underflows
  it counts at the 1x rate, one step per CPU cycle, whatever the divider was.
- **Status:** the timer underflow flag, which clears on a timer read or write.
- **Mirrors:** a timer or status read ignores A1 and A4, so `$286` and `$296`
  read the timer, and `$287` and `$297` read the status.

The crate decodes the raw Atari 2600 address as the 6507 presents it, from
A0-A4, A7, A9 and A12. The machine calls `tick` once per CPU cycle and
supplies the input lines. The chip owns no bus and makes no callbacks.

It models one 6532 and makes no distinction between silicon revisions. The
source does not name any. I have not checked whether any revision behaves
differently.

## Using it

```rust
use emu198x_mos_riot_6532::Riot6532;

let mut riot = Riot6532::new();
// Load the timer through TIM1T ($0294) and step it one CPU cycle.
riot.write(0x0294, 3);
riot.tick();
let remaining = riot.timer_value();
```

The [API documentation](https://docs.rs/emu198x-mos-riot-6532) is on docs.rs.

## How it is checked

The tests are in
[`src/lib.rs`](https://github.com/emu198x/mos-riot-6532/blob/main/crates/emu198x-mos-riot-6532/src/lib.rs).
The test module has no header comment. One test names Stella, an Atari 2600
emulator; it is an implementation, not a measurement of hardware.

| Area | Checked against |
|---|---|
| RAM, wrapping, direction-register masking | No source named in the tests |
| Timer countdown, all four dividers, post-underflow rate, reload | No source named in the tests |
| Addresses that read the timer and the interrupt flag | Synertek, *Data Catalog*, 1979, SY6532 Table 1 |
| INSTAT reading and the underflow flag | Stella's `M6532::peek` (named in a test comment and in the source) |

No test here compares the crate with a real 6532. A source comment records
that games such as Berzerk and H.E.R.O. hang if the timer powers up to zero,
and cites Stella and Gopher2600 for how they seed it.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amos-riot-6532),
where this chip's issues carry the `chip:mos-riot-6532` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **The timer's power-up value.** The source says the real timer powers up
  to an undefined value, and that Stella and Gopher2600 seed it randomly. A
  fixed zero hangs games that poll the free-running timer. The crate uses one
  fixed pseudo-random non-zero value, so a run can be repeated. It matches
  "not zero", not any particular silicon.

## Not modelled

- **The PA7 edge flag.** The register table in the crate documentation lists
  it as INSTAT bit 6, and a source comment says reading INSTAT clears it.
  Reading INSTAT returns only the underflow bit, and nothing in the crate
  sets bit 6.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine and the chip's revision, include
the program or register sequence, and say what real hardware does and how
you know: a datasheet page, a recording, or a test ROM.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/mos-riot-6532/blob/main/crates/emu198x-mos-riot-6532/CHANGELOG.md). Releases go
through release-plz: merging its release pull request tags the crate and
publishes it.

Licensed GPL-2.0-or-later.
