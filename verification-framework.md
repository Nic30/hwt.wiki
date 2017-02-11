# Verification framework
Verification framework is inspired by [UVM](https://en.wikipedia.org/wiki/Universal_Verification_Methodology).
It can be divided into three main parts:
* Interface agents, and other special components as you know from UVM
* [unittest](https://docs.python.org/2/library/unittest.html) (python unit testing framework) integration layer
* simulation exporters, data loggers and other support utils

## Agents
Base class of all agents is hwt.simulator.agentBase.AgentBase. In comments of this class is described how to use it.
Also SyncAgentBase may come in handy.

There is lot of examples in hwt.interfaces.agents and hwtLib just search for agent string in files.

### Taxonomy of agents:

Every agent deeds some form of synchronization to know when should work with interface. This splits agents into several categories:

* Time synchronized: for example hwt.interfaces.agents.clk which is using time to generate periodic signal as you would expect
* Event synchronized: for example hwt.interfaces.agents.rdSynced which is synchronized by rising edge on clk signal
* Delay synchronized: for example hwt.interfaces.agents.bramport which is primary synchronized by rising edge on clk signal but data are send with delay in this case




