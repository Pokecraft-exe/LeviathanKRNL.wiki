
## Welcome to the LeviathanKRNL wiki!

### This wiki helps you to use and build an application for Leviathan Kernel

### How to use

Leviathan Kernel no have any mouse driver but you can use Keyboard to use the graphical cursor ;)

Numpad: 8 Cursor Up

Numpad: 6 Cursor Right

Numpad: 4 Cursor Left

Numpad: 2 Cursor Down

Numpad: 5 Left Click

Numpad: 0 Right Click

### How to build an application

## 1 build an app

/* NOT DISPONIBLE */

you compile with the GCC cross-compiler x86_64-elf and use the linker to link to the kernel, the main function (not determined) will be called with the PROGRAM type, it returns a PROGRAM value and just calls a void function.

to make a window, struct window* NAME = window(location_x, location_y, size_x, size_y, "NAME"); //actually the color is only white.

go to <a href="https://github.com/Pokecraft-exe/LeviathanKRNL/wiki/Graphic">Graphic</a> page.