This is a Blood workspace: `lib` (package `gpio`) and `cli` (package `gpio_cli`).

- Everything is in English: code, comments, messages and docs.
- Run `blood guide` for syntax and `blood guide std` for the standard library.
- Run `blood check`, `blood lint`, `blood test` and `scripts/test-vm.sh` after edits.
- Never read, switch or watch lines of the computer itself in a test: laptops have GPIO chips too, and
  their lines control real hardware. `scripts/test-vm.sh` uses a simulated chip in a virtual machine.
- "Changing it" in `README.md` says which file to edit for which change.
- Only `lib/kernel.blood` knows the kernel's structures. Check offsets and sizes with a C compiler.
