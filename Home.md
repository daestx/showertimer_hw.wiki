# Welcome to the showertimer_hw wiki!

The ShowerTimer is divided into two projects with separate repositories, one for the hardware and one for the software. Both projects have separate wiki pages that refer to their own project context. However, there is certainly some overlap of information.

[Hardware Wiki](https://github.com/daestx/showertimer_hw/wiki/_new)   
[Software Wiki](https://github.com/daestx/showertimer/wiki)

## Principle

<p align="center">
<img src="https://user-images.githubusercontent.com/93374366/221401998-1479e5f6-8c01-425c-9bca-1f3605824cf6.png" width="250"/>
</p>

The principle of operation of the shower timer is based on the measurement of the water flow through the shower hose. The aim is to make the user aware when he showers for too long. The shower time is displayed via an RGB LED. Depending on the length of the shower, the color of the display changes from green to blue to red.

A tap extension is used for this purpose. Inside the extension is a 3D printout shown above. When water flows through this extension, the propeller (shown in light green in the picture) is set in rotation. 3 Neodymium magnets (diameter 3mm) are located on both sides of the propeller shaft at the top.

Therefore, the magnets are also moved. Outside the extension, a magnetic field can then be measured by a Hall sensor.

Another sensor measures the temperature on the outside of the extension. This allows the water temperature to be determined.

It is important to choose the extension from a thermally conductive, non-magnetic material. A brass fitting is used.

## Mechanical construction
On the following photo you can see the first prototype for testing the principle of operation.
<p align="center">
<img src="https://user-images.githubusercontent.com/93374366/221402949-707b7b58-005c-4461-a31e-eb091022541e.png" />
</p>

The fitting is installed as an extension in the water inlet. It should point vertically downwards. The prototype shown here is cut open at the side to allow measurements to be taken on the PCB. On the lower side there is a ring-shaped lid (not mounted here in the prototype), which seals the compartment in which the hardware is located, as well as the battery compartment. The battery compartment is located opposite the PCB. It contains a battery holder that accepts a 3V button cell type CR2032.

## Schematic and Layout
The aim of the circuit is to provide a battery-powered hardware that can be operated for as long as possible. Therefore, care must be taken to put the circuit into a sleep mode with the lowest possible current consumption as soon as the shower is switched off.

In addition, the selection of the low power components used is very important. Last but not least, the circuit board must be as small as possible so that the housing does not become so large. For this reason there are only SMD components on the PCB. Finally, it should be possible to manufacture the PCB in manual assembly.

### Microcontroller
The low power microcontroller used for the circuit is a STM32L021D4. This is a 32-bit ARM based Cortex-M0 with 16KB Flash and 2KB SRAM.  Its TSSOP14 housing is the smallest of this series. In the project the microcontroller uses its internal RC oscillator. Therefore no further external circuitry is necessary

### Indicators
The three signals for the RGB connections of the LEDs are switched via mosfets. Each GPIO pin of the controller switches the gate voltage of the N-channel FET.

### Magnetic Field sensor
The Melexis low power MLX90248 Hall sensor is normally applied for battery powered applications. For example, it can be used to detect if the tablet case is closed. Inside the case there is a magnet whose field detects the tablet when the cover is closed.This Hall sensor is used similar to a switch. Above a certain threshold, the magnetic field is detected as present. The output signal from the Hall sensor is read directly via an ADC input on the microcontroller.

The Hall sensor is located on the back of the PCB so that it is as close as possible to the fitting

### Wakeup interrupt
Most of the time the circuit is operated in sleep mode. However, when the shower is used, the microcontroller should wake up. For this, the external interrupt EXTI14 must be set to GND for a short time.
This signal is generated from the hall sensor output. As soon as a magnetic field is detected and the output of the Hall sensor switches, a pulse is generated with the rising edge via the RC network, which is applied to the input of an inverting Schmitt trigger. As soon as its threshold value is reached, the Schmitt trigger switches its output signal to low. This is then also applied to the EXTI14 input and the microcontroller wakes up.

<p align="center">
<img src="https://user-images.githubusercontent.com/93374366/221407614-078cebb2-1396-4774-a08c-064509510aab.png" width="700"/>
</p>

### Temperature sensor
Texas Instruments LM94021 is a multi-gain analog temperature sensor that operates at a supply voltage as low as 1.5V. While operating over the wide temperature range of −50°C to +150°C, the LM94021 delivers an output voltage that is inversely proportional to measured temperature. With the current gin selection GS1 = GS2 = GND, the sensor shall operate within a temperature range from 0°C to +50°C and VDD = 1.5V to 5.5V. The output signal from the temperature sensor is read directly via an ADC input on the microcontroller.


## current consumption
The sleep current has been measured with a [tinyCurrent](https://github.com/nfhw/tinycurrent) device. An initial measurement showed that the current consumption in sleep mode was 13 micro amps. With a battery capacity of about 230 mAh, the shower timer could be operated for about 2 years, in sleep mode, at best.Thus, the service life depends decisively on how often and how long the shower is operated. further measurements will follow in order to be able to give a better estimate of the battery life time.



