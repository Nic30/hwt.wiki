
#Simple
Tip: This is https://github.com/Nic30/hwtLib/tree/master/hwtLib/samples/iLvl/simple.py

Simplest Unit (alias module in Verilog or Entity + Architecture in VHDL)
Lets start with unit with two signals 

```Python
from hwt.interfaces.std import Signal
from hwt.intfLvl import Unit


class SimpleUnit(Unit):
    """
    In order to create a new unit you have to make new class derived from Unit.
    """
    def _declr(self):
        """
        _declr() is like header of Unit.
        There you have to declare things which should be visible from outside.    
        """ 
        # interfaces "a" and "b" are accessible from outside when declared in _declr method, 
        # this means they will be interfaces of Entity and all other units can connect anything to these interfaces
        # note that interfaces has to be properties of this object
        # whis is kind of registration and without it, it can not be discovered 
        self.a = Signal()
        self.b = Signal()

    def _impl(self):
        """
        _impl() is like body of unit. 
        Logic and connections are specified in this function.
        """

        # ** operator creates assignment. First parameter is source rest are destinations.
        self.b ** self.a  # a drives b
        # directions of a and b interfaces are derived automatically, if signal has driver it is output

if __name__ == "__main__":  # alias python main function
    # toRtl can be imported anywhere but we prefer to import it only when this script is running as main
    from hwt.synthesizer.shortcuts import toRtl
    # we create instance of our unit
    u = SimpleUnit()
    # there is more of synthesis methods. toRtl() returns formated hdl string
    print(toRtl(u))
```

After running the script we see our hdl code on the screen.
Note that the docstirin of unit is also converted

```vhdl
--
--    In order to create a new unit you have to make new class derived from Unit.
--
library IEEE;
use IEEE.std_logic_1164.all;
use IEEE.numeric_std.all;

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

#SimpleUnitWithParam
Tip: This is https://github.com/Nic30/hwtLib/tree/master/hwtLib/samples/iLvl/simpleWithParam.py


Now lets make unit customizable. 
We will add parameter for unit and customize datatype of signals. 
(Of course you can just override constructor but it is not detectable by HWT and no generic would appear, only value would be used. We wont to have nice generic in VHDL or parameter in Verilog. That is why we used Param class which is detectable by HWT and is synthesised like so.)

```Python
from hwt.hdlObjects.typeShortcuts import vecT
from hwt.interfaces.std import Signal
from hwt.intfLvl import Param, Unit


class SimpleUnitWithParam(Unit):
    """
    Simple parametrized unit.
    """
    def _config(self):
        # declaration of parameter DATA_WIDTH with default value 8
        # type of parameter is determined from used value 
        self.DATA_WIDTH = Param(8)
        
    def _declr(self):
        # vecT is shortcut for vector type first parameter is width, second optional is signed flag
        dt = vecT(self.DATA_WIDTH)
        # dt is now type vector with width specified by parameter DATA_WIDTH
        # it means it is 8bit width we specify datatype for every signal
        self.a = Signal(dtype=dt)
        self.b = Signal(dtype=dt)
        
    def _impl(self):
        self.b ** self.a
        
        
if __name__ == "__main__":
    from hwt.synthesizer.shortcuts import toRtl
    u = SimpleUnitWithParam()
    
    # we can now optionally set our parameter to any chosen value
    u.DATA_WIDTH.set(1024)
    
    print(toRtl(u))
```

Now we can see that our DATA_WIDTH is now is in generic section. And width of a,b is specified by this generic.

```vhdl
--
--    Simple parametrized unit.
--
library IEEE;
use IEEE.std_logic_1164.all;
use IEEE.numeric_std.all;

ENTITY SimpleUnitWithParam IS
    GENERIC (
        DATA_WIDTH : INTEGER := 1024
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
