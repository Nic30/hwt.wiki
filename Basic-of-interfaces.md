In HDL you have to usually write all signals for every interface over and over. 
Special object of interface allow you write much cleaner and simpler code.
It also simplifies refactoring and speeds up prototyping.

In this framework every interface (Signal is also interface) is derived from class Interface. Each interface can have subinterfaces and parameters.

For example:  
```Python
from hdl_toolkit.synthetisator.interfaceLevel.interface import  Interface
from hdl_toolkit.synthetisator.param import Param
# D is shortcut for DIRECTION, s for Signal
from hdl_toolkit.interfaces.std import s, D
from hdl_toolkit.hdlObjects.typeShortcuts import vecT

class AxiStream(Interface):
    """
    AMBA AXI-stream interface 
    http://www.xilinx.com/support/documentation/ip_documentation/ug761_axi_reference_guide.pdf
    """
    def _config(self):
        # in _config method we specify everything which should be configurable from parent
        self.DATA_WIDTH = Param(64)

    def _declr(self):
        # there we specify all child interfaces
        self.last = s(masterDir=D.OUT)
        self.data = s(masterDir=D.OUT, dtype=vecT(self.DATA_WIDTH))
        self.ready = s(masterDir=D.IN)
        self.valid = s(masterDir=D.OUT)
        self.strb = s(masterDir=D.OUT,
                 dtype=vecT(self.DATA_WIDTH // 8))
```
Now with interface specified we can use it anywhere without any restriction.
```Python
from hdl_toolkit.intfLvl import connect, Param, Unit
from hdl_toolkit.interfaces.amba import AxiStream


class SimpleUnitAxiStream(Unit):
    def _declr(self):
        with self._asExtern():
            self.a = AxiStream()
            self.b = AxiStream()
        
    def _impl(self):
        connect(self.a, self.b)

if __name__ == "__main__":
    from hdl_toolkit.synthetisator.shortcuts import toRtl
    print(toRtl(SimpleUnitAxiStream))
```

The result is:
```vhdl
library IEEE;
use IEEE.std_logic_1164.all;
use IEEE.numeric_std.all;

ENTITY SimpleUnitAxiStream IS
    GENERIC (
        A_DATA_WIDTH : INTEGER := 64;
        B_DATA_WIDTH : INTEGER := 64
    );
    PORT (a_data : IN STD_LOGIC_VECTOR(A_DATA_WIDTH - 1 DOWNTO 0);
        a_last : IN STD_LOGIC;
        a_ready : OUT STD_LOGIC;
        a_strb : IN STD_LOGIC_VECTOR((A_DATA_WIDTH / 8) - 1 DOWNTO 0);
        a_valid : IN STD_LOGIC;
        b_data : OUT STD_LOGIC_VECTOR(B_DATA_WIDTH - 1 DOWNTO 0);
        b_last : OUT STD_LOGIC;
        b_ready : IN STD_LOGIC;
        b_strb : OUT STD_LOGIC_VECTOR((B_DATA_WIDTH / 8) - 1 DOWNTO 0);
        b_valid : OUT STD_LOGIC
    );
END SimpleUnitAxiStream;

ARCHITECTURE rtl OF SimpleUnitAxiStream IS
BEGIN
    a_ready <= b_ready;
    b_data <= a_data;
    b_last <= a_last;
    b_strb <= a_strb;
    b_valid <= a_valid;
END ARCHITECTURE rtl;
```

Now as you can see parameters are automatically discovered in interface and they does not have to be specified every time explicitly.
There is function called _shareAllParams() which share all parameters from unit to all child objects (interfaces, subunits). And function _replaceParam(name, newValue) which replaces concrete parameter with new one. Or you simply can just set value of parameter by set(newVal) funtion of parameter. 
