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

## Journal 2 — 3 hours, 5 minutes

I've started on the schematic and got a solid bit done, I've gotten 16MB of flash instead of 2MB so that I can store more programs and later it might come in handy for thing's such as more sound effects, sprites and games that demand more storage.

It's been a few months since I used a RP2040 so I read quite a lot of the [RP2040 Hardware Design Documentation](https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008279-DS-2-hardware-design-with-rp2040.pdf) and the [RP2040 Datasheet](https://pip-assets.raspberrypi.com/categories/814-rp2040/documents/RP-008371-DS-3-rp2040-datasheet.pdf).

Last time I used the RP2040, the decoupling capacitors became ridiculously cramped and it was NOT a pleasant sight. This time I've decided to make a few compromises in terms of decoupling. 

![RP2040 decoupling caps](https://cdn.hackclub.com/01a2c7f3-cda3-7384-a9d7-5372fda8c601/snip-2026-12-30_17-16-07.png)

As seen above in the image, a lot of the decoupling capacitors tend to stay north of the chip since there are more power pins on that side compared to any other side. This means that's the one place it tends to become VERY cramped. While the RP2040 design guide recommends to use a 100nF decoupling capacitor for each power pin, I've decided to share a capacitor inbetween `IOVDD(49)` and `USB_VDD(48)` since they are right next to each other.

That should hopefully free up a significantly more amount of space, if I still need to free up space I might later on into routing the PCB make `IOVDD(42)` and `ADC_AVDD` share a capacitor. Generally this is a bad idea but I'm not using any analog inputs so it should be fine. Although this is mainly a last ditch effort if I really can't route it in the provided space.

![Schematic Progress](https://cdn.hackclub.com/01a2c801-5e57-764e-97c4-99eaebae4efb/snip-2026-12-30_17-30-50.png)

A feature I learnt: I mainly used global labels, never really local labels but with global labels I had to pick whether it's input/output/bidirectional which took quite a long time, while local labels are very easy to use and don't require any need to pick input/output/bidirectional. This is something I really wished I learnt earlier 😭.

The receptacle + linear regulator routing was quite smooth and I learnt that the CC pins (CC1 + CC2) are called Configuration Channels and help the device determine things such as if the USB-C receptacle is connected, which device supplies power and more. I also learnt quite a lot about data lines and Quad SPI. Quad SPI is basically using 4 bidirectional data lines, IO0 - IO3 to move data faster than Dual SPI and SPI.

I learnt quite a bit about crystals such as the drive limiting resistors and how some crystals have inbuilt capacitors while mine has external caps.

I've been quite silly aswell since I forgot to capitalise some of the local labels and their case sensitive also kept in 5k resistors instead of 5.1k so I spent around 20 minutes going back and running ERC + Changing small mistakes. 

You can find the schematic PDF of what has been done sofar [here](https://cdn.hackclub.com/01a2c7ee-01c2-7628-a1ee-b1ce5dee453e/Nontendo%20Button.pdf).

