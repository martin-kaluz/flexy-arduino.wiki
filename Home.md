# What is Flexy?
Flexy is an open-source hardware device for process control training and education. Flexy represents a simple dynamical system with one actuator (fan) and one sensor (flex resistor). The system allows to measure and control an air flow produced by fan. The air flows around an obstacle that is mounted on a flexible strip. Strip bends, as a result of increased hydrostatic pressure. The corresponding change in electric resistance of flex sensor is measured. Flexy is equipped with a microcontroller unit that allow to continuously control the fan speed and measure the bend of flex resistor. The dimensions of device allow to use standard short format Arduino type boards (Uno, Leonardo, 101, Zero, Yun, ...). Flexy is also equipped with one potentiometer knob as an additional input. User can define the functionality of knob in a program of microcontroller (control setpoint, fan control, manual parameter change, ...). 

![Flexy CAD](http://www.kirp.chtf.stuba.sk/~kaluz/flexy/flexy_img.png)

Flexy is made of laser-cut medium-density fibreboard (MDF). The dimensions of the device are 166mm/60mm/70mm (L/W/H).
The device contains a small board with fan-control and sensor-conditioning circuitry. The fan requires an external 12V power supply.

## One package contains
### For all participants
- Arduino UNO Rev.3 (for all participants)
- USB cable (MA/MB - 1m)
### For additional 50EUR, you can get 
- fully assembled Flexy
- power adapter (EU plug Type C, in: 110-240VAC, 50/60Hz, out: 12VDC/1500mA)

If equipped with Arduino-compatible board, the device can be programmed via Arduino IDE. The main library is contained within this repository. To download the files, use either git 

`git clone https://github.com/martin-kaluz/flexy-arduino.git master`

or directly download the [ZIP file](https://github.com/martin-kaluz/flexy-arduino/archive/master.zip).

# Can I get one?
You can make one!

Flexy is, as mentioned before, an open-source hardware. We provide everything that is neccessary to produce the device.

### List of parts and assembly guide will be provided soon.