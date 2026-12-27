## Journal 1 - 45 Minutes

I've been wanting to build a small PCB handheld console for a while and decided to work on it today.

Firstly I started looking for pre-made firmware and found a few good projects after 20 minutes of searching:

1. [Punkstation](https://github.com/Hellmole/PunkStation-gaming-console)
2. [Pico Gamer](https://github.com/dkyazzentwatwa/pico-gamer)
3. [MegaGames Compilation](https://github.com/tscha70/MegaGamesCompilationPicoAdafruit)

I decided to use [Punkstation](https://github.com/Hellmole/PunkStation-gaming-console) because it has a lot of options and the games are quite unique and easy to setup. It also fit the constraints I had for my handheld such as 6 switches, a 1.3 inch display and so on.

I also decided on the parts neccessary also ensuring the software is compatible:

- RP2040 for MCU
- W25Q16JVSSIQ for 2MB of flash
- AP2112K-3.3 for the regulator
- USBLC6 for usb esd protection
- ABM8-272-T3 for the 12Mhz crystal
- TYPE-C-31-M-12 USB-C receptacle
- 1.3″ SH1106 128×64 OLED display
- muRata PKM13EPYH4002-B0 for the piezo buzzer
- SHOU HAN TS665CJ for the 6 tactile switches
- kinghelm KH-6X6X5H-STM for reset and bootself
- 3 pin header for debugging SWD

I have not included the resistors and passive components in this list and it's still a very rough list, it may change.

Here's some inspo pics of what I'm going for:

![1](https://cdn.hackclub.com/01a2b887-004a-72cf-9de4-194811a42779/snip-2026-12-27_17-22-29.png)

![2](https://cdn.hackclub.com/01a2b886-ff0e-70f0-ac01-a76697bf6904/snip-2026-12-27_17-22-17.png)
