## What is this framework?

It is library for generating hardware, simulation, verification, IPcore packaging.
This library wos created in order to make live of hw developers easier, it has integration oriented features like VHDL/(System)Verilog/MyHdl/Vivado Hls cosynthesis/cosimulation.

## Is this HLS?

* It is somewhere between HLS and HDL. It offers HLS style of coding but in same time it allows you to manipulate with HLS objects. It means it is little bit slower to write a prototype than you would in HLS, but you always see what how and why is happening.

## Where to start?
* By runnig examples.

## Where are examples?

* https://github.com/Nic30/hwtLib this library is full of examples and useful components.

* Documentation is writen in form of docstrings. If you does not underestand feature, try simplifier example. There is also Gitter for hwt.

## Vivado HLS or Catapult C comparison

* This framework is not based on algorithmic synthesis, algorithmic synthesis is just a module which can be used in design, this allows you write nice hierarchy and generate algorithmic part on the place where it should be.

* In HWT everything is opensource and tweakable. It is writen to exactly describe you what is happening when error happens. And you can always choose what should or should not be used. In oposite VivadoHLS or Catapult constrains you in every way. If it's creators did not implement the feature you simply can not do anything.

* This is not Python to VHDL. If you wont to synthesize anything to HDL you have to use objects which does support this (for example RtlSignal instead of simple pythonic value).

## MyHdl comparison

* HWT is not based on process analysis. It is based od functionality. Components in HWT are usually composed by smart netlist generators. This approach is much more powerful a extensible. MyHdl is meant to be used just for single level simple components.

* In HWT you are writing code generator, this mean everything is convertible to HDL, this means there are no restriction for you code at all. In MyHdl you are writing processes this means you are restricted in what you can write in such a process. 

* In HWT you can import your existing HDL code into high level component.

## Veriloggen comparision

* Veriloggen is wrapper around Verilog construct in python, hwt is HDL independent.

* Veriloggen has only external simulator and does not any UVM like environment, hwt has own simulator + SystemC wrappers both allow runtime simulator access and modification of simulation agents and data.


# Compare to all HLS and other hdl code generators

* You can import your existing HDL code into high level design.

* You have real HDL simulator (with access to its internals) and verification environment like in UVM in System Verilog and you have powerful hi-level language which is easy extensible with C.

* You can debug your code in simulator at rtl level, but in same time you can debug yor model at algorithmic level.

* You have absolute control over synthetisator.

* You can use behavioral, structural and algorithmic description together.

* You can generate IP-cores and you can control and tweak the process.

* None forces you to use everything you can simply use only things you like without caring of the rest.

* Everything is extensible, there are no license problems or any special condition of use etc. 



