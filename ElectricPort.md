# Electric Port

The `ElectricPort` class is used by the components of the NPSS Power System Library communicate with each other. Nearly every component in the Power System Library will have at least one or more ports that is uses to transfer its physical attributes that have been defined or calculated (voltage, current, etc.). This works in nearly the same fashion as thermal and other type ports in the original NPSS framework.

The `ElectricPort` component is never used directly. Instead, components in the library will define only its child classes, `ElectricInputPort` and `ElectricOutputPort`. This is done for simplicity and to accord to standard NPSS conventions of separating input and output port components (although they are all functionally identical).

## Usage (How It's Used & How to Use It)

Electric ports are defined into all NPSS Power System Library electrical components. Thus, it is typically not required for a user to define their own electric ports.

The standard naming convention used in the Power System Library follows that of the standard NPSS framework. `ElectricInputPort`s are named `EP_I` and `ElectricOutputPort`s are named `EP_O`. Components with more than one input or output port such as `Enode` will simply append a number like: `EP_I1`, `EP_I2`, `EP_O1`, `EP_O2`, etc.

<!-- As described on the [Home](Home) page, the Electric Port is not  -->

### Linking Ports

### Creating Ports

## Functionality / Implementation (How It Works)

Although similar to the NPSS port types, the present implementation of the NPSS `ElectricPort` class is not compiled either statically or dynamically (as a DLM). Instead it functions as an interpreted component whose source code may be found in `ElectricPort.int`. TODO