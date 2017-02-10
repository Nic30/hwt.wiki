# HDL toolkit
This module is framework which allows you to design and import HDL languages in python.
It also offers simulator, VHDL/Verilog parser, and plenty of syntax sugar.
All (HDL) expressions are evaluable and there is set of walker functions used for performing static analysis of HDL code. 

##  hdlObject
This module contains all hdl code object like process, entity, architecture, signal etc.
It also contains predefined types and value classes, which are driving behaviour of operators on signals and values which are derived from these types.
We call instances of classes from this module an "internal representation" (e. g. RtlSignal object).

## interfaces
This module contains predefined interface classes like AMBA AXI4, AXI-Lite, AXI-Stream, fifo interface, clk etc.

## parser
VHDL/Verilog parser. It converts hdl to internal representation.

## samples
Collection of examples, which are usually part of some test.

## simulator
Discrete simulator of internal representation. Used as usual simulator with with VCD output or for verification.

## syntetizator
This module is used for generating of internal representation of HDL code. It is divided to two levels, InterfaceLevel and RtlLevel. Both are equivalent and interface level is more abstract. Interface level object are smart containers of rtl level objects. 


* [[interfaceLevel]]
This module is meant for writing a HDL code and for external synthesis tools/code generators. Most important classes are Unit, UnitFromHdl and Interface.
From this classes you can build design, of your choice, there are not any constrains at all and you are able to write exactly same thinks which you would write in VHDL/Verilog.
But whit abstraction over interfaces you can simplify everything.
For example connecting Axi4 interface to component instance is jut one assignment, in VHDL/Verilog 30+.
 

* [[rtlLevel]]
This module is meant for external synthesis tools. Because there is little reason to not use interface level.
This module uses internal representation (netlist) to describe HDL code. These object are directly convertible (serializable) to HDL languages and HDL languages can be directly parsed to this representation. These object are also convertible to interface level objects and back. It means that library can e.g. find AXI4 interface (every registered) in signals, it also resolves that parameter (generic in VHDL) C_DATA_WIDTH is DATA_WIDTH of this interface. Resolution of these parameters is done by comparing of expression trees and it does not depends on names.
Resolution of signals in interface is made by regular expressions which are specified in interface class.
