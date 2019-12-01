Welcome to the boogaboo_disasm_msx wiki!

## Interesting files
* disassembly.asm: main file. It will include the other when assembled.
* scripts/draw_scenario.py: reads the assembled binary and creates the following image of the complete cave:

![](http://mcolom.perso.math.cnrs.fr/ext_images/pulga/gi_scenario.png)

* scripts/draw_sprites.py: reads the assembled binary and creates several small images with the (magnified) sprites.

## How to assemble the code?
You can use for example: `z80asm disassembly.asm`. Then you can verify that the compilation matches exactly the the control sum of the original code. The expected sum with `shasum a.bin` is 9a63f2a6064a8e28f7251f78c3e91672f5de5253.

## Which are relevant references about the MSX-BIOS?
[http://map.grauw.nl/resources/msxbios.php](http://map.grauw.nl/resources/msxbios.php)
[https://www.konamiman.com/msx/msx2th/th-ap.txt](https://www.konamiman.com/msx/msx2th/th-ap.txt)
[https://www.msx.org/wiki/Data_for_MSX_description_from_Main-ROM_Bios](https://www.msx.org/wiki/Data_for_MSX_description_from_Main-ROM_Bios)

## And what about the VDP and the graphics?
[http://map.grauw.nl/articles/vdp_tut.php](http://map.grauw.nl/articles/vdp_tut.php)
[http://map.grauw.nl/resources/video/texasinstruments_tms9918.pdf](http://map.grauw.nl/resources/video/texasinstruments_tms9918.pdf). See sections 2.4.1 and 2.4.2.
[https://www.msx.org/wiki/SCREEN](https://www.msx.org/wiki/SCREEN)
[https://www.msx.org/forum/development/msx-development/question-screen-1-2-name-table](https://www.msx.org/forum/development/msx-development/question-screen-1-2-name-table)
[http://bifi.msxnet.org/msxnet/tech/tms9918a.txt](http://bifi.msxnet.org/msxnet/tech/tms9918a.txt)
