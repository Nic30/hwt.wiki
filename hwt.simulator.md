# hwt.simulator

This module contains:
* rtl simulator
* optimized simulation types
* [[verification framework]]

Unit in HWT are not simulated directly, because it would be slow. Instead each unit is converted simulation model. This is usually done by SimTestCase.prepareUnit(). Simulation model is bunch of signals and processes like it would be in VHDL/Verilog. RTL simulator is directly calling processes as it would in VHDL/Verilog and updating signals and logging changes. If you are interested more in hdlSimulator.py.

Verification framework works on top of this simulator.
In SimTestCase.prepareUnit() signals of interfaces on original unit are replaced by signal in model. This allows you to work with original Unit instance and do not care about model at all. Then for each interface agent is instantiated (Interface._initSimAgent is called).

Agent can be accessed by _ag property on interface.

After SimTestCase.prepareUnit() call you probably want to specify data or specify processes which will generate the data. Data format is agent specific and can be found in agent doc, but convention is to have data item as tuple or int instance.

