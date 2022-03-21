Basic Informations about the electrical circuit in the Fanatec Wheelbases. This is intended to give an understanding how to connect buttons, switches or analog components such the wheelbase can interpret the signals in the right way. Mainly the Documentation of scattered information about the different connections should be collected here in one spot. It should be made accessible for all.

# Definitions

The Schematics show the RJ12-6p6c jacks by looking straight onto them. The rotation is definded by the visible notch.

_todo Picture Schematic Notch - Real Notch_

Because Pin 1 in the Wheelbase connector has to connect to Pin 1 on the peripheral device and every other pin to their counterpart, the RJ12 cables have to be flipped cables where when you look at both ends notch up at the same time the strands have to be in the same sequence and must not be mirrored.

_todo Picture right and wrong cable_

To prevent confusion will there be no further references to the cables, but just the female RJ12 Jacks of the base and the peripherals.

# Basics Wheelbase
The schematics are based on the DD1 but should be transferable to other Fanatec wheelbases, especially the connections for the peripherals. Depending on your base the CAN, Data, E-Stop, Torque-Key and/or Handbrake connectors might not be present.

## Schematic
![](https://raw.githubusercontent.com/FendtXerion3800/Fanatec-Connectivity/main/Images/schematics/DD1_Wheelbase_RJ12_Connectors.PNG)

The Schematic is not fully completed and i try to update it if i get new Informations. Feel free to let me know about things i should add or change.

## Basic Inputs
Like shown in the schematics most inputs of the wheelbase are pulled up to +5V by a resistor when the circuit is open e.g. nothing is connected. To give a digital input the connection has to be shorted to ground e.g. by a button.


This means:

LOW --> Pressed

HIGH --> not Pressed

For Analog inputs, when needed or possible, a voltage between +0V(GND) and +5V has to be supplied. This can be achieved the easiest way by a potentiometer. Most of the time a higher voltage corresponds to a higher Value of the Device. For example a 100% pressed brake has a voltage of +5V and in a less pressed position a lower voltage.

Specific informations are to be found on the chapters of the peripherals.


# Handbrake

Connector found on:
* DD1
* DD2
* CSL DD 
* CSL Elite

Not available on:
* CSW 2.5 (For connection see [Fanatec ClubSport Handbrake V1.5 - Quick Guide](https://fanatec.com/media/pdf/dd/6d/14/CS-Handbrake-V1-5-QGRVHkMSdw9GMea.pdf))

Pins Required:
* 1 - GND
* 5 - Analog Signal (0V - +5V)
* 6 - +5V

The minimal and maximal value of the analog handbrake signal has to be calibrated after every start of the Wheelbase. This is done pulling the Handbrake to the max. The values are mapped automaticly.
There is a minimal voltage required in the lowest position of the brake, or else the wheelbase will reset the calibration every time the voltage drops below a certain point.
The exact threshold has to be investigatet yet.

## Example circuit diagram

### Potentiometer
The solition with a Potentiometer is similar to Fanatec ClubSport Handbrake V1.5.
Reference:
[Fanatec ClubSport Handbrake V1.5 - Quick Guide](https://fanatec.com/media/pdf/dd/6d/14/CS-Handbrake-V1-5-QGRVHkMSdw9GMea.pdf)

![](https://raw.githubusercontent.com/FendtXerion3800/Fanatec-Connectivity/main/Images/schematics/Handbrake_Poti_Schematic.PNG)

### Load Cell and Op-Amp

For this variant I used a 20kg Loadcell and a INA-333 OpAmp with an amplification of 1000. **In my case there is a minimal physical load on the loadcell from a spring which causes a minimal voltage obove +0.5V on pin 5 and no reset of the calibration.** I still have to find a way to raise the voltage obove the threshold if the rest force is around 0N.
![](https://raw.githubusercontent.com/FendtXerion3800/Fanatec-Connectivity/main/Images/schematics/Handbrake_Load-Cell_Schematic.PNG)

### Pressure Sensor

Project work in progress.

# Shifter-Ports

## H-Pattern

## Sequential


# E-Stop

## Example circuit diagram

# Torque Key

_Only DD1 and DD2_

## Key circuit diagram


# Pedals
W.I.P.

# DATA and CAN

No informations Yet