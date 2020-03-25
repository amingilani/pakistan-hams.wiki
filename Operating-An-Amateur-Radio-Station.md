_⚠️ **Work in Progress:** This page is not ready for use yet. Please help improve it by editing it, [opening an issue](https://github.com/amingilani/pakistan-hams/issues/new) for a structured discussion, or by talking about it in the PARS community._

-------

The PTA test requires us to learn the following as basic operational knowledge.

>Pakistan Telecom Authority (PTA), PARS, International Telecom Union (ITU), International Amateur Radio Union (IARU) and other Countries Amateur Societies – Basic Knowledge about their locations and functions. Basic Knowledge of the Pakistan Amateur Service Regulations, 2004, International Radio Regulations pertaining to Amateur Radio Service, its various aspects of operation like allocation of frequency bands, Call Signs, interference, distress/emergency transmissions including International Time signals and Frequency Standard Signals. The ‘Q’ code about twenty (20) items should be memorized. Similarly International Phonetic Alphabets, numbers and other abbreviations should be remembered as given below:-   
>“Q” code – QRA, QRG, QRH, QRJ, QRK, QRL, QRM, QRN, QRS, QRT, QRV, QRX, QRZ, QSB, QSL, QSO, QSP, QSY, QTH, QTR etc
>
>Phonetic Alphabets such as:-  
>A......ALFA   
>B......BRAVO   
>C......CHARLIE   
>D......DELTA   
>E......ECHO   
>F......FOXTROT

Let's break this list down into chunks to memorize:

1. The ITU, IARU, amateur radio societies like PARS, and how amateur bands are allocated
1. Spectrum regulation and national authorities like the PTA and FCC
1. Pakistan's radio and amateur radio regulations
1. The anatomy of a call sign
1. The NATO/ICAO phonetic alphabet and figures
1. Commonly used Q-codes and procedure words
1. _[TODO]_

## Operating Through A Repeater

Using a repeater extends the range of the communications you can achieve with the radio alone. To operate through one, you'll need:

* The transmit (TX) frequency
* The receive (RX) frequency
* A CTCSS tone (optional)

How you'll program your radio depends on the exact settings, method you choose, the make and model of your radio, and whether you want to save the programming into a channel. However, for simplicity, let's assume:

* You own a Baofeng handheld radio
* You're programming through the radio interface itself
* You've been given the following settings:
  * TX: 145.020 MHz
  * RX: 147.480 MHz
  * CTCSS: 120.2 Hz

### CTCSS and Repeater Operations

Here, let's get a quick overview of what radio repeaters are, and what CTCSS tones are. They both play a vital role in programming radios.

**Radio repeaters** simply repeat what they hear on one channel out onto another. When placed in strategically locations, other radios can use them to relay messages to each other.

![Illustration of radio repeaters](https://upload.wikimedia.org/wikipedia/commons/8/89/Repeater_Talk_around_channel.png)

In the illustration above, we see that two radios can talk to each other despite there being a mountain between them. They both:

* Transmit on frequency-A (Fx-A)
* Listen to frequency-A (Fx-B)

The repeater, on the other hand:

* Transmits on frequency-B (Fx-B)
* Listens on frequency-A (Fx-A)

**Continuous Tone-Coded Squelch System** (CTCSS) embeds a continuous into the transmission, the receiver will not play the transmission unless this tone is present. This ensures the radio does not sound in case of interference, or for unrelated transmissions.

For more information, to fully understand CTCSS and the different ways it can work, watch this video below:

[![CTCSS de mystified](https://img.youtube.com/vi/-TXeYgNEC6Q/0.jpg)](https://www.youtube.com/watch?v=-TXeYgNEC6Q)  
_**Video**: CTCSS de mystified_

You should now have a better understanding of both these, and can proceed to programming your repeater.

### Mapping The Information To Your Settings

To program the repeater we'll be using the following options:

* `11 R-CTCS`: Receive CTCSS
* `13 T-CTCS`: Transmit CTCSS
* `25 SFT-D`: Repeater Shift Direction
* `26 OFFEST`: Repeater Offset (MHz)

#### Programming CTCSS

This one is fairly easy, just set both `11 R-CTCS` and `13 T-CTCS` to `120.200` Hz. We'll be using the same tone for sending and receiving in this case.

**First make sure your radio is in Frequency Mode**. This varies radio to radio, consult your manual to learn how to do this.

#### Programming Repeater Offset

When you set a frequency on your radio, it starts listening to it automatically. When you press the transmit button, it starts transmitting. But it also has the ability to **shift** its transmission frequency when you press the button. For this we program it using `25 SFT-D` and `26 OFFEST`.

We know we'll be receiving at 147.480 and transmitting at 145.020 MHz. This means we need to shift by 145.020 Mhz - 147.480 MHz = -2.46 MHz every time we press the transmit button. Enter the following settings:

* `25 SFT-D`: `-`
* `26 OFFEST`: `002.460` MHz

And we're done. Your radio is ready to use with the repeater. For your assignment, figure out how to save these settings to a channel. Hint: you'll be using `27 MEM-CH`.



