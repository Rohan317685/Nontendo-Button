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

## Journal 3 - 2 hours 45 minutes

Today I worked on the 6 tactile switches, piezo passive buzzer, swd debugging header, ESD protection, button for run pin and the wiring for the OLED display. 

![Image 1](https://cdn.hackclub.com/01a2d40d-fa94-796a-bec2-bed46090f443/snip-2027-01-02_01-40-00.png)

![Image 2](https://cdn.hackclub.com/01a2d40d-fb4f-7202-bbd5-94ad1b652599/snip-2027-01-02_01-39-50.png)

![Image 3](https://cdn.hackclub.com/01a2d40d-fbd3-7fbd-8299-5d86162f4bb2/snip-2027-01-02_01-39-43.png)

![Image 4](https://cdn.hackclub.com/01a2d40d-fc75-7df9-a52c-783eb027230d/snip-2027-01-02_01-39-38.png)

![Image 5](https://cdn.hackclub.com/01a2d410-39df-7195-a66f-e6386daf5e21/snip-2027-01-02_01-42-39.png)

I get that 2 hours and 45 minutes logged can feel very unreasonable for this but I've been doing a lot more than just putting together the schematic from example wiring of the parts. 

For example for the buzzer I figured out the RP2040 can drive it as it provides 3.3V, well under the maximum voltage of 15V specified by the datasheet. It has a capacitive load so a series resistor helps limit current spikes when utilising PWM. I used Ohm's law since the RP2040 manual said it has a configurable drive strength of up to 12mA. When the buzzers capacitance charges, for a very brief moment it behaves similarly to a short circuit and can draw a relatively large current like 50+ mA, so the resistor limits this initial current to maximum 10-12 mA. I did 3.3V / 0.012A = 275Ω, meaning the nearest common resistor values are 270Ω and 330Ω. I decided on a 330Ω resistor which theoretically limits the initial current to 10mA.

I also learned more detail about [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation) which I can later use to determine the audio, PWM (Pulse width modulation) is essentially just turning the buzzer off and on a lot of times per second to create different sounds. Turns out PWM is also used in a lot of other places such as LED's to control their brightness; by making it turn off for lets say 25% of the time and it switches on and off 4000 times a second it essentially creates a sense of 75% brightness, this is called a duty cycle. Although for buzzers they care a lot about the frequency, changing the duty cycle like from 50% to 75% just makes the volume quieter/thinner. For example if switch the buzzer 440 times a second it playes note A4 and the frequency can be used to create different musical notes/noises.
![PWM Duty Cycle Graph](https://cdn.hackclub.com/01a2d40b-4693-739d-813f-19a053d6b991/snip-2027-01-02_01-36-52.png)

For the OLED display I learnt a lot: usually the microcontroller can output 3.3v(High) or 0v(Low), tis is called a push pull output but I2C is open drain meaning it pulls the wire to GND or just lets go of the wire letting something else determine its voltage. Basically it cant drive the wire high. What the 2 5.1k pull up resistor's do is bring it to 3.3v(high) when the wire is let go. Also turns out I2C can share multiple displays through the 2 wires because each module has a address, for the OLED I'm using its usually 0x3C, but different I2C devices have different addresses like it could be 0x48 for a temp sensor, the RP2040 will send out the address and let the OLED recognise its address and acknowledge it. 

I've learnt a few more things during working on this bit of the PCB schematic though I don't plan on getting into to much detail about that as I've already went through a lot of detail above. 

You can find the schematic PDF of what has been done sofar [here](https://cdn.hackclub.com/01a2d40b-3b35-7834-ada4-d1a06ad083c5/Nontendo%20Button.pdf).


