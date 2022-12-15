
# Simple

Simplest Unit (alias module in Verilog or Entity + Architecture in VHDL)
Lets start with unit with two signals 

https://github.com/Nic30/hwtLib/tree/master/hwtLib/examples/simple.py

After running the script we see our hdl code on the screen.
Note that the docstiring of unit is also converted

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

# SimpleUnitWithParam


Now lets make unit customizable. 
We will add parameter for unit and customize datatype of signals. 
(Of course you can just override constructor but it is not detectable by HWT and no generic would appear, only value would be used. We wont to have nice generic in VHDL or parameter in Verilog. That is why we used Param class which is detectable by HWT and is synthesised like so.)

https://github.com/Nic30/hwtLib/tree/master/hwtLib/examples/simpleWithParam.py

Now we can see that our DATA_WIDTH is now is in generic section. However the width of a,b is evaluated to a constant.
By default each Param instance is expanded to its constant and the constant is used everywhere.
This is beneficial as the constant can be used anywhere in the python without any special care.
It is possible to keep generics/params in original form using constant signal (use is_const property of RtlSignal).

```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.ALL;
USE IEEE.numeric_std.ALL;
--
--    Simple parametrized unit.
--
--    .. hwt-autodoc::
--    
ENTITY SimpleUnitWithParam IS
    GENERIC(
        DATA_WIDTH : INTEGER := 1024
    );
    PORT(
        a : IN STD_LOGIC_VECTOR(1023 DOWNTO 0);
        b : OUT STD_LOGIC_VECTOR(1023 DOWNTO 0)
    );
END ENTITY;

ARCHITECTURE rtl OF SimpleUnitWithParam IS
BEGIN
    b <= a;
    ASSERT DATA_WIDTH = 1024 REPORT "Generated only for this value" SEVERITY failure;
END ARCHITECTURE;

```
