 P pass fredag. Gjort ada11.1 och info

P3. Då får man konstiga bilder som är gjorda dumt och vi ska skapa datatyper. 
## Fält (Array)
Slå ihop data av samma typ för att göra hantering lättare. Index - Nummer på data. Ett fält kan bara samla data med samma datatyp.


**Initiering** exempel
~~~~
procedure HP is
	type Golf_Type is
		array(1..18) of Natural; -- Intervall på index. Natural = Naturliga tal.
	R1, R2 : Golf_Type
begin

~~~~

**Deklarering** - Några alternativ
~~~~
	R1 := (1=> 0, 2=>0, 3=>0,...,18=>0);

	R1 := (0,0,0,...,0);

	R1 := (2=>0, 7=>0, others=>0);

	R1 := (others=>0);

	R1(index) := 5;
~~~~

**Deklarering med loop**
~~~~
	for I : 1..18 loop
		R1(I) := I;
	end loop;
~~~~

**Ändra**
~~~~
	Put(R1); -- Behöver skriva underprogram
	Put(R1(1)); -- Fine! Skriver ut med index 1.
	R2 := R1; 
~~~~

## Kommandoradsargument
Hur skickar man data till ett program genom terminalen?

Exempel
~~~~
% emacs filnamn.adb &
% ls
% ls -l
% ls *.adb
~~~~

~~~~
with Ada.Command_line; use...;
procedure Ls is
begin
if Command_Name = "./ls" then -- Se functionerna nedan
~~~~

**Funktioner för kommandoradsargument** Används i övning:
~~~~
function Argument_Count return Natural is

function Argument(N : in Positive)
				return String is

-- Returnerar programmet som kör
function Command_Name return String is 
~~~~

Ibland "./" ibland inte. Varför? "./" betyder att programmet ligger i mappen vi befinner oss is. Utan så går den från toppen av filträdet(?).

## Matriser - flerdimensionella fält

~~~~
	type Brad_Type is
		array(1..3,1..3) of Characther;
	B1,B2 : Brad_Type;
begin
	B1 := B2;
	B1(2,3) := 'X';
	B2(3,2) := B1(1,1);

	Put(B2(3,2));
	Put(B2); -- Behöver skapa procedur
	B2(2) := B1(3); -- GÅR EJ!!!!!!!
~~~~

~~~~

type Row_Type is
	array(1..3) of Characther;

type Brad2_Type is
	array (1..3) of Row_Type;
B3,B4 : Brad2_Type;

begin
	B3 := B4;
	B3(3)(2) := B4(1)(1);

~~~~

Obs! Man kan kopiera in en grej i en annan. Dock viktigt

**ROLIGA GREJ**
Allt som är uppräkningsbart kan användas som indexering. Character och bools t.ex.