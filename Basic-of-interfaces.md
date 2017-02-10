
Tip: This was taken from Tip: This is https://github.com/Nic30/hwtLib/tree/master/hwtLib/interfaces/amba.py
HWT offers special class called Interface which allows you to create any interface.
Each interface derived from class Interfaces can have subinterfaces and parameters. Tristate, diferential and another special interfaces are supported, but lets keep things simple and lets start wit simple handshaked interface like AMBA AXI-Stream without any inheritance.

For example:
```Python
from hwt.synthetisator.interfaceLevel.interface import  Interface
from hwt.synthetisator.param import Param
# D is shortcut for DIRECTION, s for Signal
from hwt.interfaces.std import s, D
from hwt.hdlObjects.typeShortcuts import vecT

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
        # hierarchy can be deeper, there are no limitations
        self.last = s() # masterDir=D.OUT
        self.data = s(dtype=vecT(self.DATA_WIDTH))
        self.ready = s(masterDir=D.IN)
        self.valid = s()
        self.strb = s(dtype=vecT(self.DATA_WIDTH // 8))
```

Tip: This is https://github.com/Nic30/hwtLib/tree/master/hwtLib/samples/iLvl/simpleAxiStream.py
Now with interface specified we can use it anywhere without any restriction.

```Python
from hwt.intfLvl import connect, Param, Unit
from hwt.interfaces.amba import AxiStream # or choose your defined AxiStream ablowe


class SimpleUnitAxiStream(Unit):
    def _declr(self):
        with self._asExtern():
            self.a = AxiStream()
            self.b = AxiStream()
        
    def _impl(self):
        self.b ** self.a

if __name__ == "__main__":
    from hwt.synthetisator.shortcuts import toRtl
    u = SimpleUnitAxiStream()
    print(toRtl(u))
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

If you are planing to connect interfaces which are not same take look at connect(src, *destinations, exclude=set(), fit=False) function in hwt.code (there is more of usefull staff like packed/unpacked etc...).

