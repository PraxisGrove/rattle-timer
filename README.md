# rattle-timer

4-level cascading Varghese & Lauck `TimingWheel` ($O(1)$ schedule/tick across 32-bit horizon) & `PeriodicScheduler` — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_timer`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_timer_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
