# Verification framework
Verification framework is inspired by [UVM](https://en.wikipedia.org/wiki/Universal_Verification_Methodology).
It can be divided into three main parts:
* Interface agents, and other special components as you know from UVM
* [unittest](https://docs.python.org/2/library/unittest.html) (python unit testing framework) integration layer
* simulation exporters, data loggers and other support utils

## Agents
Base class of all agents is hwt.simulator.agentBase.AgentBase. In comments of this class is described how to use it.
Also SyncAgentBase may come in handy.

