## 1. Install development tools

- [System Informer](https://systeminformer.sourceforge.io/) for seeing if a driver is running.
- [DebugView](https://learn.microsoft.com/en-us/sysinternals/downloads/debugview) for viewing debug prints.
- [Pawn](https://www.compuphase.com/pawn/pawn.htm) for the Pawn compiler.
- [PawnIO Unrestricted](https://github.com/namazso/PawnIO.Setup/releases/latest) for loading unsigned PawnIO modules.

## 2. Enable test signing

The unrestricted driver is only test signed. [Enable test signing](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/the-testsigning-boot-configuration-option) and reboot.

Once rebooted, ensure in System Informer that the driver successfully loaded:

![systeminformer](https://github.com/user-attachments/assets/2648edde-ce08-4322-9cd8-217da57d67b7)

## 3. Write some test code

`test.p`

```pawn
#include <pawnio.inc>

NTSTATUS:main() {
    debug_print(''Hello World!'');
    debug_print(''Running on %d'', _:get_arch());
    return STATUS_SUCCESS;
}
```

## 4. Compile it

```
> pawncc test.p -C64 -iPawnIO.Modules\include
Pawn compiler 4.1.7152                  Copyright (c) 1997-2024, CompuPhase

Completed successfully
```

Let's break down the parameters:

- `test.p`: File to compile.
- `-C64`: Set cell bit size. PawnIO only supports 64 bit cells.
- `-iPawnIO.Modules\include`: Include directory. This should be pointed at the `include` directory from this repository.

This should create a `test.amx` file in the current working directory.

## 5. Start DebugView to observe debug prints

Run dbgview64.exe as administrator. Ensure Capture -> Capture Kernel and Capture -> Enable Verbose Kernel Output are enabled.

## 6. Test the module

`> PawnIOUtil test test.amx`

We should see the prints appear in DebugView:

![DebugView](https://github.com/user-attachments/assets/fbfa6f66-99c4-4a45-9b4b-6232dc99e1a4)

## End

Congratulations on writing your first PawnIO module! Please review the modules in the repo for usage examples, and the include directory to learn about what natives are available.