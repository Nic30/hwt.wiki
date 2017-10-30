Lets have a SimpleUnit from previous example and lets create wrapper for it and stick with the basics.

https://github.com/Nic30/hwtLib/tree/master/hwtLib/samples/iLvl/hierarchy/simple.py

After running the subunit is instantiated in our wrapper named SimpleSubunit.
Note that the compiled code is ordered in complile order (top at the end...). 

```vhdl
--
--    In order to create a new unit you have to make new class derived from Unit.
--
library IEEE;
use IEEE.std_logic_1164.all;
use IEEE.numeric_std.all;

ENTITY subunit0 IS
    PORT (a : IN STD_LOGIC;
        b : OUT STD_LOGIC
    );
END subunit0;

ARCHITECTURE rtl OF subunit0 IS
    
    
    
BEGIN
    
    b <= a;
    
END ARCHITECTURE rtl;
library IEEE;
use IEEE.std_logic_1164.all;
use IEEE.numeric_std.all;

ENTITY SimpleSubunit IS
    PORT (a : IN STD_LOGIC;
        b : OUT STD_LOGIC
    );
END SimpleSubunit;

ARCHITECTURE rtl OF SimpleSubunit IS
    
    SIGNAL sig_subunit0_a : STD_LOGIC;
    SIGNAL sig_subunit0_b : STD_LOGIC;
    
    COMPONENT subunit0 IS
        PORT (
            a : IN STD_LOGIC;
            b : OUT STD_LOGIC
        );
    END COMPONENT;
    
BEGIN
    subunit0_inst : COMPONENT subunit0
    PORT MAP (
        a => sig_subunit0_a,
        b => sig_subunit0_b
    );
    
    
    
    b <= sig_subunit0_b;
    sig_subunit0_a <= a;
    
END ARCHITECTURE rtl;

```

Works same with any interface/unit combination. If you forgot to connect ports there are two main errors. 
1. unit was removed by optimizer because its outputs have no effect. 
2. Input port is constant but has no value. 

Tip: See for yourself at https://github.com/Nic30/hwtLib/tree/master/hwtLib/samples/iLvl/errors

