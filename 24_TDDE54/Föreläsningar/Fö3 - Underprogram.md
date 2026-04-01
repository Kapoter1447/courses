**Underprogram**
- Procedurer
- Funktioner
- Operationer
- "Moder"
- Lokala/Globala variabler

**Tips**
Under "Assistentkommentarer" kan man se vanliga fel och så. 

// Läs p uppgift hemsidan 

---

**Underprogram**
Basically funktioner. Skillnad verkar vara att man ska kunna köra programmen för sig, vilekt gör att man kan arbeta parallellt. 

Variablar:
- A
- B
- C
- I
- X
- Y

~~~~
procedure HP is
	A,B,C : Integer;
	X,Y : Float 

begin
	Put("Mata in ..." );
	Get(I); -- Skapa i här nere, behöver inte göras direkt under procedure. I det här fallet är "I" en parameter. 
	Put(I);
	Get(A);
	Get(B);
	Swap(A,B);
	

end







-- Långt bort

procedure Get (Item: out Integer) is -- Out gör att den skickar ut data när når end

begin

	Item := Läst data ...

end Get;


procedure Put (Item: in Integer) is

begin
-- Skriv saker på skärmen

end Put


procedure Swap (A: in out Integer
				B: in out Integer) is

	C := A; -- GLOBALA VARIABLER DÅLIGT. Vill kunna köra program utan annan skit. Gör en lokal variabel. Prioriterar lokala variabler, men letar sen globalt(?)
	A := B;
	B := C;

begin



end Swap;




~~~~

**Paramtetrar**
Finns 2 st:
- Aktuella parametrar.
- Formell parameter. Som i en formelbok, så är dessa en "generell" paramterer, i en annan procedure. 

När döper variablar och parametrar, NAMN!!! 


In out kommer göra att parametern kan ändras i underprogrammet och ändras därmed i huvudprogrammet. 

ANVÄND INTE IN OUT I DEN HÄR KURSEN

~~~~
function Sin (V: in Float) return Float is
	Res: Float;
begin

R := 0.0;
return Res;

end Sin;
~~~~



