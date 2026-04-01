~~~~
with Ada.Integer_Text_IO;     use Ada.Integer_Text_IO;

procedure sum is

-- Procedures och funktioner finns här. Behöver finnas ovanför anropet.

	A,B,C,D,E : Integer;
	Summa: Integer;

begin

-- Read. Skriver som procedure, ändrar massa värden.
	Read(A,B,C,D,E);

-- Summera. Skriver som funktion, 
	Summa := summera();

-- Write
	

end sum;






procedure Read(A,B,C,D,E: out Integer) is

begin

	Put("Mata in 5 heltal: ");
	Get(A);
	Get(B);
	-- ... forts

end Read;



function Summera(A,B,C,D,E : in Integer)
				return Integer is

begin
	return (A+B+C+D+E);


-- Summa som procedure
procedure Summa(A,B,C,D,E : in Integer;
				F: out Integer) is

begin

put("mata in 5 heltal");
F := A + B + C + D + E;
put(F);

end Summera;





~~~~


- Funktioner vill man ha en return.
- Procedure kan ta in och ta ut värden. Ändrar variabler.


- Oändligt? loop
- Vet hur många gånger? for
- Minst en gång? loop (kollar villkor på slutet)
- Minst 0 gånger? while (börjar med att checka villkor)
Undvik använda while