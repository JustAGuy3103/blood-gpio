# blood-gpio

[![Tests](https://github.com/JustAGuy3103/blood-gpio/actions/workflows/test.yml/badge.svg)](https://github.com/JustAGuy3103/blood-gpio/actions/workflows/test.yml)

LEDs, buttons, relays and sensors for [Blood](https://github.com/anomalyco/blood): switch, read and watch
the GPIO pins of a Raspberry Pi and other Linux boards, without any C library.

- Uses the kernel's current GPIO interface, not the removed `/sys/class/gpio`
- Pull-up and pull-down, inverted lines, open drain, debouncing
- Waits for changes without using the processor, with exact times
- Error messages that say who is using a pin

## Library

```sh
blood pkg add github:JustAGuy3103/blood-gpio --name gpio --tag v0.1.0 --path lib --caps Fs --allow-ffi
```

An LED on GPIO17 that follows a button between GPIO27 and ground:

```blood
namespace app

pub fn main() needs { std.sys.Stdio } {
    provide { gpio.Kernel } {
        try {
            let chip = gpio.open("gpiochip0")?
            defer (move chip).close()
            let led = chip.output(17, gpio.OutputOptions {})?
            defer (move led).close()
            let button = chip.input(27, gpio.InputOptions { pull: .Up, inverted: true, watch: .Both, debounce: std.time.millis(5) })?
            defer (move button).close()
            while true {
                if button.wait(std.time.seconds(60))? is .Some(change) { led.set(change.on)? }
            }
        } catch {
            gpio.Error { message, .. } => std.sys.Stdio.eprintln(message),
        }
    }
}
```

`provide { gpio.Kernel }` allows the library to make its system calls. `chip.find("GPIO17")` finds a line
by its name, `chip.info(17)` tells who uses it, and `gpio.chips()` lists all chips.

## Command line

```sh
mkdir -p build && blood build gpio_cli.main -o build/gpio
```

```sh
build/gpio list
build/gpio blink gpiochip0 GPIO17 --ms 200
build/gpio watch gpiochip0 GPIO27 --pull up --inverted --debounce 5
```

`list` only looks. Everything else uses the pin, so check the wiring first.

## Good to know

- Look for the right chip with `gpio list`. On a Raspberry Pi the header pins are the lines called
  `GPIO0` to `GPIO27`, and the numbers are those of the chip, not the positions on the header.
- A pin is only yours until you close it or the program ends. What it does then depends on the hardware.
- Pins work with 3.3 V. A motor or relay needs a driver in between.
- PCs and laptops have GPIO chips too. Their lines control parts of the computer, so leave them alone.

## Limits

- Tested with the kernel's simulated GPIO chip, not yet on a real board. Reports are welcome.
- Needs Linux 5.10 or newer on a 64-bit system.
- One line per request, so several lines cannot be switched at exactly the same moment.
- No PWM, I2C or SPI. The kernel has other interfaces for them.

## Changing it

| Change | File |
| --- | --- |
| Options for inputs and outputs | `InputOptions`, `OutputOptions` and `input_flags`, `output_flags` in `lib/line.blood` |
| Information about chips and lines | `lib/chip.blood`, and `parse_line_info` in `lib/kernel.blood` |
| Kernel numbers, structures, system calls | `lib/kernel.blood` |
| Error kinds and their texts | `lib/error.blood` |
| Commands and options of the program | `cli/main.blood` |
| A new version | `version` in both `package.blood` files and in `cli/main.blood`, `--tag` in this file, and an entry in `CHANGELOG.md` |
| Blood version | `toolchain` in `workspace.blood` |

## Tests

```sh
blood check && blood lint && blood test
scripts/test-vm.sh
```

The second command starts a small virtual machine with QEMU, gives it a simulated GPIO chip and compares what the
program and the chip report. It runs in about half a minute, needs no root rights and does not touch the pins of
your computer.

## Changes

[CHANGELOG.md](CHANGELOG.md) lists what changed in each version and what does not work.

## License

MIT, see [LICENSE](LICENSE).
