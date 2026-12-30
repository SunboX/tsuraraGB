# tsuraraGB
Nintendo Gameboy cartridge-shaped FPGA (Lattice iCE40UP5K) development board

The [cartridge](https://ecadforge.app/?url=https%3A%2F%2Fgithub.com%2Frniwase%2FtsuraraGB%2Fblob%2Fmain%2Fpcb%2Fmain%2FtGB-main.kicad_pcb&view=pcb) and [programmer](https://ecadforge.app/?url=https%3A%2F%2Fgithub.com%2Frniwase%2FtsuraraGB%2Fblob%2Fmain%2Fpcb%2Fprogrammer%2FtGB-prog.kicad_pcb&view=pcb) both label the programming connector `J2`.
Pins 4–7 carry SCK, MOSI, SS and MISO in that order. On pins 8 and 9, the cartridge's `IO0` and `IO1` line up with the programmer's `UART_RXD` and `UART_TXD`, respectively.

![tsuraraGB Rev.B board](misc/tGB-topview.jpg)
![tsuraraGB Rev.B board](misc/tGB-led.jpg)
