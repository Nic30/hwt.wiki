## What are the HW development frameworks usually consists of? 

The jungle of HW development frameworks was quite a wild place in 2018 but we can see some patterns across all frameworks. Main parts are of such a framework are: 

1. Core

   * HDL - Implementation of input Hardware Description language or parser for existing HDL like Verilog

   * Internal representation of circuit/code

2. Core IO

   * Serialization library - Conversion of internal representation to target HDL.

   * Intercompatibility layer - Conversion of other HDLs to internal representation.



3. Component libs

   * Library of primitives - Contains most basic elements used by other libraries.

   * Application specific libs - like networking, IO, image processing etc.

4. Simulator/verification environment - Simulator and API for simulation processes or API for generation of testbenches.

   * API for existing RTL simulator

   * Custom simulator

   * UVM like sim. environment

5. High level programming

   * DSP, floating point, HLS support libraries - Libraries to support complex components and data types and to perform high order optimizations over circuit.

6. Buildsystem - The tool or library which puts all things together.

   * Board/chip/process support libraries - Library with informations about target chips and boards to customize result of the target platform
   * Package manager

|         | 1.                             | 2.                              | 3.                    |
|---------|--------------------------------|---------------------------------|-----------------------|
| hwt     | hwt.code, hwt.hdlObject        | hwt.serializer, hdlConvertor    | hwtLib                |
| chisel3 | chisel3.core, chisel3.internal.firrlt | chisel3.internal.firrlt  | chisel3.utils         |
| yosys   | yosys::RTLIL, verilog          |  yosys/frontends, yosys/backends| -                     |


|         | 4.                                | 5.       | 6.                                        |
|---------|-----------------------------------|----------|-------------------------------------------|
| hwt     | hwt.simulator, pycocotb           | hwtHls   | python packagin tools (pip, setuptools)   |
| chisel3 | chisel3.testers, chisel-iotesters | dsptools | scala packaging tools (sbt)               |
| yosys   | -                                 | -        | c buildsystems (makefile, meson)          |

## HWT design workflow

![hwt_design_paths](hwt_design_paths.png)

Design is Unit instance (hilevel netlist). From this instance it is possible to generate target HDL/IPcore. Or it can be simulated.


## HWT structure

* hwt.interfaces - Collection of most essential interfaces like Signal, Clk, Rst, Rst_n...
* hwt.serializer - Converters from internal representation to VHDL/Verilog/SystemC/IPcore/...
* [[hwt.simulator]] - RTL based simulator and simulator utils.
* hwt.synthesizer - Tools for generating of internal representation from HWT hw description.
* hwt.code - Contains most of code operations used in HWT hw descriptions like:
    * If, Switch and other statements, 
    * arithmetic operators and functions like slr, isPow2, log2ceil
 
* hwt.hdl - Classes which representing hdl structures like Entity, Architecture, RtlSignal, hdl types, etc. Object of these classes we call internal representation of HWT. Most of this module is quite low level but there are some part which you will surely use:
    
    * hwt.hdl.typeShortcuts - this file contains definitions of most used hdl types which can be used in HWT hw descriptions
    * hwt.hdl.constants - Most used constants like Time, Direction, etc...
* hwt.pyUtils - general purpose python utils

## Structure hwt of type system

![hwt_type_system_parts](hwt_type_system_parts.png)

HdlType definitions are stored in [hwt.hdl.types](https://github.com/Nic30/hwt/tree/master/hwt/hdl/types).
Operators and conversions are defined on HdlType class. This methods are called from RtlSignal/Signal/Value instances. HdlType instance is available in _dtype property of RtlSignal/Signal/Value. Each HdlType class has also specific Value class for example HdlType Bits has Value class BitsVal.

For user specified types may also require to specify serialization method for type and type value in serializer class.

## HWToolkit tutorials

There are plenty of examples and real designs in [hwtLib](https://github.com/Nic30/hwtLib/tree/master/hwtLib).
Most simple have entry level documentation.

* [[Most simple examples]]
* [[Basic of interfaces]]
* [[Basics of hierarchical designs]]


## Simulation and verification

* [[Basics of simulation and verification]]
* [[Custom agent]]

