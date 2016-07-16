Tip: https://github.com/Nic30/hwtLib/tree/master/hwtLib/samples/iLvl

Simplest Unit (alias module in Verilog or Entity + Architecture in VHDL)

```Python
from hdl_toolkit.intfLvl import connect, Unit
from hdl_toolkit.interfaces.std import Signal


class SimpleUnit(Unit):
    """
    In order to create a new unit you have to make new class derived from Unit.
    """
    def _declr(self):
        """
        _declr() is like header of Unit.
        There you have to declare things which should be visible from outside.    
        """ 
        with self._asExtern():
            # we use _asExtern() to mark interfaces "a" and "b" as external, this means they will be
            # interfaces of Entity and all other units can connect anything to these interfaces   
            self.a = Signal()
            self.b = Signal()
    
    def _impl(self):
        """
        _impl() is like body of unit. 
        Logic and connections are specified in this unit.
        """
        # connect() creates assignment. First parameter is source rest are destinations.
         
        connect(self.a, self.b) # a drives b
        # directions of a and b interfaces are derived automatically, if signal has driver it is output

if __name__ == "__main__": # alias python main function
    from hdl_toolkit.synthetisator.shortcuts import toRtl
    # there is more of synthesis methods. toRtl() returns formated vhdl string
    print(toRtl(SimpleUnit))

```

The result is:

```vhdl

library IEEE;
use IEEE.std_logic_1164.all;
use IEEE.numeric_std.all;

--
--    In order to create a new unit you have to make new class derived from Unit.
--
ENTITY SimpleUnit IS
    PORT (a : IN STD_LOGIC;
        b : OUT STD_LOGIC
    );
END SimpleUnit;

ARCHITECTURE rtl OF SimpleUnit IS
BEGIN
    b <= a;
END ARCHITECTURE rtl;
```

Now lets make unit customizable. We will add parameter for unit and customize datatype of signals. 
```Python
from hdl_toolkit.intfLvl import connect, Param, Unit
from hdl_toolkit.interfaces.std import Signal
from hdl_toolkit.hdlObjects.typeShortcuts import vecT


class SimpleUnitWithParam(Unit):
    """
    Simple parametrized unit.
    """
    def _config(self):
        # declaration of parameter DATA_WIDTH with default value 8
        self.DATA_WIDTH = Param(8)
        
    def _declr(self):
        # vecT is shortcut for vector type first parameter is width, second optional is signed flag
        dt = vecT(self.DATA_WIDTH)
        # dt is now vector with width specified by parameter DATA_WIDTH
        # it means it is 8bit width 
        with self._asExtern():
            # we specify datatype for every signal
            self.a = Signal(dtype=dt)
            self.b = Signal(dtype=dt)
        
    def _impl(self):
        connect(self.a, self.b)
        
        
if __name__ == "__main__":
    from hdl_toolkit.synthetisator.shortcuts import toRtl
    print(toRtl(SimpleUnitWithParam))
```

Result is:

```vhdl

library IEEE;
use IEEE.std_logic_1164.all;
use IEEE.numeric_std.all;

--
--    Simple parametrized unit.
--
ENTITY SimpleUnitWithParam IS
    GENERIC (
        DATA_WIDTH : INTEGER := 8
    );
    PORT (a : IN STD_LOGIC_VECTOR(DATA_WIDTH - 1 DOWNTO 0);
        b : OUT STD_LOGIC_VECTOR(DATA_WIDTH - 1 DOWNTO 0)
    );
END SimpleUnitWithParam;

ARCHITECTURE rtl OF SimpleUnitWithParam IS
BEGIN  
    b <= a;
END ARCHITECTURE rtl;
```