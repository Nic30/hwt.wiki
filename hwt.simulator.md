# hwt.simulator

This module contains:
* rtl simulator
* optimized simulation types
* [[verification framework]]

Unit in HWT are not simulated directly, because it would be slow. Instead of it each unit is converted simulation capable unit. This object is bunch of signals and processes. Rtl simulator is directly calling processes as it would in VHDL or Verilog and updating signals and logging changes. If you are interested more in hdlSimulator.py.

Verification framework works on top of this simulator. 