Hantera stora datamängder för att effektivisera programmering. 

Namnval på variabel är viktigt för att inte skapa kontroverser? Exempel: Gender kanske inte ska vara en bool, utan ha mer möjligheter.

##### Poster - Skapa datatyper
Bra idé att döpa egna datortyper med ett "_ type" för att kunna skilja.

EXEMPEL
**Deklarering:**
~~~~ Deklarering
procedure HP is
	type Person_Type is
		record
			Name : String(1..40);
			Shoe_Size : Float;
			Gender : Character;
		end record;
	P1,P2 : Person_Type
begin
~~~~

**Record bara i poster, inte i fält. **

**Assigna värden**
~~~~ 
	P2 := (Name => "Torbjörn_____________",
	       ShoeSize => 41.0
	       Gender => 'M'); -- Problem: Ö har två tecken
~~~~

Alternativt mindre tydligt
~~~~
	P2 := ("Torbjörn____________",
		   41.0,
	       'M');
~~~~

**Ändra värden**
~~~~
	P1:= P2;

	P1.Shoe_Size := 40.5; 
	P2.Name(1) = 'M'
	P2.Name(1..1) := "M"
~~~~

**Skriva ut**? Skapa en egen procedure för din datatyp!
~~~~
Put(P1); -- Går om följande:

procedure Put (Item : in Person.Type) is
begin
	Put(Item.Shoe_Size);
	-- Osv
end put;
~~~~

##### Post - i - post
*Fel*
~~~~
type Person_Type is
	record
		Name : string(1..40);
		Shoe_Size : Float;
		Gender : Character;
		Child : Person_Type; -- Går inte. Blir en evighetsgrej. Var i var i var i..
	end record;
~~~~

**Skriv istället**
~~~~
-- Person och parent är olika saker. Et barn räknas som person.

type ***Parent*** type_Type is
	record
		Name : string(1..40);
		Shoe_Size : Float;
		Gender : Character;
		Child : Person_Type; -- Går! Inte evighetsloop. 
	end record;
P3, P4 : Parent_Type;
--------------------
begin
	P3 := P4;
	P3 := (..........());
	P4.Child.Name(2) := 'T';
	P4.Child := P1;
	Put(P3); -- Skriv egen Put
~~~~

##### Undantagshantering - Undvik Data.Error
begin, exception, loop

~~~~
begin
	loop
		begin
			Get(I); -- datatyp knas här
			exit;
		exception
			when Data.Error =>
				Put("FEL!");
				Skip_Line; -- Töm bufferten
		end;
	end loop; 
end ...; 
~~~~

