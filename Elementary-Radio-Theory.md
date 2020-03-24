_⚠️ **Work in Progress:** This page is not ready for use yet. Please help improve it by editing it, [opening an issue](https://github.com/amingilani/pakistan-hams/issues/new) for a structured discussion, or by talking about it in the PARS community._

-------

PTA's syllabus requires knowledge of the following:

> Audio/Radio Frequency Bands, resonance (series & parallel), Audio and Radio Frequency transformer, circuit diagram of Radio Receiver and Transmitter (both valve type as well as using solid state devices), receiver characteristics like sensitivity, selectivity, tone, cross modulation interference, squelch, signal to noise ratio, beat frequency oscillator and the distribution of Radio Frequency Spectrum. Similarly in case of transmitter, types of oscillator, different modes of modulation and transmission, radio wave propagation,. Ground waves, ionospheric layers, sky waves, skip zone and fading. Type and kind of Antennae, their construction and characteristics. Measuring Instruments generally used by Amateurs for testing the performance of Receiver, Transmitter and Antenna. Elementary Theory of Space Communication.

This is a lot of material, so don't let it overwhelm you.

## The Electromagnetic Spectrum

The **electromagnetic (EM) spectrum** isn't a physical object. It's an idea we use to help visualize different frequencies and chart out their uses.

> **electromagnetic spectrum**  [noun]  
> The range of wavelengths or frequencies over which electromagnetic radiation extends.  
> — [Oxford](https://www.lexico.com/definition/electromagnetic_spectrum)

All EM energy lies on the spectrum, including light, radio waves, ionizing radiation like X-rays and gamma rays, and more. Even your microwave oven operates using a frequency on the EM spectrum.

![EM Spectrum illustrated](https://upload.wikimedia.org/wikipedia/commons/thumb/c/cf/EM_Spectrum_Properties_edit.svg/1350px-EM_Spectrum_Properties_edit.svg.png)  
Image courtesy [Inductiveload](https://en.wikipedia.org/wiki/File:EM_Spectrum_Properties_edit.svg)

### Frequencies and Wavelengths

In radio, a **frequency** is the number of times EM cycles at a given point per second. The unit for this is the **hertz** named after [Heinrich Rudolf Hertz](https://en.wikipedia.org/wiki/Heinrich_Hertz).

The **constant speed of light** in a vacuum is 299,792,458 metres per second, but the more convenient figure to remember is 300,000,000 meters per second.

A **wavelength** is the distance between two full cycles of an EM wave, or an easier way to remember this is the distance between two peaks of an EM wave. Using definitions above, we can define the following general identity for 

Using these two pieces of information above, we can tell that the relationship between wavelength (_λ_) and frequency (_f_) in the form _λ = c / f_, where _c_ is the constant speed of light. An easier way to remember this, though, is that `wavelength = 300 / in_MHz(f)`


## Antennas

Antennas radiate the signal from your transceiver into free space.

### Half-wave dipole

The half-wave dipole antenna should be your first antenna since it is the easiest to construct. It is made by center-feeding two symmetrical lengths of conductive material, such that the total length of the antenna is half the wavelength of your target resonant frequency. The antenna may have to be shortened to match the material's velocity factor, and a 1:1 balun may be installed at the feed point to match the unbalanced signal from a coaxial cable to the balanced antenna.

![Half-wave dipole](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f6/Lambdaover2-antenna.svg/506px-Lambdaover2-antenna.svg.png)  
Image courtesy [MHz`as](https://en.wikipedia.org/wiki/File:Lambdaover2-antenna.svg)

#### Construction

You can use any two pieces of metal for your construction, but we suggest starting with soft copper tubing. In Pakistan, these are available at dedicated shops near fridge or AC repair stores. They're called "copper tubing" or "capillary tubing".

Get this as straight as possible, and create a piece as long as half the target wavelength shortened by 4%. We recommend 146 MHz for approximately 98.6 cm. For now, attach the centerline of the coax to one arm, and the outer braiding to the other, and you should have yourself a dipole antenna. We leave it to you on how to mount it.

#### Characteristics

This is an omnidirectional antenna. When mounted vertically polarized, the antenna radiates equally out the sides as visualized below:

![Dipole antenna](https://upload.wikimedia.org/wikipedia/commons/thumb/9/97/Elem-doub-rad-pat-pers.svg/1600px-Elem-doub-rad-pat-pers.svg.png)

