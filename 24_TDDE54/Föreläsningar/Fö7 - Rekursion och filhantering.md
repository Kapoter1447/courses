- Tenta p - Inga p-pass. 
- Vissa assistenter skiftar efter perioden.

## Rekursion
Ett annat sätt att upprepa kod. Loopar, vanliga sättet: iteration.
Ordboken: "Rekursion, se rekursion" (Haha roligt skämt).

**Exempel - Kungens fakultetprogram.** 
Varför finns rekursion? Vissa problem är rekursiva av natur. T.ex fibonaccis tal. Kräver mindre rader kod än loopar. Kräver dock mer minne. Olika typer av rekursion följer:

Info
~~~~
Fakultet def: N>=0
$N!=1*2*3*...*N$
Eller
N!=1, om n=0 och N!=N*(N-1)!
~~~~

Huvudprogram
~~~~
procedure hp is
	N : integer;
begin
	Get(N);
	x := Factorial(N);
	Put(x);
end hp;
~~~~

Typ 1
~~~~
Ett factorial kallar på ett factorial som kallar på ett factorial osv

~~~~

Typ 2
~~~~
function Factorial (N : in Natural) return Positive is
begin
	if N=0 then
		return 1;
	else
		return N*Factorial_2(N-1);
	end if;

end Factorial;

function Factorial_2 (N : in Natural) return Positive is
begin
	if N=0 then
		return 1;
	else
		return N*Factorial(N-1);
	end if;

end Factorial_2;
~~~~

Typ 3
~~~~
function Factorial (N : in Natural) return Positive is
begin
	if N=0 then
		return 1;
	else
		return N*Factorial(N-1);
	end if;

end Factorial;
~~~~

Typ 4
~~~~
-- Huvudprogrammet kallar på ett program som kallar på ett program som i sin tur upprepar sig. 
~~~~

---
## Filhantering
Om inget annat nämns. Anta att filen är större än arbetsminnet. 

Standard.Input, Standard.Output kallas filhandtag. Dessa fungerar för tangentbord och skärm buffert. Användning:
~~~~
Get(Standard.Input,I); = Get(I);
Put(Standard.Output,I); = Put(I);
~~~~

Exempel:
~~~~
procedure HP is
	I : Integer;
	F1, F2 : File_Type;
begin
	Open(F1, In_File, "A.txt");
	Get(F1, I);

	Open(F2, Out_File, "B.txt");
	Put(F1, I);

Close(F1);
Close(F2);
end HP
~~~~

VARNING: Så fort vi öppnar en fil för skrivning så försvinner innehållet. 

**Kopiera från en fil till en annan.** Läs tecken för tecken. När läser fil. 
~~~~
while End_Of_File(F1) loop
	while not End_Of_Line(F1) loop
		Get(F1, C);
		Put(F2, C);
	end loop;
		New_Line(F2);
		Skip_Line(F1);
end loop;
~~~~

Finns också
- Open/create/reset
- Close/Delete
