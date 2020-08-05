# Fundamental Classes and Components

The following is a list of fundamental classes and components that are included in the library:

* [Electric Port](ElectricPort)
  * The `ElectricPort` class is used to transfer power system information between components to form power system networks. It is the foundation of the Power System Library and serves as a substitute the generic NPSS port for electric components.

* [Complex Number](ComplexNumber)
  * The `ComplexNumber` class is used by the `ElectricPort` component to perform the calculations required for the implementation of phasors (phase vectors). These are necessary to accurately model power system components using alternating current (`AC1`) or three-phase (`AC3`) electric power.

* [Electric Node (Bus)](Enode)
  * The `Enode` class is used as a bus or electrical node that may connect to an arbitrary number of components. The `Enode` is required when a component must connect to more than one components.

* [Electric Assembly](ElectricAssembly)
* [Inverter & Rectifier Map](InverterRectifierMap)
* [Motor & GeneratorMap](MotorGeneratorMap)
* [EThermal Mass](EThermalMass)
* [Interpreted Assembly](InterpretedAssembly)
* [Interpreted Port](InterpretedPort)
