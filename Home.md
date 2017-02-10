## HWToolkit structure

* [[hwt.interfaces]] - Collection of most essential interfaces like Signal, Clk, Rst, Rst_n...

* [[hwt.serializer]] - Converters from internal representation to VHDL/IPcore/...

* [[hwt.simulator]] - Signal based simulator and simulator utils.

* [[hwt.synthesizer]] - Tolls for generating of internal representation from HWT hw description.

* code - Contains most of code operations used in HWT hw descriptions like:
    * If, Switch and other statements, 
    * advanced connection methods like fitTo, connect, 
    * arithemtic operators and functions like slr, isPow2, log2ceil
 


* hwt.hdlObjects - Classes which representing hdl structures like Entity, Architecture, RtlSignal, hdl types, etc. Object of these classes we call internal representation of HWT. Most of this module is quite low level but there are some part which you will surely use:
    
    * hwt.hdlObjects.typeShortcuts - this file contains definitions of most used hdl types which can be used in HWT hw descriptions
    
    * hwt.hdlObjects.constants - Most used constants like Time, Direction, etc...

### Internals

* hwt.pyUtils - general purpose python utils

## HWToolkit tutorials

* [[FAQ]]

structural

* [[Most simple examples]]

* [[Basic of interfaces]]

* [[Basics of hierarchical designs]]


* [[Serializers]]

behavioral

Simulation and verification
* [[Basics of simulation and verification]]

* [[Custom agent]]


Integration with another tools
* [[Bitstream HOWTO]]

* [[Advanced control of Vivado and other synthesis tools]]

