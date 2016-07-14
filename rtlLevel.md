# RtlNetlist
These objects can be directly converted to RTL (and it can be directly converted to HDL).
Object of this class is described by interface signals.
Every signal (RtlSignal) contains informations about it's drivers and endpoints. 
This object is also checking for collisions between names. 

## To RTL conversion
This process is vital for this framework. This conversion is driven by the following algorithm.
* Signals has driver if is driven by static value, register or input interface or any of his drivers is driven by such a driver. 
* **Interfaces which have driver** are collected to set.
* Expressions of this signals are recursively walked **back to inputs**.
* When signal touches other **unit** interfaces, this unit is marked as discovered. And all inputs of this unit are walked. If unit is discovered next time nothing happens.
* This process has discovered all units and signals and expressions in them which are used.
* There are objects which are **starts of data-paths**, this objects are instances of Assignment or PortItems where signal which is pointing inside of unit is driven by this PortItem. These objects are collected for each unit separately.
* Starts of data-paths are grouped by signal which they are driver for.
* These groups are processed by **process renderer**. 
* Process renderer does create and-inverter graph from conditions of assignments. Terms order is resolved by usage of terms and event dependency (for example if they are driven by event operator).
* This AIG is then converted to if-elif-else containers and they are converted to case containers if it is possible.
* These containers and remaining statements are wrapped to **HWProcesses** and sensitivity is resolved. 
* This HWProcesses can be simulated and directly converted to HDL by serializers. They are wrapped to **Architecture** (as well as used units) and **Entity** is created from interfaces.



# RtlSignal
Object of this classes are like references to actual driver (Operator/PortItem). They can be named, which makes them always visible in HDL. 
Every operator has result which is RtlSignal and operands which are too.
Every object has list of unique drivers and endpoints.
Every PortItem can be connected to up to two signals.
Every overloaded operator of this class is delegated on Value class of type of type of this signal.  
