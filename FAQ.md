What is this framework?
It is library for generating hardware, simulation, verification, IPcore packaging.
It can import components from other languages and libraries (VHDL/Verilog/Vivado HLS/MyHdl...).

What is the final product of this framework.
* Verificated VHDL/Verilog/IPcore.

Is this HLS?
* It is somewhere between HLS and HDL. It offers HLS style of coding but in same time it allows you to manipulate with HLS objects. It means it is little bit slower to write a prototype than you would in HLS, but you always see what is happening.

Where to start?
* By reading this tutorial or by looking on examples.

Where are examples?
* Some of them are integrated in packages of library itself, these are primary used for tests.
* https://github.com/Nic30/hwtLib this library is full of examples and useful components.

Vivado HLS or Catapult C comparison
* This framework is not based on algorithmic synthesis and tops are usually described by component (Unit) and algorithms are written inside of this components.
* This means component interface is not determined by parameter of functions and #pragma, but there is specific object representing interfaces which are used as parameters.
* This is not Python to VHDL. If you wont to synthesize anything to HDL you have to use objects which does support this (for example RtlSignal instead of simple pythonic value).

MyHdl comparison
* This framework is not based on process analysis. It is just functionality. Components in this framework are usually composed by smart netlist generators. This approach is much more powerful a extensible.
* Everything operation with HDL objects is convertible to HDL, this means there are no restriction for you code at all. In MyHdl convertible subset of python which is convertible to HDL is very restricted. 
* You can import your existing HDL code into high level component.
* In simulation any part of simulator or design can be accessed anytime in MyHdl this is not possible because processes are generators.
 
Compare to all HLS
* You can import your existing HDL code into high level design.
* You have real HDL simulator (with access to its internals) and verification environment like in System Verilog and you have powerful hi-level language which is easy extensible with C.  
* You can control synthetisator.
* You can use between behavioral, structural or algorithmic description together.
* You can generate IP-cores and you can control and tweak the process.
* None forces you to use everything you can simply use only one thing without caring of the rest.
* Everything is extensible, there are no license problems or any special condition of use etc. 
 
