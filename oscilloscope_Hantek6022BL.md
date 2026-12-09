# Quick guide to Hantek 6022BL USB Oscilloscope

This guide covers basic, low-voltage measurements using the Hantek 6022BL USB
oscilloscope and OpenHantek software on Linux.

While a *digital multimeter* shows *static* voltage measurements, an
*oscilloscope* shows how voltage changes over time. It is useful for seeing
waveforms, checking whether a signal is steady or changing, and measuring
quantities such as voltage decay rate, period, and frequency.

---------------------------------------------------------------------------

## Precautions

**Use this USB oscilloscope only for low-voltage electronics.**

If you are unsure whether a circuit is safe to measure, stop and ask for help.

* **DO NOT** connect the oscilloscope to 120v outlets or other high voltage sources
  * (The valid range is +/- 5v, or +/- 50v if probe is in 10x mode)
* **DO NOT** connect the ground clip to a non-ground reference
  * (The scope's ground is not isolated from the computer ground over USB)
* **DO NOT** connect the two different channel grounds to different grounds
  * (They are not isolated from each other)
* Turn off the circuit before attaching or moving probe clips whenever practical
  * Avoid shorting adjacent pins with the probe tip

---------------------------------------------------------------------------

## Specifications

| Key | Value |
|---|---|
| Analog inputs | 2 channels (CH1 yellow, CH2 blue) |
| Analog bandwidth | 20 MHz |
| Maximum sample rate | 48 MSa/s |
| Realistic sample rate | Up to 30 MSa/s with one channel; up to 15 MSa/s with both channels |
| Vertical resolution | 8 bits |
| Input impedance | 1 MΩ in parallel with approximately 25 pF |
| Normal input measurement range | ±5 V at the scope input |
| Absolute input limit | ±35 V (DC + AC peak); exceeding it can damage the instrument |
| Coupling | DC by default |
| Power / connection | USB 2.0 |

### Attenuating probes

There's a 10x setting on the probe itself.  When using that setting, the voltage
will be 10x the reading on the screen, unless you compensate via the software.

---------------------------------------------------------------------------

## Initial setup

* Set the H/P mode to H
  * That means we're using it in oscilloscope mode not logic analyzer mode
* Connect the probes
* Connect the USB (you don't need the dual black/red thingy)
* Launch OpenHantek
* Allow OpenHantek to update the firmware
  * Firmware updates have to be applied whenever the Hantek powers up

### Calibration square wave

The Hantek has a built-in calibration signal which is a good sanity check.

#### Calibration signal

| Key | Value |
|---|---|
| *Wave type* | square wave |
| *Voltage* | 2 V peak-to-peak (Vpp) |
| *Default Frequency* | 1 kHz (1 ms period) |
| *Frequency Range* | selectable in OpenHantek, 32 Hz to 100 kHz |

#### Displaying the signal

* Set the CH1 probe to 1x
* Connect the CH1 probe ground to the calibration ground terminal
* Connect the CH1 probe tip to the calibration signal terminal
* Set up CH1 appropriately in OpenHantek
  * Enable CH1
  * DC coupling
  * 500 mV/div (vertical)
  * 200 µs/div (horizontal)
  * Edge triggering on CH1, normal, click near middle of voltage range
* Verify that apparent measurements match selected signal

### Trying some other frequencies

| Signal frequency | Period | Suggested time scale |
|---:|---:|---:|
| 100 Hz | 10 ms | 2 ms/div |
| 1 kHz | 1 ms | 200 µs/div |
| 10 kHz | 100 µs | 20 µs/div |

The calibration output can also be used to adjust the compensation on the probe,
but please ask before doing this.

---------------------------------------------------------------------------

## Typical measurement process

### Setup

* Do the initial setup and sanity check as above
* *Check the ground* with a DVM to make sure it's 0V, if not sure
* Connect the ground
* Set the probe to 1x or 10x mode as appropriate
  * *Remember* it can't handle high voltage, not even normal AC power
* Connect the probe tip

### Get the signal where you want it

* Adjust the V/div and time/div scales so the signal can be seen/understood
  * Start with a sensible guess if necessary
  * A red CH box means clipping--voltage range exceeded
* Set the trigger approprately
  * Auto means just run all the time
  * Normal will keep redrawing
  * Single will only update when you hit play
  * Rising or falling edge as appropriate
  * Click the yellow or blue marker to the right of the graph to set voltage
  * You want a solid green TR indicator box

### Measure

* Estimate the voltage and period based on grid measurement
  * Compare to the automatically measured numbers

---------------------------------------------------------------------------

## Further information

* [OpenHantek6022 project and documentation](https://github.com/OpenHantek/OpenHantek6022) -- software source, releases, and project notes.
* [OpenHantek6022 User Manual (PDF)](https://raw.githubusercontent.com/OpenHantek/OpenHantek6022/main/docs/OpenHantek6022_User_Manual.pdf) -- detailed explanations of the interface, controls, triggering, measurements, and calibration functions.
* [Original Hantek 6022BL User Manual](https://www.hantek.com/Product/Hantek6000/HT6022BL_Manual.pdf) -- not particularly useful.
* [Hantek 6022BL product page](https://www.hantek.com/products/detail/153) -- manufacturer's hardware specifications and accessories.
