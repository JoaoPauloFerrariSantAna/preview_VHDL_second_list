LIBRARY IEEE;
USE IEEE.STD_LOGIC_1164.ALL;

ENTITY teste_mux IS
	PORT(
		in1, in2: IN STD_LOGIC_VECTOR(3 DOWNTO 0);
		selection: IN STD_LOGIC;
		out1: OUT STD_LOGIC_VECTOR(3 DOWNTO 0)
	);
END teste_mux;

ARCHITECTURE mux4x1 OF teste_mux IS
	COMPONENT muX2x1 IS
		PORT(
			in1, in2, sel: IN STD_LOGIC;
			out1: OUT STD_LOGIC
		);
	END COMPONENT;
BEGIN
	-- start of EX1
	
	--mu1: muX2x1 PORT MAP (in1(0), in2(0), selection, out1(0));
	--mu2: muX2x1 PORT MAP (in1(1), in2(1), selection, out1(1));
	--mu3: muX2x1 PORT MAP (in1(2), in2(2), selection, out1(2));
	--mu4: muX2x1 PORT MAP (in1(3), in2(3), selection, out1(3));
	
	-- end of EX1
	
	-- start of EX2
	-- 'or(or(in1[0], in1[1]), or(in1[0], in1[1]))
	
	
END mux4x1;
