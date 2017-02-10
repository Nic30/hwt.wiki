# hwt.simulator

This module contains:
* rtl simulator
* optimized simulation types
* [[verification framework]]

Unit in HWT are not simulated directly, because it would be slow. Instead of it each unit is converted simulation capable unit. This object is bunch of signals and processes. Rtl simulator is directly calling processes as it would in VHDL or Verilog and updating signals and logging changes. If you are interested more in hdlSimulator.py.

Verification framework is inspired by [UVM](https://en.wikipedia.org/wiki/Universal_Verification_Methodology).
It can be divided into three main parts:
* Interface agents, and other special components as you know from UVM
* [unittest](https://docs.python.org/2/library/unittest.html) (python unit testing framework) integration layer
* simulation exporters, data loggers and other support utils