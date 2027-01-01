# Changelog

Newest version first. Each version lists what changed and what does not work.

## Unreleased

### Changed

- The project is pinned to Blood 0.0.30, because that version refuses projects with an older pin. The
  library itself is the same as in 0.1.0.

## 0.1.0 (2026-12-30)

The first release: switch, read and watch GPIO pins on Linux boards.

### Does not work

- Linux older than 5.10, and 32-bit systems.
- Switching several lines at exactly the same moment.
- PWM, I2C and SPI. For I2C there is [blood-i2c](https://github.com/JustAGuy3103/blood-i2c).
- Building a checkout of this version with Blood 0.0.30, because of its pin. Use the branch `main`. As a dependency
  (`blood pkg add`) the library works with Blood 0.0.28 and 0.0.30.

### Not tried yet

- A real board. The simulated GPIO chip of the Linux kernel was used.
